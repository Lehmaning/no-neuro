# my-neuro RAG / BGE Embedding 服务
# Retrieval-Augmented Generation with SentenceTransformer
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
        sentence-transformers \
        scikit-learn \
        watchdog \
        pydantic

# Copy application code
COPY full-hub/run_rag.py /app/
COPY full-hub/rag-hub /app/rag-hub

# Knowledge base volume will be mounted at /app/AI记录室
RUN mkdir -p /app/AI记录室 /app/logs

EXPOSE 8002

HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8002/health')" || exit 1

CMD ["python", "run_rag.py"]
