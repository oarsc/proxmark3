FROM debian:trixie-slim

ENV LANG=C.UTF-8 \
    DEBIAN_FRONTEND=noninteractive \
    HOME=/home/pm3

# ARM toolchain + client deps; libbluetooth-dev enables bt:/ble:.
RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates \
        git \
        build-essential \
        pkg-config \
        libreadline-dev \
        libbz2-dev \
        liblz4-dev \
        zlib1g-dev \
        libssl-dev \
        gcc-arm-none-eabi \
        libnewlib-dev \
        libbluetooth-dev \
    && rm -rf /var/lib/apt/lists/*

# Optional: --build-arg EXTRA_PACKAGES="qt6-base-dev libpython3-dev"
ARG EXTRA_PACKAGES=""
RUN if [ -n "$EXTRA_PACKAGES" ]; then \
        apt-get update && \
        apt-get install -y --no-install-recommends $EXTRA_PACKAGES && \
        rm -rf /var/lib/apt/lists/*; \
    fi

# User matching the host UID/GID so files in the repo are owned by the user.
ARG UID=1000
ARG GID=1000
RUN groupadd -g "$GID" pm3 2>/dev/null || true \
    && useradd -m -u "$UID" -g "$GID" -s /bin/bash pm3 \
    && mkdir -p /workspace \
    && chown "$UID:$GID" /workspace

USER pm3
WORKDIR /workspace
CMD ["/bin/bash"]
