# my-neuro RAG / BGE Embedding 服务
FROM python:3.11-slim

WORKDIR /app

COPY ./deploy/requirements-base.txt /tmp/requirements.txt

RUN pip install --no-cache-dir \
        fastapi uvicorn python-multipart \
        sentence-transformers scikit-learn watchdog pydantic

RUN mkdir -p /app/AI记录室 /app/logs

EXPOSE 8002

HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8002/health')" || exit 1

CMD ["python", "run_rag.py"]
