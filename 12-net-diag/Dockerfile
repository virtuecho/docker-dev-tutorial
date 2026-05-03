# 使用基础镜像
FROM gcc:bookworm

# 安装所需软件包
RUN DEBIAN_FRONTEND=noninteractive apt-get update \
    && apt-get install -y --no-install-recommends man iproute2 net-tools iputils-ping whois traceroute nmap curl telnet \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# 设置工作目录
WORKDIR /workspace
