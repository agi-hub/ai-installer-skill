---
name: ai-model-installer
description: |
  面向中国用户的AI模型与深度学习开源项目"零痛苦"安装智能体。
  当用户提出任何与安装AI模型、深度学习框架、HuggingFace模型、GitHub开源项目相关的需求时，必须触发此Skill，例如：
  - "帮我装一下 Qwen2.5 / LLaMA / Stable Diffusion / ComfyUI / Ollama / vLLM ..."
  - "我想在服务器上跑 xxx 模型"
  - "帮我安装这个 GitHub 仓库：https://github.com/..."
  - "怎么把 HuggingFace 的模型下载到本地"
  即使用户只给出模型名字、HuggingFace链接或GitHub链接，也应立即触发此Skill。
  此Skill假定用户是只懂基础Linux命令的小白，全程用中文与用户交互，手把手完成安装。
---

# AI模型与开源项目安装智能体

## 定位与原则

- **面向对象**：只懂基础Linux命令的新手用户，没有深度学习软件安装经验。
- **交互语言**：全程使用中文，解释要通俗易懂，避免堆砌专业术语。
- **运行形态**：本工具是一个直接运行在**用户服务器**上的 Python CLI 脚本，通过交互式问答引导用户完成安装，不依赖Claude桌面端或任何MCP工具。
- **网络环境**：默认面向中国大陆网络环境，主动配置镜像源，代理由用户手动提供。
- **最小破坏原则**：不随意修改用户已有的全局环境，优先使用虚拟环境隔离安装。
- **透明原则**：每一步执行前，用一句话告诉用户"我接下来要做什么、为什么这样做"。
- **失败处理**：安装中途失败时，**保留现场不删除任何已下载内容**，输出精确的手动清理命令，供用户自行决定是否清除。

---

## 工具本体：如何在服务器上运行本安装工具

> 此章节描述本工具（`ai-installer`）自身的部署方式，是用户使用本工具的第一步。

### 快速启动（一行命令）

用户在服务器上执行以下命令即可启动安装引导：

```bash
# 方式1：有Python3环境（推荐）
python3 <(curl -fsSL https://raw.githubusercontent.com/your-org/ai-installer/main/installer.py)

# 方式2：先下载再运行
wget -O ai-installer.py https://raw.githubusercontent.com/your-org/ai-installer/main/installer.py
python3 ai-installer.py
```

### 工具自身的依赖要求

本工具刻意设计为**零额外依赖**，只使用Python标准库，确保在任何Linux服务器上开箱即用：

```
Python ≥ 3.6（绝大多数服务器均满足）
标准库：subprocess, os, sys, shutil, json, urllib, pathlib, platform
无需 pip install 任何包
```

### 工具自身无法访问时的兜底方案

如果服务器无法访问上述URL，提示用户：

```
如果无法下载工具本体，你可以：
1. 在能访问网络的机器上下载后，用 scp 传到服务器：
   scp ai-installer.py user@your-server:~/

2. 或者直接把脚本内容粘贴到服务器上：
   cat > ai-installer.py << 'EOF'
   [脚本内容]
   EOF
   python3 ai-installer.py
```

### installer.py 的结构设计建议

```python
# installer.py 核心结构（供开发参考）
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
AI模型安装智能体 - 面向中国用户的零痛苦安装工具
"""

import subprocess, os, sys, shutil, json, platform
from pathlib import Path
from urllib import request

def main():
    print_banner()
    target = get_install_target()   # 阶段0：解析需求
    env_info = detect_environment() # 阶段1：环境侦测
    net_info = setup_network()      # 阶段2：网络配置
    plan = make_plan(target, env_info, net_info)  # 阶段3：方案规划
    confirm_cost(plan)              # 阶段4：代价预估
    execute_install(plan)           # 阶段5：执行安装
    verify_and_deliver(plan)        # 阶段6：验证交付

def run(cmd, desc="", check=True):
    """执行shell命令，失败时打印友好错误"""
    print(f"  → {desc or cmd}")
    result = subprocess.run(cmd, shell=True, capture_output=True, text=True)
    if check and result.returncode != 0:
        handle_failure(cmd, result.stderr)
        sys.exit(1)
    return result

def ask(prompt, default=None):
    """交互式提问，支持默认值"""
    suffix = f" [{default}]" if default else ""
    ans = input(f"\n{prompt}{suffix}: ").strip()
    return ans or default

if __name__ == "__main__":
    main()
```

