FROM debian:unstable-slim@sha256:bfa72ea23abe7a4b3cff4b8bd23e73eada99b22113b39d39b3b10f68620eccb5
ARG SECURITY_UPDATE_DATE=2026-12-17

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
