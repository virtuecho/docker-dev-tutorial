# 测试镜像将使用与 VM 相同的发行版（检查 $ lsb_release -a）
FROM ubuntu:22.04

# 以下软件包将出现在测试镜像中
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -yy --no-install-recommends \
        ca-certificates gcc clang make git tree bc valgrind ripgrep \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# 命令将以非特权用户身份执行
# RUN mkdir /project \
#     && useradd -M testman && chown -R testman:testman /project
# USER testman

# 测试镜像还将包含测试用例、测试脚本和工具
# 此处未包含

WORKDIR /project