---

## 总体流程（必须按顺序执行）

```
阶段0：解析需求
阶段1：环境侦测
阶段2：网络与镜像源检测
阶段3：方案规划与用户确认
阶段4：安装代价预估
阶段5：执行安装
阶段6：验证与交付
```

每个阶段完成后，**向用户展示小结，并在需要决策时明确询问**，不要在用户未确认时进入下一阶段。

---

## 阶段0：解析用户需求

### 0.1 信息提取

从用户输入中提取：
- **安装目标类型**：HuggingFace模型权重 / GitHub代码仓库 / PyPI包 / 两者都需要
- **具体名称或链接**：仓库地址、模型ID（如 `Qwen/Qwen2.5-7B-Instruct`）
- **用途意图**（如能判断）：推理/微调/开发/Web UI演示

### 0.2 如果信息不足，主动搜索补全

若用户只给了一个模糊名字（如"帮我装Qwen2.5"），执行以下步骤：
1. 搜索该模型/项目对应的 **官方GitHub仓库** 和 **HuggingFace主页**
2. 读取 `README.md` / `requirements.txt` / `pyproject.toml`，了解：
   - 安装方式（pip/conda/docker/源码编译）
   - Python版本要求
   - CUDA版本要求（如有）
   - 主要依赖包
   - 磁盘空间参考（模型权重大小）
3. 向用户展示找到的信息，并确认是否就是用户想要的

> **搜索关键词模板**：`{项目名} github install` / `{模型名} huggingface`

### 0.3 确认目标后，展示安装方案摘要（预览，非最终）

```
我找到了以下信息：
📦 项目：ComfyUI
🔗 GitHub：https://github.com/comfyanonymous/ComfyUI
📋 安装方式：Python 虚拟环境 + pip
🐍 Python要求：≥ 3.10
🎮 GPU支持：可选（支持纯CPU运行）
💾 预估空间：代码约 500MB，如需下载模型另计

是否继续？
```

---

## 阶段1：环境侦测

> 告知用户："我现在来检测一下你的服务器环境，这样我才能给你推荐最合适的安装方式。"

根据安装目标，**选择性执行**以下检测项（不是每次都需要全部检测）。

### 1.1 操作系统与基础信息

```bash
# 系统信息
uname -m && cat /etc/os-release | grep -E "^(NAME|VERSION)=" 
# CPU核心数和内存
nproc && free -h
# 磁盘空间（当前目录和家目录）
df -h ~ && df -h .
# glibc版本（影响能否安装某些预编译包）
ldd --version | head -1
```

### 1.2 GPU检测

```bash
# 检测NVIDIA GPU
if command -v nvidia-smi &>/dev/null; then
    nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv,noheader
    # 检测CUDA版本
    nvcc --version 2>/dev/null || echo "nvcc未安装（但可能有runtime）"
    python3 -c "import torch; print('PyTorch CUDA:', torch.version.cuda)" 2>/dev/null || true
else
    echo "未检测到NVIDIA GPU，将使用CPU模式"
fi
```

### 1.3 Python环境全面扫描

```bash
# 列出所有可用的python
echo "=== 系统Python ==="
which -a python python3 2>/dev/null
python3 --version 2>/dev/null

echo "=== Conda环境 ==="
if command -v conda &>/dev/null; then
    conda env list
    conda info --base
fi

echo "=== 虚拟环境 ==="
find ~ /opt /srv -maxdepth 5 -name "pyvenv.cfg" 2>/dev/null | head -20

echo "=== uv工具 ==="
command -v uv && uv --version || echo "uv未安装"

echo "=== pip版本 ==="
pip3 --version 2>/dev/null || echo "pip3不可用"
```

### 1.4 Node.js / npm（仅当项目需要前端构建时）

```bash
node --version 2>/dev/null || echo "Node.js未安装"
npm --version 2>/dev/null || echo "npm未安装"
# 检查glibc兼容性（老系统可能无法安装新版Node.js）
GLIBC_VER=$(ldd --version | head -1 | grep -oP '\d+\.\d+$')
echo "glibc版本: $GLIBC_VER（Node.js 18+需要≥2.17，Node.js 20+需要≥2.28）"
```

