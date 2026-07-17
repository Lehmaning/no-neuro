# my-neuro MemOS 记忆系统服务
FROM python:3.11-slim

WORKDIR /app

COPY deploy/requirements-base.txt /tmp/requirements.txt

RUN pip install --no-cache-dir \
        fastapi uvicorn python-multipart \
        sentence-transformers scikit-learn \
        qdrant-client networkx rank-bm25 \
        aiohttp pypdf beautifulsoup4 pydantic numpy

RUN mkdir -p /app/memos_system/data /app/memos_system/config

EXPOSE 8003

HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8003/health')" || exit 1

WORKDIR /app/memos_system
CMD ["python", "api/memos_api_server_v2.py"]
