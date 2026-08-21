# HuggingFace 模型下载进阶指南

## 工具选择

| 工具 | 适用场景 | 断点续传 | 速度 |
|------|---------|---------|------|
| `huggingface-cli` | 通用，推荐 | ✅ | ⭐⭐⭐ |
| `snapshot_download` | Python脚本中使用 | ✅ | ⭐⭐⭐ |
| `git clone` + LFS | 需要完整git历史 | ❌（LFS不续传） | ⭐⭐ |
| `wget`/`curl` | 下载单个文件 | ⚠️（wget -c） | ⭐⭐ |
| `hfd.sh` 脚本 | 多线程加速 | ✅ | ⭐⭐⭐⭐ |

---

## 方法1：huggingface-cli（推荐）

```bash
# 安装
pip install huggingface_hub -i https://pypi.tuna.tsinghua.edu.cn/simple/

# 下载整个模型（自动断点续传）
HF_ENDPOINT=https://hf-mirror.com \
huggingface-cli download \
    Qwen/Qwen2.5-7B-Instruct \
    --local-dir ./models/Qwen2.5-7B-Instruct \
    --resume-download

# 只下载必要文件（节省空间，跳过TF/Flax格式）
HF_ENDPOINT=https://hf-mirror.com \
huggingface-cli download \
    Qwen/Qwen2.5-7B-Instruct \
    --local-dir ./models/Qwen2.5-7B-Instruct \
    --include "*.safetensors" "*.json" "tokenizer*" \
    --exclude "*.msgpack" "flax_model*" "tf_model*" \
    --resume-download

# 下载数据集
HF_ENDPOINT=https://hf-mirror.com \
huggingface-cli download \
    --repo-type dataset \
    datasets/alpaca-cleaned \
    --local-dir ./datasets/alpaca
```

---

## 方法2：Python 代码下载

```python
import os
from huggingface_hub import snapshot_download, hf_hub_download

# 设置镜像
os.environ["HF_ENDPOINT"] = "https://hf-mirror.com"

# 下载整个仓库
local_dir = snapshot_download(
    repo_id="Qwen/Qwen2.5-7B-Instruct",
    local_dir="./models/Qwen2.5-7B-Instruct",
    resume_download=True,
    ignore_patterns=[
        "*.msgpack",
        "flax_model*",
        "tf_model*",
        "*.ot",
        "rust_model.ot"
    ]
)
print(f"模型已下载到: {local_dir}")

# 只下载单个文件
hf_hub_download(
    repo_id="Qwen/Qwen2.5-7B-Instruct",
    filename="config.json",
    local_dir="./models"
)
```

---

## 方法3：hfd.sh 多线程下载脚本（最快）

```bash
# 下载脚本
wget https://hf-mirror.com/hfd/hfd.sh
chmod +x hfd.sh

# 下载模型（aria2多线程）
sudo apt-get install -y aria2  # 先安装aria2
./hfd.sh Qwen/Qwen2.5-7B-Instruct \
    --tool aria2c \
    -x 4 \
    --hf_username 你的HF用户名 \  # 如果是私有模型才需要
    --hf_token 你的HF_TOKEN        # 私有模型需要
```

---

## 需要登录的模型（如 Meta-Llama）

```bash
# 1. 先在 huggingface.co 上登录并申请访问权限
# 2. 在 HF 设置页面生成 Access Token
# 3. 登录 CLI
HF_ENDPOINT=https://hf-mirror.com huggingface-cli login
# 粘贴你的 Token

# 之后正常下载即可，凭据会自动保存
```

---

## 下载进度与断点续传

```bash
# 查看下载进度（文件大小）
du -sh ./models/Qwen2.5-7B-Instruct/

# 如果下载中断，重新运行同样的命令会自动续传
# 不需要删除已下载的内容

# 验证文件完整性（比较文件数量）
ls ./models/Qwen2.5-7B-Instruct/*.safetensors | wc -l
```

---

## 常见模型大小参考

| 模型 | 精度 | 大小 | 建议显存 |
|------|------|------|---------|
| Qwen2.5-0.5B | float16 | ~1GB | 2GB |
| Qwen2.5-7B | float16 | ~15GB | 16GB |
| Qwen2.5-7B | Q4_K_M (量化) | ~5GB | 8GB |
| Qwen2.5-72B | float16 | ~145GB | 多卡 |
| Qwen2.5-72B | Q4_K_M | ~45GB | 48GB |
| SDXL-base | float16 | ~7GB | 8GB |
| SD 1.5 | float16 | ~4GB | 6GB |
| Whisper-large-v3 | float32 | ~3GB | 4GB |

---

## 模型文件格式说明

| 格式 | 说明 | 建议 |
|------|------|------|
| `.safetensors` | 新格式，安全，速度快 | ✅ 优先使用 |
| `.bin` (pytorch) | 旧格式，功能相同 | 可用 |
| `.gguf` | llama.cpp格式，支持量化 | 用于Ollama/llama.cpp |
| `flax_model*` | JAX框架 | ❌ 一般不需要 |
| `tf_model*` | TensorFlow | ❌ 一般不需要 |
| `*.msgpack` | Flax格式 | ❌ 一般不需要 |