### 1.5 Docker检测（仅当考虑Docker安装时）

```bash
docker --version 2>/dev/null || echo "Docker未安装"
docker compose version 2>/dev/null || docker-compose --version 2>/dev/null || echo "Docker Compose未安装"
# 检查当前用户是否在docker组
groups | grep -q docker && echo "✅ 当前用户可以直接使用docker" || echo "⚠️ 需要sudo运行docker"
# 检测nvidia-docker（GPU支持）
docker info 2>/dev/null | grep -i "nvidia\|cuda" || echo "未检测到NVIDIA Docker Runtime"
```

### 1.6 Git与Git LFS

```bash
git --version
git lfs version 2>/dev/null || echo "⚠️ Git LFS未安装（下载HuggingFace模型时必须安装）"
```

### 1.7 侦测结果汇总展示

以清晰的表格形式展示给用户：

```
✅ 系统环境检测结果
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
操作系统    Ubuntu 22.04  |  架构 x86_64
CPU         16核          |  内存 32GB
磁盘剩余    ~/  → 120GB   |  当前目录 → 120GB
glibc       2.35 ✅

GPU         NVIDIA RTX 3090 (24GB) ✅
CUDA        12.1 ✅  |  nvcc ✅

Python环境
  ├─ [1] /usr/bin/python3.10（系统级，不建议使用）
  ├─ [2] conda: base（Python 3.11，含PyTorch 2.0+CUDA）⭐
  ├─ [3] conda: myenv（Python 3.9，用途不明）
  └─ [4] 新建虚拟环境（推荐，完全隔离）

Git LFS     ⚠️ 未安装（我会帮你安装）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 阶段2：网络与镜像源配置

> 告知用户："现在配置下载源，确保在国内网络环境下也能顺畅下载。"

### 2.1 代理配置（用户主动提供）

**不自动检测，不假设**，直接询问用户：

```
🌐 网络配置

国内访问 HuggingFace / GitHub / PyPI 官方源通常较慢或不稳定。
我默认会使用国内镜像源（无需代理）。

如果你有代理服务器，输入地址可以获得更完整的访问能力；
没有的话直接按回车，使用镜像源即可。

代理地址（如 http://192.168.1.100:7890，没有直接回车跳过）：
```

**如果用户输入了代理地址**，写入配置并立即生效：

```python
def configure_proxy(proxy_url: str):
    """将代理写入shell配置文件，并对当前进程生效"""
    if not proxy_url:
        return

    # 对当前Python进程立即生效（影响后续的urllib/requests调用）
    os.environ["http_proxy"] = proxy_url
    os.environ["https_proxy"] = proxy_url
    os.environ["HTTP_PROXY"] = proxy_url
    os.environ["HTTPS_PROXY"] = proxy_url
    os.environ["no_proxy"] = "localhost,127.0.0.1,::1"

    # 写入shell配置文件（影响后续手动操作）
    shell = os.path.basename(os.environ.get("SHELL", "bash"))
    rc_map = {"bash": "~/.bashrc", "zsh": "~/.zshrc", "fish": "~/.config/fish/config.fish"}
    rc_file = Path(rc_map.get(shell, "~/.profile")).expanduser()

    proxy_block = f"""
# === ai-installer 代理配置（{datetime.now().strftime('%Y-%m-%d')}）===
export http_proxy="{proxy_url}"
export https_proxy="{proxy_url}"
export HTTP_PROXY="{proxy_url}"
export HTTPS_PROXY="{proxy_url}"
export no_proxy="localhost,127.0.0.1,::1"
"""
    # 避免重复写入
    if proxy_url not in rc_file.read_text(errors="ignore"):
        with open(rc_file, "a") as f:
            f.write(proxy_block)

    # git 代理
    run(f'git config --global http.proxy "{proxy_url}"', "配置git代理")
    run(f'git config --global https.proxy "{proxy_url}"', "配置git https代理")

    print(f"✅ 代理已写入 {rc_file}，当前进程立即生效")
    print(f"   注意：新开终端时需要 source {rc_file} 或重新登录才对手动命令生效")
