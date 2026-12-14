# Whisper 本地语音转文字指南（whisper-large-v3-turbo）

> 在 Mac 本机把音频/视频转成文字和字幕（txt / srt / vtt），不联网、不花钱、数据不出本机。
> 主力环境：**macOS Apple Silicon**，用 Apple GPU（MPS）加速。
> 实测环境：MacBook Pro M3 Pro / 36 GB 内存 / macOS 26.1 · Python 3.12.8 · torch 2.15.0 · transformers 5.22.1 · accelerate 1.15.0 · ffmpeg 8.0.1

- 模型：https://huggingface.co/openai/whisper-large-v3-turbo
- 官方代码：https://github.com/openai/whisper

**能干什么**

- 会议录音、课程、播客 → 文字稿
- 视频 → 带时间轴的字幕（srt / vtt），可直接拖进剪映、Premiere、播放器
- 中英文及近百种语言，可自动识别语种
- 和其他本地工具串起来：Whisper 出字幕 → [Ollama + Seed-X/Qwen](ollama-seed-x-qwen-translation-guide.md) 翻译 → [F5-TTS](f5-tts-voice-cloning-guide.md) 配音

**实测速度**（M3 Pro，MPS，float16）

| 音频 | 时长 | 转写耗时 | 约合实时倍速 |
|---|---|---|---|
| 中文短句 | 7 s | 1.5–1.8 s | ~4× |
| 英文讲解 | 60 s | 5.2–5.6 s | ~11× |
| 英文讲解（完整） | 8 分 40 秒 | 37 s | **~14×** |

模型加载（已缓存）不到 1 秒。

---

## 1. 要准备的东西

| 项目 | 要求 |
|---|---|
| 系统 | macOS 13+，M 系列芯片（Intel Mac / Linux / Windows 也能跑，见第 7 节） |
| 磁盘 | 模型约 **1.6 GB** + Python 依赖约 1 GB |
| Python | **3.12，arm64 原生版**（Intel 版 Python 装不了新 torch） |
| ffmpeg | 必需，用来解码各种音视频格式 |

```bash
python3.12 -c "import platform; print(platform.machine())"   # 必须输出 arm64
ffmpeg -version | head -1
```

没有 ffmpeg：`brew install ffmpeg`。

> 💡 **如果已经装过 F5-TTS**：F5-TTS 的 venv 里已经有 torch + transformers，而且它在参考音频没填文字时会自动下载 whisper-large-v3-turbo。直接用它的 venv 跑下面的脚本即可，**不用再装任何东西**，跳到第 3 节。

---

## 2. 安装

### 2.1 建虚拟环境、装依赖

```bash
mkdir -p ~/Whisper && cd ~/Whisper
python3.12 -m venv .venv
.venv/bin/pip install -i https://pypi.tuna.tsinghua.edu.cn/simple \
    torch transformers accelerate numpy
```

海外网络去掉 `-i ...` 那段即可。

### 2.2 下载模型（约 1.6 GB）

模型会放到 HuggingFace 默认缓存 `~/.cache/huggingface/hub/models--openai--whisper-large-v3-turbo`。

```bash
# 国内走镜像；海外去掉这行
export HF_ENDPOINT=https://hf-mirror.com

.venv/bin/python -c "from huggingface_hub import snapshot_download as s; print(s('openai/whisper-large-v3-turbo'))"
```

不提前下载也行，第一次运行脚本时会自动下载。

### 2.3 校验模型是否完整（可选）

下载中断会留下 `.incomplete` 文件。HuggingFace 缓存里大文件的 blob 文件名就是它的 SHA-256，可以直接比对：

```bash
cd ~/.cache/huggingface/hub/models--openai--whisper-large-v3-turbo
ls -lL snapshots/*/model.safetensors                     # 应为 1617824864 字节
shasum -a 256 snapshots/*/model.safetensors | cut -d' ' -f1
# 应输出：542566a422ae4f3fd23f1ba11add198fca01bbf82e66e6a2857b3f608b1eb9d1
```

校验通过后，`blobs/` 下残留的 `*.incomplete` 可以放心删除。

---

## 3. 转写脚本

保存为 `~/Whisper/whisper_transcribe.py`：

