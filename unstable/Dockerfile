FROM debian:unstable-slim@sha256:e36932e0efbd79ea60d538836e06a84a5e1d96d9b1a6d0e6d1040ea1dfa501f7
ARG SECURITY_UPDATE_DATE=2026-12-09

RUN apt-get update && apt-get upgrade -y && apt-get install -y --no-install-recommends \
    curl \
    ca-certificates \
    git \
    wget \
    vim \
    procps \
    libsqlite3-dev \
    && rm -rf /var/lib/apt/lists/*

CMD ["bash"]
