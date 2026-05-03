# Test image uses the same distro as the VM (check $ lsb_release -a)
FROM ubuntu:22.04

# The following packages will be present in the test image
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

# Commands will be executed as a non-privileged user
# RUN mkdir /project \
#     && useradd -M testman && chown -R testman:testman /project
# USER testman

# The test image will also contain test cases, test scripts, and tools
# Not included here

WORKDIR /project
