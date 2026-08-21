# Python 环境创建与管理

## 选择建议

| 场景 | 推荐方案 | 原因 |
|------|---------|------|
| 已安装conda | conda虚拟环境 | 管理统一，支持非Python依赖（如CUDA） |
| 未安装conda，系统Python满足要求 | venv | 轻量，无需额外安装 |
| 需要快速安装大量包 | uv + venv | 速度极快（比pip快10-100倍） |
| 项目有docker-compose.yml | Docker | 最隔离，适合服务化部署 |
| 系统Python版本不满足要求 | 先看python-install.md | |

---

## Conda 虚拟环境

### 安装Miniconda（如未安装）
```bash
# 下载（使用清华镜像）
wget https://mirrors.tuna.tsinghua.edu.cn/anaconda/miniconda/Miniconda3-latest-Linux-x86_64.sh -O miniconda.sh
bash miniconda.sh -b -p $HOME/miniconda3
$HOME/miniconda3/bin/conda init bash  # 或 zsh/fish
source ~/.bashrc
```

### 创建环境
```bash
# 指定Python版本创建
conda create -n ENV_NAME python=3.11 -y

# 创建后激活
conda activate ENV_NAME

# 验证
which python && python --version
```

### 常用命令
```bash
conda env list          # 列出所有环境
conda activate xxx      # 激活
conda deactivate        # 退出
conda env remove -n xxx # 删除环境（需退出后执行）
conda info              # 当前环境信息
```

---

## Python venv 虚拟环境

### 创建与激活
```bash
# 使用系统默认python3
python3 -m venv ~/my-project-env

# 或指定python版本（如系统有多个版本）
python3.11 -m venv ~/my-project-env

# 激活
source ~/my-project-env/bin/activate

# 验证（应显示虚拟环境路径）
which python && python --version

# 退出
deactivate
```

### 写入启动脚本（方便每次使用）
```bash
cat > ~/my-project-env/activate.sh << 'EOF'
#!/bin/bash
source ~/my-project-env/bin/activate
cd ~/my-project
echo "✅ 环境已激活，当前路径: $(pwd)"
EOF
chmod +x ~/my-project-env/activate.sh
```

---

## uv（推荐用于快速安装）

### 安装uv
```bash
pip install uv -i https://pypi.tuna.tsinghua.edu.cn/simple/
# 或官方脚本（需要网络）
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 使用uv创建和管理环境
```bash
# 在项目目录下创建虚拟环境
cd ~/my-project
uv venv --python 3.11  # 会自动下载指定版本的Python

# 激活（同venv）
source .venv/bin/activate

# 用uv安装依赖（比pip快得多）
uv pip install -r requirements.txt \
    --index-url https://pypi.tuna.tsinghua.edu.cn/simple/

# 直接在不激活的情况下运行
uv run python main.py
```

---

## 识别当前用户在哪个环境

```bash
# 查看当前Python完整路径
which python && python --version

# 是否在虚拟环境中
python -c "import sys; print('虚拟环境:', sys.prefix != sys.base_prefix, sys.prefix)"

# 查看已安装的主要包
pip list | grep -E "torch|transformers|diffusers|numpy|cuda"
```

---

## 常见问题

### 问题：`conda activate` 说 "CommandNotFoundError"
```bash
# 解决：重新初始化
~/miniconda3/bin/conda init bash
source ~/.bashrc
```

### 问题：虚拟环境内pip安装到了全局
```bash
# 检查pip指向哪里
which pip  # 应该显示虚拟环境路径
# 如果不对，用明确路径
~/my-env/bin/pip install xxx
```

### 问题：退出终端后环境消失
```bash
# 每次需要重新激活，可加到 ~/.bashrc 自动激活（谨慎使用）
echo "conda activate myenv" >> ~/.bashrc
```
