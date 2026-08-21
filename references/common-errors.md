# 常见报错与解决方案

## pip / 包安装错误

### ERROR: Could not find a version that satisfies the requirement xxx
**原因**：包名拼错、Python版本不兼容、包已改名、需要GPU才能装的包在CPU环境装不上。

```bash
# 1. 确认包名是否正确
pip search xxx  # 或到 pypi.org 查找

# 2. 检查Python版本要求
pip index versions xxx  # 查看所有可用版本

# 3. 指定旧版本尝试
pip install "xxx==1.2.3"

# 4. 对于需要CUDA的包（如bitsandbytes）
# 在CPU系统上改用 CPU 版本
pip install bitsandbytes-cpu
```

---

### ERROR: pip's dependency resolver does not currently take into account all the packages...
**原因**：依赖冲突。通常不影响使用，可忽略。但如果安装失败：

```bash
# 方法1：强制安装（可能破坏其他包）
pip install xxx --force-reinstall

# 方法2：用新虚拟环境重新开始（最干净）
python3 -m venv fresh-env && source fresh-env/bin/activate
pip install -r requirements.txt
```

---

### ERROR: METADATA-GENERATION-FAILED / Building wheel failed
**原因**：需要编译C/C++代码，缺少编译工具。

```bash
sudo apt-get install -y build-essential python3-dev
# 重试安装
```

---

### HTTPSConnectionPool Read timed out / Connection Error
**原因**：网络超时（常见于下载大文件）。

```bash
# 增加超时时间
pip install xxx --timeout 300

# 换镜像源
pip install xxx -i https://mirrors.aliyun.com/pypi/simple/

# 如果有代理，确保代理配置正确
echo $https_proxy
```

---

## CUDA / GPU 相关错误

### RuntimeError: CUDA error: no kernel image is available for execution on the device
**原因**：PyTorch的CUDA版本与系统CUDA版本不匹配。

```bash
# 检查系统CUDA版本
nvidia-smi  # 右上角显示支持的最高CUDA版本

# 重新安装匹配版本的PyTorch
# 例如系统支持CUDA 12.x
pip uninstall torch torchvision torchaudio -y
pip install torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/cu121
```

---

### torch.cuda.is_available() 返回 False（但有GPU）
```bash
# 检查驱动
nvidia-smi

# 检查CUDA环境变量
echo $CUDA_HOME
ls /usr/local/cuda

# 可能需要设置
export CUDA_HOME=/usr/local/cuda
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
```

---

### CUDA out of memory
**原因**：显存不足。

```python
# 减小 batch size 或开启量化
# 对于推理，使用量化模型（Q4/Q8）
# 使用 load_in_4bit 或 load_in_8bit
model = AutoModelForCausalLM.from_pretrained(
    "model_name",
    load_in_4bit=True,
    device_map="auto"
)
```

---

## Git / 下载相关错误

### git clone: SSL certificate problem
```bash
# 临时绕过（不推荐长期使用）
GIT_SSL_NO_VERIFY=true git clone https://...

# 或更新证书
sudo apt-get install -y ca-certificates
sudo update-ca-certificates
```

---

### git clone: RPC failed; curl 56 / 错误28
**原因**：网络超时，文件太大。

```bash
# 增大缓冲区
git config --global http.postBuffer 524288000

# 浅克隆（只下载最新版本，不含历史记录）
git clone --depth=1 https://github.com/xxx/yyy

# 分段下载
git clone --filter=blob:none https://github.com/xxx/yyy
```

---

### Git LFS 文件只有指针文件（几百字节）
**原因**：未安装或未初始化Git LFS。

```bash
sudo apt-get install -y git-lfs
git lfs install
# 在已克隆的仓库中补下载LFS文件
git lfs pull
```

---

## HuggingFace 下载错误

### requests.exceptions.ConnectionError: hf-mirror.com
```bash
# 测试连通性
curl -v https://hf-mirror.com

# 尝试其他镜像
export HF_ENDPOINT="https://huggingface.co"  # 需要代理
```

---

### OSError: We couldn't connect to 'https://huggingface.co'
```bash
# 设置镜像
export HF_ENDPOINT="https://hf-mirror.com"
# 或在Python中
import os
os.environ["HF_ENDPOINT"] = "https://hf-mirror.com"
```

---

### 下载中途断开，重新下载
```bash
# snapshot_download 支持断点续传，重新运行同样的命令即可
# 确保 resume_download=True（默认就是True）
huggingface-cli download Qwen/Qwen2.5-7B-Instruct \
    --local-dir ./models \
    --resume-download
```

---

## 磁盘 / 权限错误

### No space left on device
```bash
# 清理pip缓存（通常几GB）
pip cache purge
du -sh $(pip cache dir)

# 清理conda缓存
conda clean -a

# 清理apt缓存
sudo apt-get clean

# 清理HuggingFace缓存
du -sh ~/.cache/huggingface
rm -rf ~/.cache/huggingface/hub/*  # 谨慎：会删除所有已下载模型缓存
```

---

### PermissionError: [Errno 13] Permission denied
```bash
# 不要用sudo pip install！应该在虚拟环境中安装
# 如果pip提示需要sudo，说明没有激活虚拟环境
source ~/myenv/bin/activate  # 先激活

# 修复目录权限
sudo chown -R $USER:$USER ~/myenv
```

---

## Node.js / npm 错误

### /lib/x86_64-linux-gnu/libc.so.6: version GLIBC_2.28 not found
**原因**：系统glibc版本过低（老Ubuntu/CentOS），无法运行新版Node.js预编译包。

```bash
# 检查glibc版本
ldd --version

# 解决方案1：用nvm安装较旧的Node.js版本
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 16  # Node.js 16 需要glibc 2.17

# 解决方案2：从源码编译（耗时较长）
# 解决方案3：升级操作系统（根本解决）
```

---

## Docker 相关错误

### Permission denied while trying to connect to the Docker daemon
```bash
# 将当前用户加入docker组（需要重新登录生效）
sudo usermod -aG docker $USER
newgrp docker  # 当前session立即生效
```

### Cannot connect to the Docker daemon
```bash
sudo systemctl start docker
sudo systemctl enable docker  # 开机自启
```
