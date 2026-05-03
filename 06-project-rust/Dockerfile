# 测试镜像将使用与 VM 相同的发行版（检查 $ lsb_release -a）
FROM ubuntu:22.04

# 以下软件包将出现在测试镜像中
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -yy --no-install-recommends \
        ca-certificates gcc clang make git tree bc valgrind ripgrep net-tools curl \
    && curl -O https://static.rust-lang.org/dist/rust-1.86.0-x86_64-unknown-linux-gnu.tar.gz \
    && tar xf rust-1.86.0-x86_64-unknown-linux-gnu.tar.gz \
    && rm rust-1.86.0-x86_64-unknown-linux-gnu.tar.gz \
    && cd rust-1.86.0-x86_64-unknown-linux-gnu \
    && ./install.sh --without=rust-docs,rls-preview,rustfmt-preview,clippy-preview,rust-analysis-x86_64-unknown-linux-gnu,rust-docs-json-preview,rust-demangler-preview,rust-analyzer-preview,llvm-tools-preview,cargo,llvm-bitcode-linker-preview \
    && cd .. && rm -r rust-1.86.0-x86_64-unknown-linux-gnu \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# 命令将以非特权用户身份执行
# RUN mkdir /project \
#     && useradd -M testman && chown -R testman:testman /project
# USER testman

# 测试镜像还将包含测试用例、测试脚本和工具
# 此处未包含

WORKDIR /project
