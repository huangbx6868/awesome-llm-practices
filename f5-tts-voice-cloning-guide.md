# F5-TTS 安装使用指南（换电脑版）

> 在一台新电脑上从零装好 F5-TTS（本地文本转语音 + 零样本音色克隆），并用现成脚本生成语音。
> 主力环境：**macOS Apple Silicon（M1/M2/M3/M4）**。Linux / Windows 见第 8 节。
> 实测版本：Python 3.12.8 · torch 2.15.0 · torchaudio 2.11.1 · torchcodec 0.17.0 · f5-tts 1.1.22 · av 19.0.2

- 官方代码：https://github.com/SWivid/F5-TTS
- 模型权重：https://huggingface.co/SWivid/F5-TTS

---

## 1. 要准备的东西

| 项目 | 要求 |
|---|---|
| 系统 | macOS 13+，M 系列芯片（推荐 16GB 内存以上） |
| 磁盘 | 约 **4GB**（依赖 1.8G + 权重 1.3G + 声码器缓存） |
| Python | **3.12，arm64 原生版**（Intel 版装不了新 torch，见第 7 节第 1 条） |
| 网络 | 国内默认走清华 pip 源 + hf-mirror；海外见第 3 步 |

**从旧电脑拷到新电脑的文件**（不要拷 `.venv` 和 `ffmpeg_dylibs`，它们和本机路径绑定，要在新电脑重建）：

```
F5-TTS/
├── install.sh              # 一键安装
├── tts.sh                  # 读 text.txt 生成语音
├── tts-vtt.sh / tts_vtt.py # 按字幕时间轴配音
├── tts_server.py           # 常驻服务（模型只加载一次）
├── tts-server-action.sh    # 服务控制：start/say/status/stop
├── tts-chat.sh             # 交互式连续合成
├── text.txt / subtitle.vtt # 示例文案 / 字幕（可选）
└── F5-TTS-ckpts/           # 可选：拷过去就不用再下 1.3GB 权重
    └── F5TTS_v1_Base/{model_1250000.safetensors, vocab.txt}
```

打包命令（在旧电脑上）：

```bash
cd ~/Documents/LLMWorkSpace
zip -r F5-TTS-portable.zip F5-TTS \
  -x "F5-TTS/.venv/*" "F5-TTS/ffmpeg_dylibs/*" "F5-TTS/outputs/*" "*.log" "*.pid" "*.DS_Store"
```

不带权重、只要脚本的话，再加 `-x "F5-TTS/F5-TTS-ckpts/*"`，安装时会自动下载。

---

## 2. 安装 arm64 原生 Python 3.12

先看本机有没有：

```bash
python3.12 -c "import platform; print(platform.machine())"   # 输出 arm64 就可以跳过本步
```

没有，或者输出 `x86_64`，就装 python.org 官方包（universal2，自带 arm64）：

```bash
# 国内华为云镜像（快）；海外换成 https://www.python.org/ftp/python/3.12.8/python-3.12.8-macos11.pkg
curl -fL -o /tmp/python-3.12.8-macos11.pkg \
  https://mirrors.huaweicloud.com/python/3.12.8/python-3.12.8-macos11.pkg
sudo installer -pkg /tmp/python-3.12.8-macos11.pkg -target /
```

装好后的路径：`/Library/Frameworks/Python.framework/Versions/3.12/bin/python3.12`（`install.sh` 会自动找到）。

> 已经有 arm64 Homebrew（`/opt/homebrew`）的话，用 `brew install python@3.12` 也可以。

---

## 3. 一键安装

```bash
cd ~/Documents/LLMWorkSpace/F5-TTS     # 解压后的目录，放哪都行
chmod +x install.sh
./install.sh
```

脚本会依次做这些事：

1. 找 Python 3.12，并检查是不是 arm64
2. 建 `.venv` 虚拟环境
3. 装 `torch torchaudio f5-tts av huggingface_hub soundfile`
4. 把 PyAV 自带的 arm64 FFmpeg 库软链到 `ffmpeg_dylibs/`（给 torchcodec 用）
5. 下载 `F5TTS_v1_Base` 权重（已存在就跳过）
6. 自检：打印设备（应为 `mps`），并试解码一段示例音频

常用选项：

```bash
PYTHON=/opt/homebrew/bin/python3.12 ./install.sh     # 指定 Python
SKIP_MODEL=1 ./install.sh                            # 不下权重（已经拷过去了）

# 海外网络：换官方源
PIP_MIRROR=https://pypi.org/simple HF_ENDPOINT=https://huggingface.co ./install.sh
```

看到 `🎉 安装完成` 就装好了。整个过程主要花在下载上，一般 5～20 分钟。

