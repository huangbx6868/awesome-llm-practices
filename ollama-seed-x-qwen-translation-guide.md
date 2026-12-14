# 本地离线翻译工具（Ollama + Seed-X / Qwen）

在 Mac 本机跑大模型做翻译，不联网、不花钱、数据不出本机。
整套东西都放在这一个目录里（程序、模型、脚本、日志），**不依赖系统级安装**，整个目录拷到另一台 Mac 也能用。

| 模型 | 用途 | 大小 | 说明 |
|---|---|---|---|
| `Seed-X-Instruct-7B` (Q4_K_M) | 专用翻译模型 | 4.6 GB | 字节跳动出品，**中译英**质量好、速度快 |
| `qwen3.5:4b` | 通用聊天模型 | 4.0 GB | **英译中**用它；也能做润色、解释、问答 |
| `bge-m3` | 向量模型 | 1.2 GB | 给 RAG 用，与翻译无关 |

参考环境：MacBook Pro M3 Pro / 36 GB 内存 / macOS 26.1 / Ollama 0.40.18。Seed-X 生成速度约 28 token/s。

---

## 1. 目录结构

```
Ollama/
├── bin/            ollama 程序本体（官方 macOS 压缩包解压出来的）
├── models/         模型文件（blobs + manifests），由 OLLAMA_MODELS 指过来
├── logs/           ollama.log 服务日志
├── ollama.pid      运行时生成的进程号
└── scripts/
    ├── env.sh            公共配置：路径、地址、模型名（只改这里）
    ├── ollama-start.sh   启动服务（后台）
    ├── ollama-stop.sh    卸载所有模型 + 停服务
    ├── seed-start.sh     加载 Seed-X 并常驻内存
    ├── seed-stop.sh      从内存卸载 Seed-X
    ├── seed-ask.sh       用 Seed-X 翻译
    ├── qwen-start.sh     加载 Qwen 并常驻内存
    ├── qwen-stop.sh      从内存卸载 Qwen
    ├── qwen-ask.sh       问 Qwen（聊天 / 英译中）
    └── ask.py            真正干活的客户端（上面 *-ask.sh 都调它）
```

---

## 2. 从零安装（新 Mac）

### 2.1 前置条件

- Apple Silicon Mac（M1 及以上），内存 ≥ 16 GB（两个模型同时常驻约需 10 GB）
- 自带的 `python3`（3.10+，脚本只用标准库，**无需 pip 安装任何包**）、`curl`

```bash
python3 --version   # 没有的话执行 xcode-select --install
```

### 2.2 放置 Ollama 程序（便携版，不装到系统）

```bash
mkdir -p ~/Documents/LLMWorkSpace/Ollama/{bin,models,logs,scripts}
cd ~/Documents/LLMWorkSpace/Ollama

# 从 GitHub Releases 下载 macOS 版压缩包，解压到 bin/
curl -L -o /tmp/ollama-darwin.tgz https://github.com/ollama/ollama/releases/latest/download/ollama-darwin.tgz
tar -xzf /tmp/ollama-darwin.tgz -C bin

# 去掉 macOS 的“来自互联网”隔离标记，否则会弹“无法验证开发者”
xattr -dr com.apple.quarantine bin

./bin/ollama --version
```

> 如果 GitHub 下载慢，也可以安装官方 Ollama.app，然后把
> `/Applications/Ollama.app/Contents/Resources/` 里的 `ollama` 及其依赖库拷到 `bin/`。

### 2.3 放置脚本

把本目录的 `scripts/` 整个拷过去（或从这台机器复制），然后：

```bash
chmod +x scripts/*.sh scripts/ask.py
```

### 2.4 下载模型

**关键：** 必须先 `source env.sh`，让 `OLLAMA_MODELS` 指向本目录的 `models/`，否则模型会被下到 `~/.ollama/models`，脚本找不到。

```bash
cd ~/Documents/LLMWorkSpace/Ollama
source scripts/env.sh
scripts/ollama-start.sh

# Seed-X 翻译模型：Ollama 官方库没有，从魔搭社区（ModelScope）拉 GGUF，国内速度快
./bin/ollama pull modelscope.cn/DevQuasar/ByteDance-Seed.Seed-X-Instruct-7B-GGUF:Q4_K_M

# Qwen 通用模型：Ollama 官方库
./bin/ollama pull qwen3.5:4b

./bin/ollama list
```