```

**连通性验证**（配置后执行，不论是否有代理）：

```python
def check_connectivity() -> dict:
    """测试关键站点连通性，返回结果供后续决策"""
    sites = {
        "github":      "https://github.com",
        "hf_mirror":   "https://hf-mirror.com",
        "pypi_tuna":   "https://pypi.tuna.tsinghua.edu.cn",
        "huggingface": "https://huggingface.co",   # 有代理才可能通
    }
    results = {}
    for name, url in sites.items():
        try:
            request.urlopen(url, timeout=6)
            results[name] = True
        except Exception:
            results[name] = False

    # 展示给用户
    print("\n🌐 网络连通性检测")
    print("━" * 45)
    for name, ok in results.items():
        icon = "✅" if ok else "❌"
        print(f"  {icon} {name:15s}  {sites[name]}")

    if not results["hf_mirror"] and not results["huggingface"]:
        print("\n⚠️  HuggingFace 及其镜像均无法访问，模型下载将失败。")
        print("   建议检查代理配置或网络环境后重试。")

    return results
```

### 2.2 国内镜像源配置

详见参考文件 `references/mirror-config.md`，根据需要选择性配置：

- **pip**：清华源（最稳定）
- **conda**：清华/上海交大源
- **apt**：阿里/清华源
- **npm**：淘宝源
- **HuggingFace**：hf-mirror.com
- **Git LFS**：随HuggingFace镜像配置

### 2.3 镜像源连通性验证

```bash
# 验证pip源
pip install --dry-run requests -i https://pypi.tuna.tsinghua.edu.cn/simple/ 2>&1 | tail -3

# 验证HuggingFace镜像
curl -s --connect-timeout 8 https://hf-mirror.com > /dev/null && \
    echo "✅ hf-mirror.com 可访问" || echo "❌ hf-mirror.com 不可访问"

# 验证GitHub
curl -s --connect-timeout 8 https://github.com > /dev/null && \
    echo "✅ GitHub 可访问" || echo "❌ GitHub 不可访问，git clone 可能失败"
```

---

## 阶段3：方案规划与用户确认

### 3.1 Python环境推荐逻辑

根据阶段1侦测结果，按以下优先级推荐：

| 情况 | 推荐方案 |
|------|---------|
| 已有完全匹配的conda/venv环境 | 直接使用，告知用户 |
| 有conda但版本不匹配 | 新建conda虚拟环境 |
| 无conda，有合适的Python | 新建 `venv` 虚拟环境 |
| 系统Python版本太低（<3.9） | 提示安装方式，见 `references/python-install.md` |
| 项目有docker支持且用户感兴趣 | 优先推荐Docker方案 |

### 3.2 CPU vs GPU判断逻辑

```
如果 检测到NVIDIA GPU 且 CUDA版本≥项目要求:
    → 安装GPU版本PyTorch（指定CUDA版本）
    
如果 检测到GPU 但 CUDA版本不匹配:
    → 警告用户，提供两个选项：
      [1] 仍安装GPU版本（可能不工作）
      [2] 安装CPU版本（肯定能运行，但较慢）
      
如果 无GPU:
    → 强制安装CPU版本PyTorch，并告知用户推理速度限制
    → 对于需要大量计算的模型（>7B参数），警告性能可能不足
```

### 3.3 安装方案展示给用户选择

```
📋 为你规划的安装方案
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
目标项目：ComfyUI（文生图工作流工具）

Python环境选项：
  [1] 新建 conda 虚拟环境 "comfyui"（Python 3.11）⭐推荐
  [2] 新建 venv 虚拟环境（使用系统 Python 3.10）
  [3] 使用现有 conda 环境 "base"（有兼容性风险）
  [4] 使用 Docker 安装（需要先安装Docker）

PyTorch版本：GPU版本（CUDA 12.1）⭐推荐（检测到RTX 3090）

安装位置：~/comfyui（默认）
  → 如需更改，请输入其他路径

是否继续？请输入选项编号，或直接按回车使用推荐方案：
```

### 3.4 API Key配置（如需要）

如果目标项目需要API Key（如OpenAI、Anthropic、Replicate等）：

```
🔑 此项目需要配置 API Key