> **注意**：其他脚本里 `HF_ENDPOINT` 写死为 `https://hf-mirror.com`。在海外使用的话，把 `tts.sh`、`tts-vtt.sh`、`tts-server-action.sh` 里这一行改成 `https://huggingface.co`。

<details>
<summary>手动安装（不用脚本时，展开看）</summary>

```bash
cd F5-TTS
PY=/Library/Frameworks/Python.framework/Versions/3.12/bin/python3.12
MIRROR=https://pypi.tuna.tsinghua.edu.cn/simple

$PY -m venv .venv
.venv/bin/python -m pip install -U pip -i $MIRROR
.venv/bin/python -m pip install torch torchaudio -i $MIRROR --prefer-binary
.venv/bin/python -m pip install f5-tts av huggingface_hub soundfile -i $MIRROR --prefer-binary

# FFmpeg 软链
AVDYLIB="$(.venv/bin/python -c 'import av,os;print(os.path.join(os.path.dirname(av.__file__),".dylibs"))')"
mkdir -p ffmpeg_dylibs
for f in "$AVDYLIB"/libav*.dylib "$AVDYLIB"/libsw*.dylib; do
  b=$(basename "$f")
  ln -sf "$f" "ffmpeg_dylibs/$(echo $b | sed -E 's/\.([0-9]+)\.[0-9]+\.[0-9]+\.dylib/.\1.dylib/')"
  ln -sf "$f" "ffmpeg_dylibs/$(echo $b | sed -E 's/\.[0-9]+\.[0-9]+\.[0-9]+\.dylib/.dylib/')"
done

# 权重
HF_ENDPOINT=https://hf-mirror.com .venv/bin/hf download SWivid/F5-TTS \
  --include "F5TTS_v1_Base/*" --local-dir ./F5-TTS-ckpts
mkdir -p outputs
```
</details>

---

## 4. 使用

> 第一次合成时会自动下载声码器 `charactr/vocos-mel-24khz`（约几百 MB），之后就不用再下了。

### 4.1 一次性生成：`tts.sh`

把文案写进 `text.txt`（中英文混合都行，长文会按标点自动分段）：

```bash
./tts.sh                       # 输出 outputs/output.wav 并自动播放
./tts.sh 第一集.wav             # 指定输出文件名
TXT=别的文案.txt ./tts.sh       # 换一个文案文件
```

每次运行都要重新加载模型（十几秒）。偶尔用一次的话，这个最简单。

### 4.2 克隆自己的声音

准备一段 **5～15 秒**、干净无背景音的录音（wav/mp3 都行），再写下录音里**一字不差**念的内容：

```bash
REF=/绝对路径/我的录音.wav REFTXT="录音里念的那句话" ./tts.sh
```

- `REF` 必须写**绝对路径**
- `REFTXT` 一定要填。留空的话会自动下载 1.6GB 的 whisper 模型来做转写，慢
- `REF`/`REFTXT` 对下面所有脚本都有效

### 4.3 常驻服务（推荐频繁使用时）

模型只加载一次，之后每句几秒出结果：

```bash
./tts-server-action.sh start             # 启动（后台常驻，端口 8765）
./tts-server-action.sh say "你好世界"      # 合成并播放（服务没起会自动起）
./tts-server-action.sh say "你好" a.wav   # 指定文件名
./tts-server-action.sh status            # 状态
./tts-server-action.sh stop              # 关闭（用完记得关，会占几个 GB 内存）
```

交互式连续合成（打一句出一句，输 `q` 退出，退出后服务不会关）：

```bash
./tts-chat.sh
```

其他程序也可以直接调 HTTP 接口：

```bash
curl -X POST http://127.0.0.1:8765/tts -H "Content-Type: application/json" \
  -d '{"text":"要合成的文字","out":"x.wav","speed":1.0}' -o x.wav
```

字段：`text`（必填）、`out`、`ref`、`ref_text`、`speed`（<1 慢，>1 快）。服务只监听本机 `127.0.0.1`。

### 4.4 按字幕时间轴配音：`tts-vtt.sh`

把字幕放进 `subtitle.vtt`：

```bash
DRY=1 ./tts-vtt.sh             # 先预览合并后的句子，不合成
./tts-vtt.sh                   # 输出 outputs/vtt_output.wav
./tts-vtt.sh 视频配音.wav
VTT=别的.vtt MAX_SPEED=1.4 ./tts-vtt.sh   # 最多加速到 1.4 倍，放不下的句子顺延
```

比较吃内存，别和 `tts.sh` 或常驻服务同时跑。

### 4.5 官方网页界面（可选）

