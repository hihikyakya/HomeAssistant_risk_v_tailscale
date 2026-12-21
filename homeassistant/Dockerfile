
FROM debian:testing-slim

ENV DEBIAN_FRONTEND=noninteractive \
    UV_LINK_MODE=copy \
    UV_CACHE_DIR=/tmp/uv-cache \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    tzdata \
    git \
    build-essential \
    pkg-config \
    cmake \
    autoconf \
    automake \
    rustc \
    cargo \
    gfortran \
    python3.14 \
    python3.14-dev \
    python3.14-venv \
    libffi-dev \
    libssl-dev \
    libxml2-dev \
    libxslt1-dev \
    libjpeg-dev \
    zlib1g-dev \
    libopenjp2-7-dev \
    libtiff-dev \
    libopenblas-dev \
    liblapack-dev \
    libpcap-dev \
    libdbus-1-dev \
    libbluetooth-dev \
    libavformat-dev \
    libavcodec-dev \
    libavdevice-dev \
    libavutil-dev \
    libavfilter-dev \
    libswscale-dev \
    libswresample-dev \
    libturbojpeg0 \
    libturbojpeg0-dev \
    bluez \
    ffmpeg \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN python3.14 -m venv /opt/homeassistant

RUN curl -LsSf https://astral.sh/uv/install.sh \
    | env UV_INSTALL_DIR=/usr/local/bin sh

# 1. 기존에 성공했던 Home Assistant 설치
RUN uv pip install \
    --python /opt/homeassistant/bin/python \
    --index-strategy unsafe-best-match \
    --extra-index-url https://pypi.riseproject.dev/simple/ \
    homeassistant==2026.10.2

# 2. 누락된 모듈과 추가 패키지 설치 (heavy)
RUN uv pip install \
    --python /opt/homeassistant/bin/python \
    --index-strategy unsafe-best-match \
    --extra-index-url https://pypi.riseproject.dev/simple/ \
    numpy \
    && rm -rf /tmp/uv-cache

# 3. 추가 패키지 설치 (light)
RUN uv pip install \
    --python /opt/homeassistant/bin/python \
    --index-strategy unsafe-best-match \
    --extra-index-url https://pypi.riseproject.dev/simple/ \
    hassil gazetteer-matcher \
    PyTurboJPEG \
    mutagen \
    pymicro-vad \
    pyspeex-noise \
    && rm -rf /tmp/uv-cache


# 4. 추가 패키지 설치2 (light2)
RUN uv pip install \
    --python /opt/homeassistant/bin/python \
    --index-strategy unsafe-best-match \
    --extra-index-url https://pypi.riseproject.dev/simple/ \
    ha-ffmpeg \
    && rm -rf /tmp/uv-cache

ENV PATH="/opt/homeassistant/bin:${PATH}"

WORKDIR /config

EXPOSE 8123

CMD ["python", "-m", "homeassistant", "--config", "/config"]