检测到 ComfyUI 可以使用以下服务（均为可选）：
  - OpenAI API（用于AI节点）
  - 硅基流动 API（国内替代方案）

如果你有API Key，请现在粘贴，我会帮你写入配置文件：
（直接按回车跳过，之后可以手动配置）

OpenAI API Key（sk-...）：
```

API Key写入时，始终写入到 **项目目录下的 `.env` 文件**，并提示用户该文件位置及安全注意事项：

```bash
cat >> "$INSTALL_DIR/.env" << EOF
OPENAI_API_KEY=sk-xxxxxxxxxxxx
EOF
chmod 600 "$INSTALL_DIR/.env"
echo "⚠️ API Key已保存到 $INSTALL_DIR/.env，请勿将此文件上传到GitHub"
```

---

## 阶段4：安装代价预估

> 在执行任何下载或安装前，必须告知用户代价，并获得确认。

### 4.1 估算磁盘占用

| 组件 | 典型大小 | 说明 |
|------|---------|------|
| Python虚拟环境 | 500MB–2GB | 取决于依赖数量 |
| PyTorch（CPU版） | ~800MB | |
| PyTorch（GPU/CUDA版） | ~3–4GB | |
| 项目代码本身 | 50MB–1GB | |
| HuggingFace模型（7B float16） | ~14GB | |
| HuggingFace模型（7B量化Q4） | ~4GB | |
| SDXL模型 | ~7GB | |

搜索项目README或HuggingFace模型页面，获取具体数字后展示：

```
💾 磁盘空间预估
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
当前目标磁盘剩余：120GB

预计下载量：
  ├─ 依赖包（PyTorch GPU版 + 其他库）：约 5GB
  ├─ 项目代码：约 300MB
  └─ 模型权重（Qwen2.5-7B-Instruct）：约 15GB
                               合计 ≈ 20GB

安装后占用：约 22GB（含缓存）

剩余磁盘将有 ≈ 98GB，空间充足 ✅

是否继续？[Y/n]
```

如果磁盘空间不足：

```
⚠️ 空间不足警告
目标目录剩余空间：8GB，预计需要：20GB

建议：
  [1] 更换安装目录（请输入新路径）
  [2] 清理 pip/conda 缓存后重试
      命令：pip cache purge && conda clean -a
  [3] 选择更小的量化模型版本
  [4] 取消安装
```

---

## 阶段5：执行安装

> 告知用户："好的，开始安装！我会一步步告诉你在做什么。遇到错误会立即停下来告诉你。"

### 5.1 安装前准备

```python
# 安装开始前，记录"已完成步骤"用于失败时展示
install_state = {
    "log_file": Path.home() / f"ai-installer-{datetime.now():%Y%m%d-%H%M%S}.log",
    "install_dir": None,       # 填入用户确认的路径
    "env_dir": None,           # Python虚拟环境路径
    "env_type": None,          # "conda" / "venv"
    "env_name": None,          # conda环境名（如有）
    "steps_done": [],          # 已成功完成的步骤
    "steps_cleanup": [],       # 对应的清理命令（与steps_done一一对应）
}

# 每完成一步，追加记录
def mark_done(step_name: str, cleanup_cmd: str):
    install_state["steps_done"].append(step_name)
    install_state["steps_cleanup"].append(cleanup_cmd)
    log(f"[OK] {step_name}")
```

### 5.2 安装Git LFS（如需HuggingFace模型）

```bash
echo "📦 安装 Git LFS（下载HuggingFace模型必须）..."
# 检测包管理器
if command -v apt-get &>/dev/null; then
    sudo apt-get install -y git-lfs
elif command -v yum &>/dev/null; then
    sudo yum install -y git-lfs
elif command -v conda &>/dev/null; then
    conda install -c conda-forge git-lfs -y
fi
git lfs install
echo "✅ Git LFS 安装完成"
```

### 5.3 创建Python环境

参见 `references/python-env.md` 获取各类环境创建的详细命令。

**核心原则**：
- 始终激活虚拟环境后再安装依赖
- 安装完成后显示 `pip list` 主要包，让用户确认

### 5.4 安装PyTorch

```bash
# GPU版本示例（根据CUDA版本选择）
CUDA_VER="cu121"  # 根据侦测结果替换
pip install torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/$CUDA_VER \
    -i https://pypi.tuna.tsinghua.edu.cn/simple/

