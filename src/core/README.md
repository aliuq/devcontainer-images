# core

基于 <https://github.com/aliuq/devcontainer-images/tree/master/src/base> 的 devcontainer 镜像，预装通用开发工具链，不包含 VS Code 定制，作为 [dev](../dev/README.md) 的基础镜像，[me](../me/README.md) 则基于 dev 构建

## Dockerfile

reference the [Dockerfile](../base/.devcontainer/Dockerfile) for the base image.

## Features

1. [aliuq/devcontainer-features/common:0](https://github.com/aliuq/devcontainer-features)
2. [devcontainers/features/python:1](https://github.com/devcontainers/features/tree/main/src/python)
3. [devcontainers/features/docker-in-docker:2](https://github.com/devcontainers/features/tree/main/src/docker-in-docker)
4. [devcontainers/features/github-cli:1](https://github.com/devcontainers/features/tree/main/src/github-cli)
5. [devcontainers/features/sshd:1](https://github.com/devcontainers/features/tree/main/src/sshd)
