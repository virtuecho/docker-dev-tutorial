FROM debian:bookworm
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -yy --no-install-recommends git procps \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
