# DevContainer Images

[![DevContainer](https://shields.nn.hn.cn/github/actions/workflow/status/aliuq/devcontainer-images/build.yml?label=Build)](./.github/workflows/build.yml)
[![DevContainer](https://shields.nn.hn.cn/github/actions/workflow/status/aliuq/devcontainer-images/build-app.yml?label=Build%20App)](./.github/workflows/build-app.yml)
[![Pulls](https://shields.nn.hn.cn/docker/pulls/aliuq/devcontainer?label=Pulls)](https://hub.docker.com/r/aliuq/devcontainer)
[![features](https://shields.nn.hn.cn/badge/devcontainer--features-blue?logo=github)](https://github.com/aliuq/devcontainer-features)

![base](https://shields.nn.hn.cn/docker/image-size/aliuq/devcontainer/base?label=base)
![alpine](https://shields.nn.hn.cn/docker/image-size/aliuq/devcontainer/alpine?label=alpine)
![debian](https://shields.nn.hn.cn/docker/image-size/aliuq/devcontainer/debian?label=debian)
![core](https://shields.nn.hn.cn/docker/image-size/aliuq/devcontainer/core?label=core)
![dev](https://shields.nn.hn.cn/docker/image-size/aliuq/devcontainer/dev?label=dev)
![me](https://shields.nn.hn.cn/docker/image-size/aliuq/devcontainer/me?label=me)

**Minimal, maintained DevContainer images for development and CI.**

---

Support registries:

- `ghcr.io/aliuq/devcontainer:<tag>`
- `aliuq/devcontainer:<tag>`
- `registry.cn-hangzhou.aliyuncs.com/aliuq/devcontainer:<tag>`
> Aliyun ACR publishing is temporarily paused. The workflow currently publishes to GHCR and Docker Hub only.

Run a container:

```bash
docker run -it --rm ghcr.io/aliuq/devcontainer:base /bin/zsh
```

## Quick start

Create `.devcontainer/devcontainer.json` file in your workspace root with the following content:

```json
{
  "name": "My DevContainer",
  "image": "ghcr.io/aliuq/devcontainer:base"
}
```

## Build locally

```bash
git clone https://github.com/aliuq/devcontainer-images.git
cd devcontainer-images
# Build the base image
devcontainer build --image-name base:local --workspace-folder src/base
# Build the base image with plain logs
# BUILDKIT_PROGRESS=plain devcontainer build --image-name base:local-1 --workspace-folder src/base
docker run -it --rm base:local /bin/zsh
```

## Available tags

- `devcontainer:base` — Ubuntu-based image
- `devcontainer:alpine` — Alpine image
- `devcontainer:debian` — Debian image
- `devcontainer:core` — shared toolchain layer on `base` (features, no VS Code customizations)
- `devcontainer:dev` — development image on `core`, with VS Code customizations
- `devcontainer:me` — personal image on `dev`

Image dependency chain:

```text
base ──> core ──> dev ──> me
```

`base-debian` and `base-alpine` are standalone variants. Build in dependency order, since each image pulls its parent from the registry.

---

## Links

- Devcontainer Features: <https://github.com/devcontainers/features>
- Devcontainer Images: <https://github.com/devcontainers/images>
- Devcontainer Documentation: <https://containers.dev/>
- Devcontainer Cli: <https://github.com/devcontainers/cli>