```bash
export HF_ENDPOINT=https://hf-mirror.com
export DYLD_FALLBACK_LIBRARY_PATH="$(pwd)/ffmpeg_dylibs"
.venv/bin/f5-tts_infer-gradio --port 7860
# 浏览器打开 http://127.0.0.1:7860
```

### 4.6 手动命令行

```bash
export HF_ENDPOINT=https://hf-mirror.com
export DYLD_FALLBACK_LIBRARY_PATH="$(pwd)/ffmpeg_dylibs"
.venv/bin/python -m f5_tts.infer.infer_cli \
  --model F5TTS_v1_Base \
  --ckpt_file F5-TTS-ckpts/F5TTS_v1_Base/model_1250000.safetensors \
  --vocab_file F5-TTS-ckpts/F5TTS_v1_Base/vocab.txt \
  --ref_audio "$(pwd)/.venv/lib/python3.12/site-packages/f5_tts/infer/examples/basic/basic_ref_en.wav" \
  --ref_text "Some call me nature, others call me mother nature." \
  --gen_text "Hello, 这是中英文混合测试。" \
  --output_dir outputs --output_file out.wav
```

---

## 5. 目录结构（装好后）

```
F5-TTS/
├── .venv/                 # 虚拟环境（本机生成，不要拷到别的电脑）
├── ffmpeg_dylibs/         # FFmpeg 软链（本机生成，不要拷）
├── F5-TTS-ckpts/F5TTS_v1_Base/   # 模型权重 1.3GB
├── outputs/               # 生成的音频都在这
├── install.sh  tts.sh  tts-vtt.sh  tts_vtt.py
├── tts_server.py  tts-server-action.sh  tts-chat.sh
└── text.txt  subtitle.vtt
```

HuggingFace 缓存（声码器、whisper）在 `~/.cache/huggingface/hub/`。把它也拷到新电脑的同一位置，就能完全离线运行。

---

## 6. 卸载

```bash
rm -rf F5-TTS                                       # 整个目录
rm -rf ~/.cache/huggingface/hub/models--charactr--vocos-mel-24khz \
       ~/.cache/huggingface/hub/models--openai--whisper-large-v3-turbo
```

---

## 7. 常见问题

| 现象 | 原因 | 解决 |
|---|---|---|
| install.sh 提示 Python 是 `x86_64` | 装的是 Intel 版 Python（或终端开了 Rosetta） | 按第 2 步装 python.org 的 arm64 版；终端「显示简介」里取消勾选「使用 Rosetta 打开」 |
| `No matching distribution found for torch>=2.6` | venv 是 x86_64 | 同上，删掉 `.venv` 后重新运行 `./install.sh` |
| `Could not load libtorchcodec` / `FFmpeg is not properly installed` | 没设置 FFmpeg 库路径 | 用脚本运行，或者先 `export DYLD_FALLBACK_LIBRARY_PATH=$(pwd)/ffmpeg_dylibs` |
| 换电脑后直接拷 `.venv` 跑不起来 | venv 和软链绑定了旧路径 | 删掉 `.venv`、`ffmpeg_dylibs`，重新运行 `./install.sh` |
| `Failed building wheel for llvmlite` | 走了源码编译 | `pip install ... --only-binary=:all:` |
| `FileNotFoundError: ...ref_audio` | 参考音频写的是相对路径 | `REF` 改成绝对路径 |
| 卡在下载 `whisper-large-v3-turbo` | `ref_text` 为空，触发了自动转写 | 填上 `REFTXT` |
| 下载时报 `HTTP 429` | 镜像限流 | 会自动重试，等一会儿 |
| 服务启动超时 | 首次加载慢或者报错 | 看 `tts_server.log` |
| 音色不像 / 有杂音 | 参考音频质量差 | 换一段 5～15 秒、安静环境下的清晰录音，`REFTXT` 要逐字对应 |

---

## 8. 其他系统（简要）

**Linux + NVIDIA 显卡**：

```bash
sudo apt install -y ffmpeg python3.12 python3.12-venv
PIP_MIRROR=https://pypi.tuna.tsinghua.edu.cn/simple ./install.sh
```

需要 CUDA 版 torch 时，先按 https://pytorch.org 的命令装 torch，再运行 install.sh。另外脚本里的 `open` 是 macOS 命令，Linux 上把它改成 `xdg-open`，或者删掉那一行。

**Windows**：脚本是 bash 写的，不能直接用。推荐两种方式：

- 用 WSL2 + Ubuntu，按上面 Linux 的方式装
- 原生安装：
  ```powershell
  py -3.12 -m venv .venv
  .venv\Scripts\pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu124
  .venv\Scripts\pip install f5-tts
  $env:HF_ENDPOINT="https://hf-mirror.com"
  .venv\Scripts\f5-tts_infer-gradio      # 用网页界面
  ```
