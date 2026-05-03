# Git Version Control

> [中文版本](README-zh.md)

## Using Docker
We provide a `Dockerfile` containing the dependencies needed to complete the exercises.

Note that if you are using Linux or WSL 2/Linux, you may not need Docker to complete the exercises. Also see below for an alternative approach using VS Code dev containers.

You need to:
1. Build an image from the `Dockerfile` using `docker build`.
1. Download the exercise files (if any) and place them in a directory.
1. Run a container using `docker run`, bind mounting the directory containing the required files.

Remember that file changes outside the bind mounted directory will be "lost" when the container terminates.

### Example
```bash
$ cd 01-git-env/
# Place exercise files in the 01-git-env/ directory (no files)
$ docker build -t my-dev-env .
$ docker run -it -v "$(pwd)":/workspace my-dev-env /bin/bash
# Complete the exercises under /workspace
```

### Notes
There are complexities around using SSH inside a Docker container, as key pairs generated inside a container are only available inside that container (unless you bind mount `~/.ssh`).

This will affect `git` operations (e.g. `git clone`, `git pull`, `git push`) against remote repositories (GitHub).

There are several solutions:
1. Perform `git` operations only on the host machine and bind mount the directory
1. Use HTTPS, https://stackoverflow.com/a/70320541
1. Use Visual Studio Code dev containers

## Visual Studio Code Dev Containers
While we will continue to provide Dockerfiles to support a plain Docker experience, you can also use [Visual Studio Code dev containers](https://code.visualstudio.com/docs/devcontainers/containers) for a container-backed VS Code development environment.

See `devcontainer` for more instructions.
