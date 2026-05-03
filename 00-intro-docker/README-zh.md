# 介绍

> [English version](README.md)

## 什么是 Docker？
Docker 是一套用于创建、运行和使用"容器"的工具，容器是一种 Linux 概念，在过去十年中得到了很大发展，用于在共享服务器上运行和部署应用程序。（关于"容器"对 Docker 的具体含义，请参见 OCI（开放容器倡议）标准的更多细节 https://opencontainers.org/release-notices/v1-0-0/）。

**容器**本质上是 Linux 系统上的一个隔离工作空间，运行在基于容器**镜像**文件的小型隔离虚拟文件系统之上。

这种隔离使得，例如容器中的进程只能看到该容器中的其他进程、文件和资源，而不能看到其他容器或宿主机系统中的相应内容（不过容器之间可以互相联网，宿主机上的文件夹也可以"挂载"到容器内部）。

一旦**镜像**构建完成并上传（推送）到容器注册表（著名的公共注册表包括 Docker Hub、ghcr.io、gitlab.com），就可以将其下载（拉取）到其他机器上，并使用 Docker 作为**容器**运行，前提是镜像构建的目标架构得到支持。

容器化应用程序通常与其所有依赖项一起打包（例如 CLI 工具、所需的系统库和运行时、Node.js 应用的 `node_modules` 等），但依赖服务（例如数据库、`redis`、可观测性工具）通常由其他独立的容器提供。

这使得应用部署可重现，并且可能实现规模化（例如使用容器运行时的 Kubernetes）。容器可以被视为"黑盒"设备，可以根据需要启动、停止和替换，而无需了解任何单个容器内部的所有繁琐细节。

如今，许多开源 Linux 发行版（例如 alpine、ubuntu、debian）、语言运行时/编译器（例如 node、ruby、gcc、rustc、pypi）、Web 应用（例如 GitLab、Canvas LMS、nginx）以及其他许多项目（你可以在 GitHub、GitLab 等上找到）都会提供预构建的 Docker 镜像。

Docker 被广泛用于 CI/CD 流水线和自动化测试中！