```python
#!/usr/bin/env python3
"""Whisper 本地转写：音频/视频 -> txt / srt / vtt。

用法：
  python whisper_transcribe.py 输入文件 [--lang zh|en|...] [--prompt "术语提示"]
                               [--format txt|srt|vtt|all] [--out 输出目录]
"""
import argparse
import os
import subprocess
import time

import numpy as np
import torch
from transformers import pipeline

MODEL = os.environ.get("WHISPER_MODEL", "openai/whisper-large-v3-turbo")


def load_audio(path, sr=16000):
    """用 ffmpeg 把任意音频/视频解码成 16kHz 单声道 float32，mp4/mov/m4a 等都能用。"""
    cmd = ["ffmpeg", "-nostdin", "-loglevel", "error", "-i", path,
           "-vn", "-ac", "1", "-ar", str(sr), "-f", "f32le", "-"]
    raw = subprocess.run(cmd, capture_output=True, check=True).stdout
    return {"raw": np.frombuffer(raw, np.float32).copy(), "sampling_rate": sr}


def ts(sec, sep):
    ms = int(round((sec or 0) * 1000))
    h, ms = divmod(ms, 3_600_000)
    m, ms = divmod(ms, 60_000)
    s, ms = divmod(ms, 1000)
    return f"{h:02d}:{m:02d}:{s:02d}{sep}{ms:03d}"


def write_subs(chunks, path, fmt):
    sep = "," if fmt == "srt" else "."
    lines = [] if fmt == "srt" else ["WEBVTT", ""]
    for i, c in enumerate(chunks, 1):
        start, end = c["timestamp"]
        if end is None:  # 最后一段有时没有结束时间
            end = start + 2.0
        if fmt == "srt":
            lines.append(str(i))
        lines += [f"{ts(start, sep)} --> {ts(end, sep)}", c["text"].strip(), ""]
    with open(path, "w", encoding="utf-8") as f:
        f.write("\n".join(lines))


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("input")
    ap.add_argument("--lang", default=None, help="语言代码，如 zh / en；不填则自动检测")
    ap.add_argument("--prompt", default=None, help="术语/上下文提示，减少同音字错误")
    ap.add_argument("--format", default="all", choices=["txt", "srt", "vtt", "all"])
    ap.add_argument("--out", default=None, help="输出目录，默认与输入文件同目录")
    args = ap.parse_args()

    dev = "mps" if torch.backends.mps.is_available() else ("cuda" if torch.cuda.is_available() else "cpu")
    dtype = torch.float32 if dev == "cpu" else torch.float16

    t0 = time.time()
    asr = pipeline("automatic-speech-recognition", model=MODEL, device=dev, dtype=dtype)
    print(f"模型加载 {time.time() - t0:.1f}s（设备：{dev}）")

    gen = {"task": "transcribe"}
    if args.lang:
        gen["language"] = args.lang
    if args.prompt:
        gen["prompt_ids"] = asr.tokenizer.get_prompt_ids(args.prompt, return_tensors="pt").to(dev)

    t0 = time.time()
    r = asr(load_audio(args.input), return_timestamps=True, generate_kwargs=gen)
    print(f"转写完成 {time.time() - t0:.1f}s，共 {len(r['chunks'])} 段")

    out_dir = args.out or os.path.dirname(os.path.abspath(args.input))
    os.makedirs(out_dir, exist_ok=True)
    base = os.path.join(out_dir, os.path.splitext(os.path.basename(args.input))[0])
    fmts = ["txt", "srt", "vtt"] if args.format == "all" else [args.format]
    for fmt in fmts:
        path = f"{base}.{fmt}"
        if fmt == "txt":
            with open(path, "w", encoding="utf-8") as f:
                f.write("\n".join(c["text"].strip() for c in r["chunks"]) + "\n")
        else:
            write_subs(r["chunks"], path, fmt)
        print("->", path)


if __name__ == "__main__":
    main()
```

可选：做一个短命令，任意目录都能用：

```bash
cat > ~/Whisper/whisper.sh <<'EOF'
#!/bin/bash
# 模型已在本地缓存，强制离线，避免每次去联网检查
export HF_HUB_OFFLINE=1
DIR="$(cd "$(dirname "$0")" && pwd)"
exec "$DIR/.venv/bin/python" "$DIR/whisper_transcribe.py" "$@"
EOF
chmod +x ~/Whisper/whisper.sh
echo 'alias whisper="$HOME/Whisper/whisper.sh"' >> ~/.zshrc && source ~/.zshrc
```

> 复用 F5-TTS 的 venv 时，把 `whisper.sh` 里的 `$DIR/.venv/bin/python` 换成 F5-TTS 目录下的 `.venv/bin/python`。

---

## 4. 使用

### 4.1 常用命令

```bash
# 默认：自动识别语种，同时输出 txt + srt + vtt 到输入文件同目录
whisper meeting.m4a

# 视频直接转字幕（mp4 / mov / mkv 都行）
whisper lesson.mp4 --format srt

# 指定语种 + 输出目录
whisper podcast.mp3 --lang en --out ~/Desktop/subs

# 中文 + 术语提示，减少同音字错误
whisper 课程录音.wav --lang zh --prompt "函数的奇偶性，考试题型。"
```

输出示例（srt）：

```
1
00:00:00,920 --> 00:00:03,520
Welcome to the camp.

2
00:00:04,140 --> 00:00:07,760
Today's topic is how to tell whether a function is odd or even.
```

### 4.2 参数说明

| 参数 | 说明 |
|---|---|
| `--lang` | `zh` / `en` / `ja` …；不填自动检测。**已知语种时建议指定**，更稳 |
| `--prompt` | 一句包含专有名词、术语的话，作为上下文喂给模型 |
| `--format` | `txt` / `srt` / `vtt` / `all`（默认） |
| `--out` | 输出目录，默认与输入同目录 |
| 环境变量 `WHISPER_MODEL` | 换模型，如 `openai/whisper-large-v3`（更准更慢，需另外下载） |

