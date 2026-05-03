# Test image uses the same distro as the VM (check $ lsb_release -a)
FROM ubuntu:22.04

# The following packages will be present in the test image
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -yy --no-install-recommends \
        ca-certificates gcc clang make git tree bc valgrind ripgrep \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Commands will be executed as a non-privileged user
# RUN mkdir /project \
#     && useradd -M testman && chown -R testman:testman /project
# USER testman

# The test image will also contain test cases, test scripts, and tools
# Not included here

WORKDIR /project
