# my-neuro ASR 语音识别服务 (FunASR)
FROM python:3.11-slim

WORKDIR /app

# ffmpeg and libsndfile from apt
RUN apt-get update && apt-get install -y --no-install-recommends \
        ffmpeg libsndfile1 \
    && rm -rf /var/lib/apt/lists/*

# FunASR + deps
RUN pip install --no-cache-dir \
        torch torchaudio --index-url https://download.pytorch.org/whl/cu124

RUN pip install --no-cache-dir \
        funasr>=0.9.6 \
        fastapi uvicorn python-multipart \
        modelscope websockets soundfile \
        numpy pydantic

RUN mkdir -p /app/model/asr /app/model/torch_hub /app/logs

EXPOSE 1000

HEALTHCHECK --interval=30s --timeout=10s --start-period=180s --retries=5 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:1000/vad/status')" || exit 1

CMD ["python", "asr_api.py"]
