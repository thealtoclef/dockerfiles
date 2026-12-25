FROM debian:trixie-slim

# System packages: refresh apt indexes, install the base, then discard indexes.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      build-essential ca-certificates curl git jq lazygit less \
      openssh-client pkg-config python3 python3-venv ripgrep sudo \
      unzip xz-utils zip zsh \
 && rm -rf /var/lib/apt/lists/*

SHELL ["/bin/bash", "-e", "-o", "pipefail", "-c"]
ARG TARGETARCH
ENV RUSTUP_HOME=/opt/rustup
ENV PATH=/usr/local/go/bin:/opt/cargo/bin:$PATH

# Direct upstream downloads.
RUN go_version="$(curl -fsSL 'https://go.dev/VERSION?m=text' | head -n 1)" \
 && curl -fsSL "https://go.dev/dl/${go_version}.linux-${TARGETARCH}.tar.gz" \
    | tar -xz -C /usr/local

RUN node_arch="${TARGETARCH/amd64/x64}" \
 && node_version="$(curl -fsSL https://nodejs.org/dist/index.json \
    | jq -er 'first(.[] | select(.version | contains("-") | not)).version')" \
 && curl -fsSL "https://nodejs.org/dist/${node_version}/node-${node_version}-linux-${node_arch}.tar.xz" \
    | tar -xJ -C /usr/local --strip-components=1

# Official upstream installers. Nothing installed in the PVC-mounted home.
RUN curl -fsSL https://bun.sh/install | BUN_INSTALL=/usr/local SHELL=/bin/sh bash \
 && curl -fsSL https://sh.rustup.rs | CARGO_HOME=/opt/cargo sh -s -- -y --no-modify-path --profile minimal \
 && curl -fsSL https://astral.sh/uv/install.sh | UV_UNMANAGED_INSTALL=/usr/local/bin sh \
 && curl -fsSL https://omp.sh/install | PI_INSTALL_DIR=/usr/local/bin sh

# User-facing CLI packages, installed system-wide with their package manager.
RUN export UV_TOOL_DIR=/opt/uv-tools UV_TOOL_BIN_DIR=/usr/local/bin UV_NO_CACHE=1 \
 && uv tool install --python /usr/bin/python3 ruff \
 && uv tool install --python /usr/bin/python3 ty

# Workspace account and GitHub SSH over port 443.
RUN groupadd --gid 1000 blue \
 && useradd --uid 1000 --gid 1000 --create-home --shell /bin/zsh blue \
 && install -m 0440 /dev/null /etc/sudoers.d/blue \
 && printf '%s\n' 'blue ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/blue \
 && printf '%s\n' 'Host github.com' '  HostName ssh.github.com' '  Port 443' > /etc/ssh/ssh_config.d/40-github.conf \
 && printf '%s\n' \
      '[ssh.github.com]:443 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl' \
      > /etc/ssh/ssh_known_hosts

ENV HOME=/home/blue SHELL=/bin/zsh LANG=C.UTF-8
WORKDIR /home/blue
USER blue
