FROM python:3.12-slim-bookworm

ARG BUILD_VERSION=0.2.8
ARG BUILD_ARCH=unknown
LABEL \
  org.opencontainers.image.source="https://github.com/Sovrrin/pocket-tts-green-plus" \
  io.hass.name="Pocket TTS Green Plus" \
  io.hass.description="Local Pocket TTS with voice tools, dashboard and optional HTTP API" \
  io.hass.version="${BUILD_VERSION}" \
  io.hass.type="app" \
  io.hass.arch="${BUILD_ARCH}"

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    DATA_DIR=/data \
    PYTHONPATH=/app

RUN apt-get update && apt-get install -y --no-install-recommends ffmpeg ca-certificates libgomp1 xz-utils \
    && rm -rf /var/lib/apt/lists/*

# CPU-only PyTorch wheels for both supported Linux architectures.
RUN python -m pip install --no-cache-dir \
      --index-url https://download.pytorch.org/whl/cpu \
      "torch==2.10.0"

# Keep every directly managed runtime dependency explicit. Pocket TTS itself
# permits newer versions; this add-on deliberately pins its tested target set.
RUN python -m pip install --no-cache-dir \
      "pocket-tts==4.0.1" \
      "wyoming==1.12.0" \
      "safetensors==0.8.0" \
      "numpy==2.5.3" \
      "fastapi==0.128.2" \
      "uvicorn==0.48.0" \
      "python-multipart==0.0.29" \
      "psutil==7.2.2"

RUN python -m pip check

# The release archive is the single source for app runtime code. Supervisor-
# facing metadata and docs are also checked in beside this Dockerfile.
COPY pocket-tts-green-plus-0.2.8.tar.xz /tmp/pocket-tts-green-plus-0.2.8.tar.xz
RUN mkdir -p /tmp/pocket-tts-source /app/pocket_tts_green \
    && tar -xJf /tmp/pocket-tts-green-plus-0.2.8.tar.xz -C /tmp/pocket-tts-source ./pocket_tts_green \
    && cp -a /tmp/pocket-tts-source/pocket_tts_green/. /app/pocket_tts_green/ \
    && chmod 755 /app/pocket_tts_green/run.sh \
    && mkdir -p /data \
    && rm -rf /tmp/pocket-tts-source /tmp/pocket-tts-green-plus-0.2.8.tar.xz

WORKDIR /app
EXPOSE 10223/tcp 8099/tcp 8098/tcp
ENTRYPOINT ["/app/pocket_tts_green/run.sh"]
