# my-neuro BERT 情绪分类服务
FROM python:3.11-slim

WORKDIR /app

COPY ./deploy/requirements-base.txt /tmp/requirements.txt

RUN pip install --no-cache-dir \
    torch --index-url https://download.pytorch.org/whl/cu124 \
    && pip install --no-cache-dir \
        fastapi uvicorn python-multipart \
        transformers sentencepiece pydantic

RUN mkdir -p /app/bert-hub /app/logs

EXPOSE 6007

HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:6007/docs')" || exit 1

CMD ["python", "omni_bert_api.py"]