### Docker 是如何工作的？
Docker 使用 Linux 内核的[命名空间](https://earthly.dev/blog/namespaces-and-containers-in-depth/#different-types-of-linux-namespaces)和 cgroups（"控制组"）来实现容器的隔离。https://docs.docker.com/engine/security/

这比运行虚拟机要轻量得多，也是 Docker 相对于虚拟化（包括 Type 1 和 Type 2）的主要卖点之一。

特定系统上的所有 Docker 容器共享同一个 Linux 内核，而对于虚拟机，每个 VM 都必须拥有自己的"客户"操作系统和内核，这会消耗更多的内存和处理器时间。

你可以拥有的容器数量远多于虚拟机，并且应用程序在容器内通常也比在虚拟机中运行得更快（因为每个 VM 的客户操作系统/内核会占用更多的 CPU 时间）。

## 安装
请按照 https://docs.docker.com/get-docker/ 安装 Docker。确保满足系统要求，并且磁盘上有充足的可用空间。

如果你使用的是 Linux，我们不建议安装 Docker Desktop（GUI）。请改为按照适用于你发行版的 Docker Engine 安装说明进行操作。

不建议在 Windows 的 WSL 2 中按照 Linux 说明手动安装 Docker（因为这很可能无法正常工作）。请改为通过 Docker Desktop 安装。

---

如果你使用的是 Linux，可能需要将自己添加到 Docker 组中，以便无需 sudo 即可运行此命令。https://docs.docker.com/engine/install/linux-postinstall/

## 确认 Docker 安装
运行命令 `$ docker images`。

该命令应成功执行，并列出你系统上的镜像。（如果你刚安装 Docker，应该没有任何镜像）

## 构建 Docker 镜像
创建一个新目录，并将以下内容保存为 Dockerfile（无扩展名）。

```dockerfile
FROM debian:bookworm
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -yy --no-install-recommends git procps \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

在包含此 Dockerfile 的新目录中运行 `$ docker build . -t my-dev-env`。

这将构建一个 Docker 镜像（标记为 `my-dev-env:latest`），该镜像继承自 `debian:bookworm` 基础镜像，在基础镜像上添加了 1 个**层**，该层包含由 `RUN` 指令中执行的命令所创建、更新或删除的文件（例如，这包括由 apt 安装的软件包，如 `git`）。

以下是完整的 Dockerfile 指令集：https://docs.docker.com/engine/reference/builder/

你可能也会对检查镜像以查看其中的文件感兴趣，例如使用 [dive](https://github.com/wagoodman/dive)，或使用 `docker save` 将镜像保存到文件并解压 tar 归档。

## 运行 Docker 镜像
现在我们可以通过以下方式运行镜像：
```bash
$ docker run -it my-dev-env /bin/bash
```

这将创建一个容器（包含镜像之上的一个可写层），并让你进入其中交互式的 bash 终端会话。

你应该会看到类似以下内容：
```bash
root@<container-id>:/#
```

检查 `$ uname -a`，验证输出显示 Linux。\
检查 `$ whoami`，确定你在容器中的用户身份。\
检查 `$ ps -ef`，查看容器中当前运行的进程。\
通过 `$ exit` 或 Ctrl-D 退出容器。

请注意，`docker run` 每次调用都会创建一个新的容器，因此你在容器内所做的所有更改都会消失（除非你显式地恢复之前调用 `docker run` 时创建的那个特定容器）。

Docker 的通常做法是将容器视为"临时的"并以此方式使用。根据 https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#create-ephemeral-containers：

> 临时意味着容器可以被停止和销毁，然后以绝对最少的设置和配置进行重建和替换。

### 列出和终止容器
`$ docker ps` 可用于列出正在运行的容器。

再次运行 `my-dev-env` 镜像，并在另一个终端窗口中执行 `$ docker ps`。你应该会看到类似以下内容：

```
CONTAINER ID   IMAGE                           COMMAND       CREATED          STATUS          PORTS     NAMES
3e80825e4bbd   my-dev-env                       "/bin/bash"   58 seconds ago   Up 58 seconds             festive_pare
```

我们可以使用 `docker exec` 对正在运行的容器执行命令。例如，让我们使用容器 ID 为运行的容器打开另一个 shell。

```bash
$ docker exec -it 3e80825e4bbd /bin/bash
```

现在从此窗口退出容器，并使用容器 ID 终止它。

```bash
$ exit
$ docker kill 3e80825e4bbd
```

请注意，另一个窗口中运行的 `bash` 进程已经终止。

## 卷和绑定挂载
由于在此范式下状态不会持久化，理想的做法是将本地目录绑定挂载到容器中，以便在其中存储持久化文件：

在 macOS、Linux 上，例如：
```bash
$ docker run -it -v "$(pwd)":/workspace my-dev-env /bin/bash
```
请注意，冒号前的路径必须以 /（文件系统根目录）开头。

在 Windows 上，例如：
```
$ docker run -it -v "C:/.../path-to-this-folder":/workspace my-dev-env /bin/bash
```

现在，你可以在容器中导航到 `/workspace` 并列出其中的文件。

请注意，由于系统架构的差异，你可能无法直接运行在宿主机系统上构建的可执行文件，反之亦然。重新编译（例如 `$ make -B`）可以帮助你解决此问题。

请注意，绑定挂载的替代方案是[卷](https://docs.docker.com/engine/storage/volumes/)，这在某些场景下更为适用。

### 权限
在 Docker 容器中创建的文件的权限将与在宿主机系统上创建的文件权限不同。

这是因为你在容器内是 `root` 用户（用户 ID 和组 ID 均为 0），但在宿主机上则不是。

如果你使用的是 macOS/Linux，应准备好检查权限（例如使用 `$ ls -la`），并在必要时修正（例如使用 `chmod` 和 `chown`）。

或者，可以使用 `-u` 标志来设置容器中执行命令所使用的用户和组。

```bash
$ docker run -u "$UID:$GID" -it -v "$(pwd)":/workspace my-dev-env /bin/bash
```

## 一个容器化应用示例
以下是一个容器化应用的 `Dockerfile` 定义：
```dockerfile
# 基于 debian:bookworm 基础镜像
FROM debian:bookworm

# 添加 python3
RUN apt-get update  \
    && DEBIAN_FRONTEND=noninteractive apt-get install -yy --no-install-recommends python3 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# 切换到 /app 作为工作目录
WORKDIR /app

# 将 Dockerfile 从宿主机复制到 /app 用于演示
COPY Dockerfile /app/Dockerfile

# 设置要执行的程序（含参数）
ENTRYPOINT ["python3", "-m", "http.server", "3000"]
```

我们可以构建它：
```bash
$ docker build . -t test-server
```

并使用端口映射运行它，将端口 3000（宿主机）映射到 3000（容器）：
```bash
$ docker run -i -p 3000:3000 test-server
```

现在，如果我们在浏览器中访问 http://localhost:3000，应该能看到由 Python 提供的 HTTP 文件服务器。

如果你有想要尝试的 Web 应用，Docker 网站和网上有大量适用于各种语言的 Dockerfile 示例。

祝你探索愉快！
