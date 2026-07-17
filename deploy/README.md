# my-neuro 服务端容器化部署

将 my-neuro 的 AI 后端服务（ASR/BERT/RAG/TTS/Memos/WebUI）部署到 GPU 服务器。

## 系统要求

- Linux / WSL2 / macOS
- Podman >= 4.0 或 Docker >= 24.0
- NVIDIA GPU + CUDA >= 12.0 （可选，CPU 模式也支持）
- NVIDIA Container Toolkit（GPU 模式需要）

## 服务列表

| 服务 | 端口 | 技术栈 | GPU |
|------|------|--------|-----|
| ASR 语音识别 | 1000 | FunASR Paraformer | ✅ |
| BERT 情绪分类 | 6007 | Transformers | ✅ |
| RAG 向量检索 | 8002 | Sentence-BGE | ✅ |
| TTS 语音合成 | 5000 | GPT-SoVITS | ✅ |
| MemOS 记忆系统 | 8003 | Qdrant + NetworkX | ✅ |
| WebUI 控制面板 | 8090 | Flask | ❌ |

## 前置准备

### 1. 模型文件

确保以下目录已有模型文件：

```
./full-hub/bert-hub/         # BERT 模型（必选）
./full-hub/rag-hub/          # BGE Embedding 模型（必选）
./model/asr/                 # FunASR 模型（ASR）
./model/torch_hub/           # VAD 模型（ASR）
./tts-studio/tts-model/      # GPT-SoVITS 模型（TTS）
```

### 2. NVIDIA GPU 支持

```bash
# 安装 NVIDIA Container Toolkit
# https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html

# Docker
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# Podman
sudo nvidia-ctk runtime configure --runtime=podman
sudo systemctl restart podman
```

### 3. CPU 模式（无 GPU）

编辑 `docker-compose.yaml`，移除所有 `deploy.resources` 部分，
或者在 `.env` 中设置 `USE_GPU=false`。

## 部署

```bash
# 克隆仓库
git clone <your-fork> && cd my-neuro

# 准备配置
cp deploy/.env.example deploy/.env

# 方式一：Podman
podman compose -f deploy/docker-compose.yaml up -d

# 方式二：Docker
docker compose -f deploy/docker-compose.yaml up -d

# 查看状态
podman compose -f deploy/docker-compose.yaml ps

# 查看日志
podman compose -f deploy/docker-compose.yaml logs -f

# 仅启动单个服务（调试用）
podman compose -f deploy/docker-compose.yaml up bert -d
```

## 验证

```bash
# 检查服务健康状态
curl http://localhost:6007/docs          # BERT
curl http://localhost:8002/health         # RAG
curl http://localhost:1000/vad/status     # ASR
curl http://localhost:8003/health         # MemOS
curl http://localhost:8090/               # WebUI
```

## 客户端配置

桌面端 `live-2d/config.json` 中的服务地址改为远程服务器 IP：

```json
{
  "tts": { "url": "http://<server-ip>:5000" },
  "asr": {
    "asr_url": "http://<server-ip>:1000/v1/upload_audio",
    "vad_url": "ws://<server-ip>:1000/v1/ws/vad"
  },
  "bert": { "url": "http://<server-ip>:6007/classify" },
  "rag": { "url": "http://<server-ip>:8002/ask" },
  "memos": { "api_url": "http://<server-ip>:8003" }
}
```

## 架构

```
┌─────────────────────────────────────┐
│       my-neuro Desktop App         │
│   (Electron NW.js + Live2D)        │
└────────┬──────┬──────┬─────────────┘
         │      │      │
    ┌────┘      │      └────┐
    ▼           ▼           ▼
┌─────────┐ ┌─────────┐ ┌─────────┐
│  ASR:1000│ │ TTS:5000│ │WebUI:8090│
│ FunASR  │ │GPT-SoVITS│ │ Flask   │
└─────────┘ └─────────┘ └─────────┘
┌─────────┐ ┌─────────┐ ┌─────────┐
│BERT:6007│ │RAG:8002 │ │Memos:8003│
│Transform│ │ BGE Emb │ │ Memory  │
└─────────┘ └─────────┘ └─────────┘
```

## 常见问题

### Q: Podman WSL Windows 上 GPU 如何配置？

1. 确认 WSL2 支持 GPU：`wsl nvidia-smi`
2. 进入 Podman 机器：`podman machine ssh`
3. 安装 nvidia-container-toolkit：

```bash
sudo dnf install -y nvidia-container-toolkit
sudo systemctl restart podman
```

### Q: 如何更新服务？

```bash
podman compose -f deploy/docker-compose.yaml pull
podman compose -f deploy/docker-compose.yaml up -d
```

### Q: 如何停止所有服务？

```bash
podman compose -f deploy/docker-compose.yaml down
```
