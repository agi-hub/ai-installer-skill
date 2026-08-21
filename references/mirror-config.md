# 国内镜像源配置大全

## pip 镜像源

### 临时使用（单次命令）
```bash
pip install xxx -i https://pypi.tuna.tsinghua.edu.cn/simple/ --trusted-host pypi.tuna.tsinghua.edu.cn
```

### 永久配置（推荐：清华源）
```bash
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple/
pip config set global.trusted-host pypi.tuna.tsinghua.edu.cn
```

### 备用源（清华不稳定时）
```bash
# 阿里云
pip config set global.index-url https://mirrors.aliyun.com/pypi/simple/
# 腾讯云
pip config set global.index-url https://mirrors.cloud.tencent.com/pypi/simple/
# 华为云
pip config set global.index-url https://repo.huaweicloud.com/repository/pypi/simple/
```

### 验证
```bash
pip config list
```

---

## conda 镜像源（清华/上海交大）

```bash
# 写入 ~/.condarc
cat > ~/.condarc << 'EOF'
channels:
  - defaults
show_channel_urls: true
default_channels:
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/r
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/msys2
custom_channels:
  conda-forge: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  pytorch: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
EOF

conda clean -i  # 清除索引缓存
```

---

## apt 镜像源（Ubuntu）

```bash
# 备份原配置
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak

# Ubuntu 22.04 (Jammy) 阿里云镜像
sudo tee /etc/apt/sources.list << 'EOF'
deb https://mirrors.aliyun.com/ubuntu/ jammy main restricted universe multiverse
deb https://mirrors.aliyun.com/ubuntu/ jammy-security main restricted universe multiverse
deb https://mirrors.aliyun.com/ubuntu/ jammy-updates main restricted universe multiverse
EOF

sudo apt-get update
```

> **注意**：根据实际系统版本调整 `jammy`，可用 `lsb_release -cs` 查询。

---

## npm 镜像源（淘宝）

```bash
# 永久配置
npm config set registry https://registry.npmmirror.com

# 或使用 nrm 工具管理源
npm install -g nrm
nrm use taobao

# 验证
npm config get registry
```

---

## HuggingFace 镜像源

### 方法1：环境变量（推荐，每次临时生效）
```bash
export HF_ENDPOINT="https://hf-mirror.com"
# 写入 ~/.bashrc 永久生效
echo 'export HF_ENDPOINT="https://hf-mirror.com"' >> ~/.bashrc
```

### 方法2：使用 huggingface-cli 下载
```bash
pip install huggingface_hub -i https://pypi.tuna.tsinghua.edu.cn/simple/

# 下载整个模型仓库
HF_ENDPOINT=https://hf-mirror.com huggingface-cli download \
    Qwen/Qwen2.5-7B-Instruct \
    --local-dir ./models/Qwen2.5-7B-Instruct \
    --resume-download

# 只下载特定文件
HF_ENDPOINT=https://hf-mirror.com huggingface-cli download \
    Qwen/Qwen2.5-7B-Instruct \
    --include "*.safetensors" "*.json" "*.txt" \
    --local-dir ./models/Qwen2.5-7B-Instruct
```

### 方法3：Python代码中使用
```python
from huggingface_hub import snapshot_download

snapshot_download(
    repo_id="Qwen/Qwen2.5-7B-Instruct",
    local_dir="./models",
    endpoint="https://hf-mirror.com",
    resume_download=True,
    ignore_patterns=["*.msgpack", "flax_model*", "tf_model*", "*.ot"]
)
```

---

## Git 镜像（克隆GitHub仓库）

### 配置全局代理（需要有代理服务器）
```bash
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

# 取消代理
git config --global --unset http.proxy
git config --global --unset https.proxy
```

### 使用 GitHub 代理镜像（无代理时）
```bash
# 将 github.com 替换为以下镜像（速度因时而异）
git clone https://ghfast.top/https://github.com/xxx/yyy
git clone https://gh-proxy.com/https://github.com/xxx/yyy
```

### Git LFS 也走镜像
```bash
# 配置 LFS 存储端点
git config --global lfs.url "https://hf-mirror.com"
```

---

## Docker 镜像源（拉取Docker镜像）

```bash
# 创建或修改 /etc/docker/daemon.json
sudo tee /etc/docker/daemon.json << 'EOF'
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://dockerproxy.com",
    "https://mirror.baidubce.com"
  ]
}
EOF

sudo systemctl restart docker
docker info | grep -A 5 "Registry Mirrors"
```

---

## uv 镜像源（新一代Python包管理器）

```bash
# 安装uv
curl -LsSf https://astral.sh/uv/install.sh | sh
# 或
pip install uv -i https://pypi.tuna.tsinghua.edu.cn/simple/

# 配置镜像
export UV_INDEX_URL="https://pypi.tuna.tsinghua.edu.cn/simple/"
# 写入永久配置
echo 'export UV_INDEX_URL="https://pypi.tuna.tsinghua.edu.cn/simple/"' >> ~/.bashrc
```

---

## PyTorch 官方镜像（GPU版本）

```bash
# CUDA 12.1
pip install torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/cu121

# CUDA 11.8
pip install torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/cu118

# CPU only
pip install torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/cpu

# 验证GPU
python -c "import torch; print(torch.cuda.is_available(), torch.version.cuda)"
```

> ⚠️ PyTorch官方源在国内速度较慢。如果配置了代理，优先走代理下载PyTorch；
> 如无代理，可以先尝试，速度不满意时用浏览器下载whl文件再安装。
