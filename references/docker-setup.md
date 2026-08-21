# Docker 安装与 GPU 支持配置

## 判断是否推荐 Docker 安装

推荐使用Docker的情况：
- 项目提供了官方 `docker-compose.yml` 或 Dockerfile
- 项目依赖复杂，原生安装文档较长
- 用户明确表示想用Docker
- 需要Web服务（稳定运行，随系统启动）

不推荐Docker的情况：
- 用户需要经常修改代码
- 系统内存/磁盘较紧张（Docker镜像额外占空间）
- 需要频繁调试

---

## 安装 Docker

```bash
# Ubuntu 22.04 快速安装
curl -fsSL https://get.docker.com | sudo sh

# 将当前用户加入docker组（避免每次sudo）
sudo usermod -aG docker $USER
newgrp docker  # 当前session立即生效，或重新登录

# 验证
docker run hello-world
```

### 使用国内镜像加速Docker安装
```bash
# 如果 get.docker.com 访问慢，使用阿里云镜像
curl -fsSL https://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://mirrors.aliyun.com/docker-ce/linux/ubuntu \
   $(lsb_release -cs) stable"
sudo apt-get update && sudo apt-get install -y docker-ce docker-ce-cli containerd.io
```

---

## 安装 NVIDIA Container Toolkit（GPU支持）

```bash
# 前提：已安装NVIDIA驱动
nvidia-smi  # 确认驱动正常

# 安装 nvidia-container-toolkit
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list \
    | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit

# 重启Docker
sudo systemctl restart docker

# 验证GPU可用
docker run --rm --gpus all nvidia/cuda:12.1.0-base-ubuntu22.04 nvidia-smi
```

---

## 配置 Docker 镜像源

```bash
sudo tee /etc/docker/daemon.json << 'EOF'
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://dockerproxy.com",
    "https://mirror.baidubce.com",
    "https://hub-mirror.c.163.com"
  ],
  "runtimes": {
    "nvidia": {
      "args": [],
      "path": "nvidia-container-runtime"
    }
  }
}
EOF
sudo systemctl restart docker
```

---

## 常用 Docker 操作

```bash
# 拉取镜像
docker pull pytorch/pytorch:2.1.0-cuda12.1-cudnn8-runtime

# 运行（GPU版）
docker run --gpus all -it \
    -v ~/my-project:/workspace \
    -p 8188:8188 \
    pytorch/pytorch:2.1.0-cuda12.1-cudnn8-runtime \
    bash

# 后台运行（服务模式）
docker run -d --gpus all \
    --name my-service \
    --restart unless-stopped \
    -v ~/my-project:/workspace \
    -p 8188:8188 \
    my-image:latest \
    python main.py

# 常用管理命令
docker ps              # 查看运行中的容器
docker logs my-service # 查看日志
docker stop my-service # 停止
docker start my-service# 启动
docker exec -it my-service bash  # 进入运行中的容器

# Docker Compose
docker compose up -d       # 后台启动
docker compose logs -f     # 实时查看日志
docker compose down        # 停止并删除容器
docker compose pull        # 更新镜像
```

---

## 模板：典型的 docker-compose.yml（带GPU）

```yaml
version: '3.8'

services:
  my-app:
    image: my-image:latest
    # 或者 build: .  （从Dockerfile构建）
    container_name: my-app
    restart: unless-stopped
    
    # GPU支持
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    
    # 端口映射
    ports:
      - "8188:8188"
    
    # 挂载目录（模型、输出文件等）
    volumes:
      - ~/models:/app/models
      - ~/outputs:/app/outputs
      - ./.env:/app/.env  # API Keys
    
    # 环境变量
    environment:
      - CUDA_VISIBLE_DEVICES=0
    
    env_file:
      - .env  # 从文件读取敏感配置
```
