# my-neuro ASR 语音识别服务
# FunASR-based speech recognition with VAD + hotword support
FROM python:3.11-slim

WORKDIR /app

# Install system deps (libsndfile for soundfile, ffmpeg for audio)
RUN apt-get update && apt-get install -y \
    git \
    ffmpeg \
    libsndfile1 \
    && rm -rf /var/lib/apt/lists/*

# Install CUDA torch first, then FunASR and other deps
RUN pip install --no-cache-dir \
    torch torchaudio --index-url https://download.pytorch.org/whl/cu124 \
    && pip install --no-cache-dir \
        funasr>=0.9.6 \
        fastapi uvicorn python-multipart \
        modelscope \
        websockets \
        soundfile \
        numpy \
        pydantic

# Copy application code
COPY full-hub/asr_api.py /app/
COPY full-hub/hotwords.txt /app/hotwords.txt

# Model directories (will be mounted from host)
RUN mkdir -p /app/model/asr /app/model/torch_hub /app/logs

EXPOSE 1000

HEALTHCHECK --interval=30s --timeout=10s --start-period=180s --retries=5 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:1000/vad/status')" || exit 1

CMD ["python", "asr_api.py"]
