# my-neuro WebUI 控制面板
# Flask-based web control panel for managing all services
FROM python:3.11-slim

WORKDIR /app

# Install Python packages
RUN pip install --no-cache-dir flask waitress pydantic

# Source code and assets mounted via volumes
RUN mkdir -p /app/webui /app/AI记录室

EXPOSE 8090

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8090/')" || exit 1

CMD ["python", "-c", "from webui.main_app import create_app; from waitress import serve; serve(create_app(), host='0.0.0.0', port=8090)"]
