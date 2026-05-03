# Use base image
FROM gcc:bookworm

# Install required packages
RUN DEBIAN_FRONTEND=noninteractive apt-get update \
    && apt-get install -y --no-install-recommends man iproute2 net-tools iputils-ping whois traceroute nmap curl telnet \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /workspace
