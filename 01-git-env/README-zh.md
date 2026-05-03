# Git 版本控制

> [English version](README.md)

## 使用 Docker
我们会提供一个 `Dockerfile`，其中包含完成练习所需的依赖。

请注意，如果你使用的是 Linux 或 WSL 2/Linux，可能不需要使用 Docker 来完成练习。此外，请参见下文关于使用 VS Code 开发容器的替代方案说明。

你需要：
1. 使用 `docker build` 从 `Dockerfile` 构建镜像。
1. 下载练习文件（如果有）并放置在某个目录中。
1. 使用 `docker run` 运行容器，并将包含所需文件的目录绑定挂载。

请记住，当容器终止时，绑定挂载目录以外的文件更改将会"丢失"。

### 示例
```bash
$ cd 01-git-env/
# 将练习文件放在 01-git-env/ 目录中（没有文件）
$ docker build -t my-dev-env .
$ docker run -it -v "$(pwd)":/workspace my-dev-env /bin/bash
# 在 /workspace 目录下完成练习
```

### 注意事项
在 Docker 容器内使用 SSH 存在复杂性，因为容器内生成的密钥对仅在容器内可用（除非绑定挂载 `~/.ssh`）。

这将影响针对远程仓库（GitHub）的 `git` 操作（例如 `git clone`、`git pull`、`git push`）。

有以下几种解决方案：
1. 仅在宿主机上执行 `git` 操作，并绑定挂载目录
1. 使用 HTTPS，https://stackoverflow.com/a/70320541
1. 使用 Visual Studio Code 开发容器

## Visual Studio Code 开发容器
虽然我们将继续提供 Dockerfile 以支持普通的 Docker 体验，你也可以使用 [Visual Studio Code 开发容器](https://code.visualstudio.com/docs/devcontainers/containers) 来获得容器支持的 VS Code 开发环境。

请参见 `devcontainer` 获取更多说明。
