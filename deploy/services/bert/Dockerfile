# my-neuro BERT 情绪分类服务
# Model: BERT (emotion classification for Vision / Core Memory)
FROM python:3.11-slim

WORKDIR /app

# Install system deps
RUN apt-get update && apt-get install -y \
    git \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements and install Python packages
COPY ./deploy/requirements-base.txt /tmp/requirements.txt
RUN pip install --no-cache-dir \
    torch --index-url https://download.pytorch.org/whl/cu124 \
    && pip install --no-cache-dir \
        fastapi uvicorn python-multipart \
        transformers \
        pydantic

# Copy application code
COPY full-hub/omni_bert_api.py /app/
COPY full-hub/bert-hub /app/bert-hub

# Ensure logs directory exists
RUN mkdir -p /app/logs

EXPOSE 6007

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:6007/docs')" || exit 1

CMD ["python", "omni_bert_api.py"]
