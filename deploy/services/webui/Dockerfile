# my-neuro WebUI 控制面板
# Flask-based web control panel for managing all services
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && rm -rf /var/lib/apt/lists/*

# Install Python packages
RUN pip install --no-cache-dir flask waitress pydantic

# Copy WebUI code
COPY live-2d/webui /app/webui
COPY live-2d/package.json /app/package.json
COPY live-2d/main.js /app/main.js
COPY live-2d/app.js /app/app.js
COPY live-2d/config.json /app/config.json

# Live2D static assets
COPY live-2d/2D /app/2D
COPY live-2d/3D /app/3D
COPY live-2d/css /app/css
COPY live-2d/js /app/js
COPY live-2d/libs /app/libs
COPY live-2d/index.html /app/
COPY live-2d/AI记录室 /app/AI记录室

EXPOSE 8090

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8090/')" || exit 1

# Run with waitress for production
CMD ["python", "-c", "from webui.main_app import create_app; from waitress import serve; serve(create_app(), host='0.0.0.0', port=8090)"]
