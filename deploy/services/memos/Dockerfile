# my-neuro MemOS 记忆系统服务
# Cross-session long-term memory with Qdrant + NetworkX + BM25
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y \
    git \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements and install Python packages
COPY deploy/requirements-base.txt /tmp/requirements.txt
RUN pip install --no-cache-dir \
    torch --index-url https://download.pytorch.org/whl/cu124 \
    && pip install --no-cache-dir \
        fastapi uvicorn python-multipart \
        sentence-transformers \
        scikit-learn \
        qdrant-client \
        networkx \
        rank-bm25 \
        aiohttp \
        pypdf \
        beautifulsoup4 \
        pydantic \
        numpy

# Copy memos service code
COPY plugins-dlc/memos/memos_system /app/memos_system

EXPOSE 8003

HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8003/health')" || exit 1

WORKDIR /app/memos_system
CMD ["python", "api/memos_api_server_v2.py"]