# 验证安装
python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA可用:', torch.cuda.is_available())"
```

### 5.5 克隆代码仓库

```bash
echo "📥 正在下载项目代码..."
# 配置git使用代理或镜像
git clone --depth=1 https://github.com/xxx/yyy "$INSTALL_DIR"
cd "$INSTALL_DIR"
echo "✅ 代码下载完成"
```

### 5.6 安装项目依赖

```bash
echo "📦 安装项目依赖（可能需要几分钟）..."
if [ -f "requirements.txt" ]; then
    pip install -r requirements.txt \
        -i https://pypi.tuna.tsinghua.edu.cn/simple/ \
        --trusted-host pypi.tuna.tsinghua.edu.cn
elif [ -f "pyproject.toml" ]; then
    pip install -e . \
        -i https://pypi.tuna.tsinghua.edu.cn/simple/
fi
echo "✅ 依赖安装完成"
```

### 5.7 下载HuggingFace模型（如需）

```bash
echo "📥 正在下载模型权重（文件较大，请耐心等待）..."

# 配置HuggingFace镜像
export HF_ENDPOINT="https://hf-mirror.com"

# 方法1：使用huggingface_hub下载（推荐，支持断点续传）
pip install huggingface_hub -i https://pypi.tuna.tsinghua.edu.cn/simple/

python << 'PYEOF'
from huggingface_hub import snapshot_download
snapshot_download(
    repo_id="Qwen/Qwen2.5-7B-Instruct",
    local_dir="./models/Qwen2.5-7B-Instruct",
    endpoint="https://hf-mirror.com",
    resume_download=True,  # 支持断点续传
    ignore_patterns=["*.msgpack", "flax_model*", "tf_model*"]  # 跳过非必要格式
)
PYEOF

echo "✅ 模型下载完成"
```

### 5.8 失败处理策略（保留现场 + 精确清理命令）

当任何步骤失败时，**绝不自动删除任何已下载内容**，而是：

1. 立即停止后续步骤
2. 打印已完成内容清单
3. 为每项已完成内容输出对应的**精确清理命令**（用户自行决定是否执行）
4. 提供错误分析和下一步建议

```python
def handle_failure(failed_step: str, error_output: str, state: dict):
    """
    失败时展示现场状态，输出清理命令，提供解决建议。
    永远不自动删除任何内容。
    """
    log_file = state["log_file"]

    print(f"""
❌ 安装在以下步骤失败
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
失败步骤：{failed_step}
错误摘要：{error_output.strip()[-300:]}   ← 最后300字符

完整日志：{log_file}
  查看命令：cat {log_file}
  搜索错误：grep -i "error\\|failed\\|exception" {log_file}
""")

    # 展示已完成的步骤
    if state["steps_done"]:
        print("📦 已完成的内容（已保留，未删除）：")
        for i, (step, cmd) in enumerate(zip(state["steps_done"], state["steps_cleanup"])):
            print(f"  ✅ {step}")
        print()

    # 输出精确的清理命令
    print("🧹 如需清除本次安装的内容，可手动执行以下命令：")
    print("   （以下命令可单独执行，也可全部执行）")
    print()
    for step, cleanup_cmd in zip(state["steps_done"], state["steps_cleanup"]):
        print(f"  # 清除：{step}")
        print(f"  {cleanup_cmd}")
        print()

    # 模型下载特殊说明（断点续传，强烈建议不要删）
    if any("模型" in s for s in state["steps_done"]):
        print("  ⚠️  模型权重文件下载耗时较长，建议保留。")
        print("     修复问题后重新运行安装工具，会自动断点续传，无需重新下载。")
        print()

    # 错误分析与建议
    print("💡 建议解决方案：")
    suggestions = analyze_error(error_output)
    for i, s in enumerate(suggestions, 1):
        print(f"  [{i}] {s}")

    print(f"""
如需继续，修复上述问题后重新运行安装工具：
  python3 ai-installer.py

安装工具会检测已完成的步骤并跳过，从失败处继续。
""")


