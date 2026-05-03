# Introduction

> [中文版本](README-zh.md)

## What is Docker?
Docker is a set of tools for creating, running, and using "containers", a Linux concept that has evolved significantly over the past decade for running and deploying applications on shared servers. (For more details on what "containers" specifically mean for Docker, see the OCI (Open Container Initiative) standard https://opencontainers.org/release-notices/v1-0-0/).

A **container** is essentially an isolated workspace on a Linux system, running on top of a small, isolated virtual filesystem based on a container **image** file.

This isolation means that, for example, processes in a container can only see other processes, files, and resources within that container, and not those in other containers or the host system (though containers can network with each other, and folders on the host machine can be "mounted" inside containers).

Once an **image** is built and uploaded (pushed) to a container registry (well-known public registries include Docker Hub, ghcr.io, gitlab.com), it can be downloaded (pulled) to other machines and run as a **container** using Docker, provided that the target architecture for which the image was built is supported.

Containerized applications are typically packaged with all their dependencies (e.g. CLI tools, required system libraries and runtimes, `node_modules` for Node.js apps), though dependent services (e.g. databases, `redis`, observability tools) are usually provided by other independent containers.

This makes application deployment reproducible and potentially scalable (e.g. using Kubernetes with a container runtime). Containers can be treated as "black box" appliances that can be started, stopped, and replaced as needed, without needing to understand all the intricate details of what is inside any individual container.

Today, many open-source Linux distributions (e.g. alpine, ubuntu, debian), language runtimes/compilers (e.g. node, ruby, gcc, rustc, pypi), web applications (e.g. GitLab, Canvas LMS, nginx), and many other projects (which you can find on GitHub, GitLab, etc.) provide pre-built Docker images.

Docker is widely used in CI/CD pipelines and automated testing!

### How does Docker work?
Docker uses Linux kernel [namespaces](https://earthly.dev/blog/namespaces-and-containers-in-depth/#different-types-of-linux-namespaces) and cgroups ("control groups") to achieve container isolation. https://docs.docker.com/engine/security/

This is much lighter-weight than running virtual machines, and is one of Docker's main selling points over virtualization (both Type 1 and Type 2).

All Docker containers on a given system share the same Linux kernel, whereas for virtual machines, each VM must have its own "guest" operating system and kernel, which consumes more memory and processor time.

You can have many more containers than virtual machines, and applications generally run faster inside containers than in VMs (since each VM's guest OS/kernel consumes more CPU time).

## Installation
Please follow https://docs.docker.com/get-docker/ to install Docker. Ensure your system meets the requirements and that you have sufficient free disk space.

If you are using Linux, we do not recommend installing Docker Desktop (the GUI). Instead, follow the Docker Engine installation instructions appropriate for your distribution.

Manually installing Docker by following Linux instructions inside WSL 2 on Windows is not recommended (as it likely won't work). Install via Docker Desktop instead.

---

If you are using Linux, you may need to add yourself to the Docker group so that you can run commands without sudo. https://docs.docker.com/engine/install/linux-postinstall/

## Confirming Docker Installation
Run the command `$ docker images`.

This should execute successfully and list the images on your system. (If you have just installed Docker, you should have none)

## Building a Docker Image
Create a new directory and save the following as a Dockerfile (no extension).

```dockerfile
FROM debian:bookworm
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -yy --no-install-recommends git procps \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

In the new directory containing this Dockerfile, run `$ docker build . -t my-dev-env`.

This will build a Docker image (tagged `my-dev-env:latest`) that inherits from the `debian:bookworm` base image, adding 1 **layer** on top of the base image, containing the files created, updated, or deleted by the commands executed in the `RUN` instruction (e.g., this includes packages installed by apt, such as `git`).

Here is the full set of Dockerfile instructions: https://docs.docker.com/engine/reference/builder/

You may also be interested in inspecting images to see the files within, e.g. using [dive](https://github.com/wagoodman/dive), or using `docker save` to save an image to a file and extracting the tar archive.

## Running a Docker Image
We can now run the image by:
```bash
$ docker run -it my-dev-env /bin/bash
```

This creates a container (containing a writable layer on top of the image) and drops you into an interactive bash terminal session inside it.

You should see something similar to:
```bash
root@<container-id>:/#
```

Check `$ uname -a` and verify the output shows Linux.\
Check `$ whoami` to determine your user identity within the container.\
Check `$ ps -ef` to see what processes are currently running in the container.\
Exit the container via `$ exit` or Ctrl-D.

Note that `docker run` creates a new container with each invocation, so all changes you make inside the container will vanish (unless you explicitly resume the specific container created by a previous `docker run` invocation).

The usual practice with Docker is to treat containers as "ephemeral" and use them accordingly. Per https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#create-ephemeral-containers:

> Ephemeral means that the container can be stopped and destroyed, then rebuilt and replaced with an absolute minimum of set-up and configuration.

### Listing and Killing Containers
`$ docker ps` can be used to list running containers.

Run the `my-dev-env` image again, and in another terminal window execute `$ docker ps`. You should see something similar to:

```
CONTAINER ID   IMAGE                           COMMAND       CREATED          STATUS          PORTS     NAMES
3e80825e4bbd   my-dev-env                       "/bin/bash"   58 seconds ago   Up 58 seconds             festive_pare
```

We can use `docker exec` to execute commands on a running container. For example, let's open another shell to the running container using its container ID.

```bash
$ docker exec -it 3e80825e4bbd /bin/bash
```

Now exit the container from this window and kill it using its container ID.

```bash
$ exit
$ docker kill 3e80825e4bbd
```

Note that the running `bash` process in the other window has terminated.

## Volumes and Bind Mounts
Since state is not persisted under this paradigm, it is ideal to bind mount a local directory into the container so you can store persistent files there:

On macOS, Linux, e.g.:
```bash
$ docker run -it -v "$(pwd)":/workspace my-dev-env /bin/bash
```
Note that the path before the colon must start with / (the filesystem root).

On Windows, e.g.:
```
$ docker run -it -v "C:/.../path-to-this-folder":/workspace my-dev-env /bin/bash
```

You can now navigate to `/workspace` inside the container and list the files there.

Note that due to differences in system architecture, you may not be able to directly run executables built on the host system and vice versa. Recompiling (e.g. `$ make -B`) can help you resolve this.

Note that an alternative to bind mounts are [volumes](https://docs.docker.com/engine/storage/volumes/), which are more appropriate for some use cases.

### Permissions
Files created in a Docker container will have different permissions from files created on the host system.

This is because you are the `root` user inside the container (user ID and group ID both 0), but not on the host.

If you are using macOS/Linux, you should be prepared to inspect permissions (e.g. using `$ ls -la`) and correct them if necessary (e.g. using `chmod` and `chown`).

Alternatively, the `-u` flag can be used to set the user and group with which to execute commands inside the container.

```bash
$ docker run -u "$UID:$GID" -it -v "$(pwd)":/workspace my-dev-env /bin/bash
```

## An Example Containerized Application
Below is a `Dockerfile` definition for a containerized application:
```dockerfile
# Base off the debian:bookworm base image
FROM debian:bookworm

# Add python3
RUN apt-get update  \
    && DEBIAN_FRONTEND=noninteractive apt-get install -yy --no-install-recommends python3 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Change to /app as the working directory
WORKDIR /app

# Copy the Dockerfile from the host machine into /app for demonstration
COPY Dockerfile /app/Dockerfile

# Set the program (with arguments) to execute
ENTRYPOINT ["python3", "-m", "http.server", "3000"]
```

We can build it:
```bash
$ docker build . -t test-server
```

And run it with port mapping, mapping port 3000 (host) to 3000 (container):
```bash
$ docker run -i -p 3000:3000 test-server
```

Now if we visit http://localhost:3000 in a browser, we should see the HTTP file server served by Python.

If you have a web app you want to try out, the Docker website and the web has plenty of Dockerfile examples for various languages.

Happy exploring!