### 2.5 （可选）加到 PATH，任意目录都能用

在 `~/.zshrc` 末尾加：

```bash
export PATH="$HOME/Documents/LLMWorkSpace/Ollama/scripts:$PATH"
```

然后 `source ~/.zshrc`，之后直接敲 `seed-ask.sh "..."` 即可。下文示例都假设已加 PATH。

---

## 3. 日常使用

### 3.1 一次完整流程

```bash
ollama-start.sh            # ① 启动服务（已在运行会直接提示）
seed-start.sh              # ② 加载 Seed-X 进内存（首次约十几秒，之后常驻）

seed-ask.sh "物体保持原来运动状态的性质叫作惯性。"
# → The property of an object to maintain its original state of motion is called inertia.

ollama-stop.sh             # ③ 用完关掉：卸载所有模型并停服务，释放内存
```

- `*-start.sh` 可以省略：`*-ask.sh` 第一次调用时 Ollama 会自动加载模型，只是第一句会慢。
  但**服务本身**必须先 `ollama-start.sh`。
- 模型以 `keep_alive=-1` 加载，**不会因为空闲自动卸载**，用完记得 `seed-stop.sh` / `ollama-stop.sh`。
- 只想腾内存但保留服务：`seed-stop.sh` 或 `qwen-stop.sh`。
- 看当前加载了什么：`bin/ollama ps`。

### 3.2 Seed-X 翻译（seed-ask.sh）

```bash
seed-ask.sh "中文句子"              # 自动判断方向：含中文 → 译成英文
seed-ask.sh "English text" --to zh  # 指定目标语言（不推荐，见“已知问题”）
echo "中文句子" | seed-ask.sh       # 从标准输入读
seed-ask.sh --raw "完整的自定义 prompt <en>"   # 原样发送，不套格式
```

脚本自动做的事：

1. **套 Seed-X 的固定翻译格式**（Seed-X 没有聊天模板，必须用这种格式走 `/api/generate` + `raw`）：
   ```
   Translate the following Chinese sentence into English:
   <原文> <en>
   ```
   末尾的 `<en>` / `<zh>` 是目标语言标签。如果你的 prompt 末尾已经有标签，脚本就原样发送。
2. **保护 LaTeX 公式**：`$...$`、`$$...$$` 先替换成 `[F0]`、`[F1]` 占位，翻译完再换回来，避免公式被“翻译”坏。
   ```bash
   seed-ask.sh '若 $a>0$，则函数 $f(x)=ax^2$ 开口向上。'
   ```
3. `temperature=0`：同一句每次结果一致，便于批量复现。

### 3.3 Qwen（qwen-ask.sh）—— 英译中 / 润色 / 问答

Qwen 是聊天模型，直接用自然语言下指令，流式输出：

```bash
qwen-ask.sh "把下面这句翻译成中文，只输出译文：The net force on the object is zero."
qwen-ask.sh "润色这段英文，使其更符合教材用语：..."
qwen-ask.sh --think "解释一下这个术语为什么这样翻译：inertia"   # 显示思考过程（灰色，输出到 stderr）
```

### 3.4 批量翻译（逐行）

Seed-X 按**句/段**翻译效果最好，长文先拆行。示例：把 `input.txt` 每一行译成英文，写入 `output.txt`：

```bash
seed-start.sh
while IFS= read -r line; do
  if [[ -z "$line" ]]; then echo; else seed-ask.sh "$line" 2>/dev/null; fi
done < input.txt > output.txt
```

保留原文对照（TSV，方便贴进表格人工校对）：

```bash
while IFS= read -r line; do
  [[ -z "$line" ]] && continue
  printf '%s\t%s\n' "$line" "$(seed-ask.sh "$line" 2>/dev/null)"
done < input.txt > bilingual.tsv
```

### 3.5 在自己的程序里调用（HTTP API）

服务地址 `http://127.0.0.1:11434`，任何语言都能调。Seed-X 的调用方式：

```bash
curl -s http://127.0.0.1:11434/api/generate -d '{
  "model": "modelscope.cn/DevQuasar/ByteDance-Seed.Seed-X-Instruct-7B-GGUF:Q4_K_M",
  "prompt": "Translate the following Chinese sentence into English:\n今天天气很好。 <en>",
  "raw": true, "stream": false, "keep_alive": -1,
  "options": {"temperature": 0, "num_predict": 2048, "num_ctx": 4096}
}' | python3 -c 'import json,sys; print(json.load(sys.stdin)["response"].strip())'
```