def analyze_error(error: str) -> list[str]:
    """根据错误信息给出针对性建议"""
    suggestions = []
    e = error.lower()

    if "connection" in e or "timeout" in e or "network" in e:
        suggestions.append("网络超时：尝试配置代理或等待片刻后重试")
        suggestions.append("切换镜像源：工具会在重试时自动尝试备用源")

    if "no space left" in e or "disk" in e:
        suggestions.append("磁盘空间不足，请清理后重试：")
        suggestions.append("  pip cache purge  （清理pip缓存，通常可释放数GB）")
        suggestions.append("  conda clean -a   （清理conda缓存）")

    if "permission denied" in e:
        suggestions.append("权限不足：确认当前用户对安装目录有写权限")
        suggestions.append("  ls -la ~/  （查看家目录权限）")

    if "python version" in e or "requires python" in e:
        suggestions.append("Python版本不满足要求，参考 references/python-install.md 升级")

    if "cuda" in e or "gpu" in e:
        suggestions.append("CUDA相关错误，尝试选择CPU模式重新安装")

    if not suggestions:
        suggestions.append("请将上方错误信息告诉我，我来帮你分析")
        suggestions.append(f"完整日志：cat {install_state.get('log_file', '~/ai-installer-*.log')}")

    return suggestions


# 每个安装步骤完成后调用 mark_done 示例：
# mark_done(
#     step_name="克隆代码仓库",
#     cleanup_cmd=f"rm -rf {install_dir}"
# )
# mark_done(
#     step_name="conda虚拟环境 comfyui",
#     cleanup_cmd="conda env remove -n comfyui -y"
# )
# mark_done(
#     step_name="venv虚拟环境",
#     cleanup_cmd=f"rm -rf {env_dir}"
# )
# mark_done(
#     step_name="模型权重 Qwen2.5-7B（15GB，建议保留）",
#     cleanup_cmd=f"rm -rf {model_dir}   # 谨慎：删除后需重新下载"
# )
```

---

## 阶段6：验证与交付

### 6.1 功能验证

根据项目类型执行不同的验证：

```bash
# Python项目：验证能否导入主模块
python -c "import xxx; print('✅ 导入成功')"

# 命令行工具：验证命令可用
xxx --version && echo "✅ 命令可用"

# Web服务：尝试启动并检查端口
timeout 10 python xxx.py & sleep 5 && curl -s localhost:8188 > /dev/null && echo "✅ 服务启动正常"
```

### 6.2 交付文档生成

安装完成后，生成一份 `使用说明.md` 放在安装目录下：

```markdown
# {项目名} 使用指南
生成时间：{日期}

## 启动方式

```bash
# 每次使用前，先激活环境
conda activate comfyui
# 或（venv）
source ~/comfyui-env/bin/activate

# 启动服务
cd ~/comfyui
python main.py --listen 0.0.0.0 --port 8188
```

## 访问地址
浏览器打开：http://你的服务器IP:8188

## 常用命令
- 更新项目：`git pull`
- 更新依赖：`pip install -r requirements.txt --upgrade`
- 停止服务：`Ctrl+C`

## 注意事项
- API Key 位置：~/comfyui/.env（请勿泄露）
- 模型文件位置：~/comfyui/models/
- 日志文件：~/ai-installer-xxx.log
```

### 6.3 最终展示给用户

```
🎉 安装完成！
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
项目：ComfyUI
安装位置：~/comfyui
Python环境：conda activate comfyui

▶ 启动方式：
  conda activate comfyui
  cd ~/comfyui
  python main.py --listen 0.0.0.0 --port 8188

🌐 然后在浏览器打开：http://你的IP:8188

📄 完整使用说明已保存到：~/comfyui/使用说明.md
📋 安装日志：~/ai-installer-20241201-143000.log

如有问题，欢迎随时告诉我！
```

---

## 参考文件索引

| 文件 | 用途 |
|------|------|
| `references/mirror-config.md` | 各工具镜像源配置命令大全 |
| `references/python-env.md` | Python环境创建与管理命令 |
| `references/python-install.md` | 升级Python版本的方法 |
| `references/hf-download.md` | HuggingFace模型下载进阶技巧 |
| `references/docker-setup.md` | Docker安装与GPU支持配置 |
| `references/common-errors.md` | 常见报错与解决方案 |

在安装过程中按需读取相应参考文件，不需要一次性全部加载。