### 4.3 批量转写

```bash
for f in ~/Recordings/*.m4a; do whisper "$f" --lang zh --format srt; done
```

模型每个文件加载一次，加载不到 1 秒，批量时可忽略。

### 4.4 在自己的 Python 程序里调用

```python
import torch
from transformers import pipeline

asr = pipeline("automatic-speech-recognition", model="openai/whisper-large-v3-turbo",
               device="mps", dtype=torch.float16)
r = asr("audio.wav", return_timestamps=True, generate_kwargs={"language": "zh"})
print(r["text"])        # 全文
print(r["chunks"][:3])  # [{'timestamp': (0.0, 6.92), 'text': '...'}, ...]
```

注意：直接传文件路径只支持 wav / flac / mp3 等音频，视频要先用 ffmpeg 解码（见脚本里的 `load_audio`）。

---

## 5. 准确率：中文同音字问题

Whisper 中文转写最常见的问题是**同音字错误**。实测例子（macOS 自带 TTS 合成的标准普通话）：

| | 结果 |
|---|---|
| 原文 | 今天我们来讲一下如何判断函数的**奇偶性**，这是考试中经常出现的**题型**。 |
| 不加提示 | ……函数的**记偶性**，……经常出现的**提醒**。 |
| `--prompt "函数的奇偶性，考试题型。"` | ……函数的**奇偶性**，……经常出现的**提醒**。 |

结论：

1. **`--prompt` 有用但不是万能的**：能纠正一部分术语，不保证全对。提示里放专有名词、人名、产品名效果最好。
2. **需要高质量文字稿时，加一道 LLM 校对**：把转写结果交给本地 Qwen 之类的模型，让它「只修正同音错别字、不改原意」，效果很好，也不用联网。本地 LLM 的搭法见 [Ollama 指南](ollama-seed-x-qwen-translation-guide.md)。
3. 中文输出的标点是半角逗号 `,`，需要的话后处理替换。

---

## 6. 常见问题（踩过的坑）

| 现象 | 原因 | 解决 |
|---|---|---|
| `ValueError: Soundfile is either not in the correct format or is malformed` | transformers 直接读不了 mp4 等视频文件 | 先用 ffmpeg 解码成音频再送进模型（脚本的 `load_audio` 已处理） |
| 卡在下载 / 每次启动都很慢 | 每次运行都会联网检查模型更新 | 模型下好后设 `HF_HUB_OFFLINE=1`（`whisper.sh` 里已设） |
| `We had to rate limit you, you hit the quota of ... api requests` | hf-mirror 镜像限流 | 等几分钟再下；或换时间段 |
| `blobs/` 里有几百 MB 的 `*.incomplete` 文件 | 之前下载中断的残留 | 按 2.3 节校验主文件完整后删除 |
| `torch_dtype is deprecated! Use dtype instead!` | transformers 5.x 改了参数名 | 用 `dtype=`（脚本已用新写法） |
| 一堆 `Warning` / `generation_config` / `clean_up_tokenization_spaces` 提示 | transformers 版本提示 | 不影响结果，可忽略 |
| 在 CPU 上很慢 | 没用上 GPU | 确认输出里的设备是 `mps`；Apple Silicon 需要 arm64 原生 Python |
| 静音、纯音乐片段冒出莫名其妙的文字 | Whisper 已知的「幻觉」现象 | 先剪掉长静音/片头音乐；字幕里多检查一遍这类片段 |

---

## 7. 其他方案（本文未实测）

| 方案 | 适合 | 说明 |
|---|---|---|
| [mlx-whisper](https://github.com/ml-explore/mlx-examples/tree/main/whisper) | Apple Silicon 追求极致速度 | 用 Apple MLX 框架，通常比 PyTorch MPS 更快；需另下 MLX 格式模型 `mlx-community/whisper-large-v3-turbo`（约 1.6 GB），**不能复用本文的 PyTorch 模型** |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | Linux / Windows + NVIDIA 显卡 | CTranslate2 推理，CUDA 上很快；自带 VAD 过滤静音 |
| [whisper.cpp](https://github.com/ggerganov/whisper.cpp) | 不想装 Python | 纯 C++，GGML 格式模型 |

本文脚本本身在 Linux / Windows + NVIDIA 显卡上也能直接用：会自动选 `cuda`；没有 GPU 时退回 CPU（float32，较慢）。

---

## 8. 命令速查

```bash
whisper 文件                                # 自动语种，输出 txt+srt+vtt
whisper 文件 --lang zh --format srt         # 中文字幕
whisper 文件 --lang zh --prompt "术语…"     # 术语提示
whisper 文件 --out 目录                      # 指定输出目录
HF_ENDPOINT=https://hf-mirror.com …         # 国内下载模型
HF_HUB_OFFLINE=1 …                          # 离线运行
```

模型缓存位置：`~/.cache/huggingface/hub/models--openai--whisper-large-v3-turbo`。换电脑时把这个目录拷到新电脑的同一位置，即可完全离线使用。