注意 `raw: true` 和 `num_ctx: 4096` 都不能少（原因见下节）。Python 写法直接参考 `scripts/ask.py` 里的 `seed()` 函数。

---

## 4. 已知问题与注意事项（踩过的坑）

| 问题 | 原因 / 处理 |
|---|---|
| **Seed-X 英译中输出和原文无关的句子** | 这份社区转换的 GGUF 分词有问题，中译英正常、英译中不可靠。**英译中请用 `qwen-ask.sh`**。脚本在 `--to zh` 时会打印警告。 |
| 不 `source env.sh` 直接跑 `bin/ollama`，提示找不到模型 | 没设 `OLLAMA_MODELS`，会去 `~/.ollama/models` 找。所有脚本都已经自动 source，手动用 `bin/ollama` 时先 `source scripts/env.sh`。 |
| 每次调用 Seed-X 都重新加载、很慢 | 加载时和调用时的 `num_ctx` 不一致，Ollama 会按新参数重载。统一用 `env.sh` 里的 `SEED_NUM_CTX`（默认 4096）。 |
| Seed-X 吃内存比预期多 | 默认上下文 32768 会多占约 4 GB，逐句翻译 4096 足够；需要翻超长段落再调大 `SEED_NUM_CTX`。 |
| 用聊天接口 `/api/chat` 调 Seed-X 效果很差 | Seed-X 没有聊天模板，必须 `/api/generate` + `raw: true` + 固定翻译格式。 |
| 公式被翻坏 | 公式要用 `$...$` 包起来，脚本才会遮住。注意命令行里用**单引号**，否则 `$a` 会被 shell 当变量展开。 |
| `连不上 http://127.0.0.1:11434` | 服务没启动，先 `ollama-start.sh`；启动失败看 `tail -50 logs/ollama.log`。 |
| 首次运行弹“无法验证开发者” | `xattr -dr com.apple.quarantine bin` |
| 端口被占用 | 系统里可能还开着 Ollama.app（也用 11434）。退出它，或改 `env.sh` 里的 `OLLAMA_HOST` 端口。 |

---

## 5. 扩展到别的翻译任务

### 5.1 其他语种

Seed-X 支持 28 种语言（日、韩、法、德、西、俄、阿拉伯等），格式相同，只换语言名和末尾标签。脚本自动模式只处理中英，其他语种用 `--raw`：

```bash
seed-ask.sh --raw $'Translate the following Chinese sentence into Japanese:\n物体保持原来运动状态的性质叫作惯性。 <ja>'
```

如需常用，可在 `ask.py` 的 `--to` 选项里加语种（`choices` 和 `src_name/tgt_name` 两处）。
注意：受当前 GGUF 分词问题影响，**目标语言非英语时先抽几句人工核对**，不行就换 Qwen。

### 5.2 换模型 / 加模型

1. `source scripts/env.sh && bin/ollama pull <模型名>`
2. 改 `env.sh` 里的 `SEED_MODEL` 或 `QWEN_MODEL`
3. 想要一个新的独立命令，照抄 `qwen-*.sh` 三件套，改模型变量即可

找到更好的 Seed-X GGUF（解决英译中问题）时，只需 pull 新的并改 `SEED_MODEL`，其他都不用动。

### 5.3 推荐工作流

1. **术语先行**：专业文本（如教材、试题）先整理一份中英术语表，翻完用 `grep` 检查术语是否统一。
2. **Seed-X 出初稿**（中译英快而准）→ **Qwen 润色/核对**（“对照原文检查这句译文是否有漏译”）。
3. 按句/段拆分，保留原文对照（3.4 的 TSV 写法），方便人工抽检。
4. 翻完 `ollama-stop.sh` 释放内存。

---

## 6. 命令速查

```bash
ollama-start.sh / ollama-stop.sh       # 服务 开 / 关（关时自动卸载所有模型）
seed-start.sh  / seed-stop.sh          # Seed-X 加载 / 卸载
qwen-start.sh  / qwen-stop.sh          # Qwen 加载 / 卸载
seed-ask.sh "中文"                      # 中译英
qwen-ask.sh "翻译成中文：English"        # 英译中 / 通用
bin/ollama ps                          # 当前内存中的模型
bin/ollama list                        # 已下载的模型（需先 source env.sh）
tail -f logs/ollama.log                # 看服务日志
```
