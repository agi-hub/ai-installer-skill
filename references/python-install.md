# 升级或安装指定版本的 Python

## 判断是否需要升级

```bash
python3 --version   # 查看当前版本
# 大多数现代AI项目要求 Python ≥ 3.10
# 建议安装 Python 3.11（截至2024年兼容性最好）
```

---

## 方法1：使用 deadsnakes PPA（Ubuntu，最简单）

```bash
sudo apt-get install -y software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt-get update
sudo apt-get install -y python3.11 python3.11-venv python3.11-dev

# 验证
python3.11 --version

# 用新版本创建虚拟环境
python3.11 -m venv ~/myenv-311
```

---

## 方法2：使用 pyenv（管理多个版本，推荐）

```bash
# 安装依赖
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev \
    libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
    libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
    libffi-dev liblzma-dev

# 安装pyenv（使用国内镜像）
curl -fsSL https://pyenv.run | bash
# 或使用镜像
git clone https://gitee.com/mirrors/pyenv.git ~/.pyenv

# 写入配置
cat >> ~/.bashrc << 'EOF'
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
EOF
source ~/.bashrc

# 安装Python（设置下载镜像）
v=3.11.9
wget "https://npm.taobao.org/mirrors/python/$v/Python-$v.tar.xz" \
    -P ~/.pyenv/cache/
pyenv install $v

# 设置全局或局部默认版本
pyenv global 3.11.9    # 全局默认
pyenv local 3.11.9     # 仅当前目录
python --version
```

---

## 方法3：使用 conda 安装指定版本（最方便）

```bash
# 如果已有conda，直接创建指定版本的环境
conda create -n myproject python=3.11 -y
conda activate myproject
python --version  # 3.11.x
```

---

## 方法4：使用 uv 安装（自动下载管理Python）

```bash
# uv 可以自动下载和管理Python版本
pip install uv -i https://pypi.tuna.tsinghua.edu.cn/simple/

# 创建使用指定Python版本的虚拟环境（自动下载）
uv venv --python 3.11 .venv

# 验证
.venv/bin/python --version
```

---

## 注意事项

- **不要删除系统自带的 python3**，很多系统工具依赖它
- 新安装的Python与系统Python共存，互不影响
- 优先使用虚拟环境，不要修改系统级Python
- Ubuntu 20.04 默认Python 3.8，升级后项目依然在3.8，需在新环境中重新安装依赖
