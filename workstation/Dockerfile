FROM debian:trixie-slim

ARG DEBIAN_FRONTEND=noninteractive

# Keep runtime tool directories on PATH during the build and in the workspace.
ENV PATH=/home/blue/.local/bin:/home/blue/.bun/bin:/home/blue/go/bin:/home/blue/.cargo/bin:/usr/local/go/bin:/usr/local/cargo/bin:/opt/nvim/bin:/opt/google-cloud-sdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# System packages and toolchains that come from Debian are kept in one layer;
# language runtimes and CLIs below are pinned to the versions used on the
# workstation reference machine in /etc/nixos.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      build-essential \
      ca-certificates \
      curl \
      git \
      gnupg \
      iproute2 \
      jq \
      less \
      libcap2-bin \
      libgcc-s1 \
      libstdc++6 \
      locales \
      netcat-openbsd \
      openjdk-21-jdk-headless \
      openssh-client \
      openssl \
      pinentry-curses \
      pkg-config \
      procps \
      python3 \
      python3-venv \
      sudo \
      tini \
      unzip \
      wget \
      xz-utils \
      zip \
      zsh \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/*

RUN groupadd --gid 1000 blue \
 && useradd --uid 1000 --gid 1000 --create-home --home-dir /home/blue --shell /bin/zsh blue \
 && install -d -o 1000 -g 1000 -m 0755 /home/blue \
 && printf '%s\n' 'blue ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/blue \
 && chmod 0440 /etc/sudoers.d/blue

# GitHub SSH over port 443 and host keys let Coder's gitssh wrapper clone
# private repositories from inside the workspace without a first-use prompt.
RUN mkdir -p /etc/ssh/ssh_config.d \
 && cat > /etc/ssh/ssh_config.d/40-github.conf <<'EOF'
Host github.com
  HostName ssh.github.com
  Port 443
EOF
RUN cat > /etc/ssh/ssh_known_hosts <<'EOF'
github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
[ssh.github.com]:443 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
EOF
RUN chmod 0644 /etc/ssh/ssh_known_hosts /etc/ssh/ssh_config.d/40-github.conf

# Go 1.27.3 and Node 24.22.2.
RUN curl -fsSL https://go.dev/dl/go1.27.3.linux-amd64.tar.gz | tar -xz -C /usr/local \
 && /usr/local/go/bin/go version

RUN curl -fsSL https://nodejs.org/dist/v24.22.2/node-v24.22.2-linux-x64.tar.xz \
      | tar -xJ -C /usr/local --strip-components=1 \
 && node --version \
 && npm --version

# Go developer tools. Each `go install` names its module separately because
# `@version` only accepts packages from one module per invocation.
RUN set -eux; \
    export PATH=/usr/local/go/bin:$PATH GOBIN=/usr/local/bin GOTOOLCHAIN=local \
           GOCACHE=/tmp/go-build GOMODCACHE=/tmp/go-mod; \
    go install golang.org/x/tools/gopls@v0.25.0; \
    go install github.com/go-delve/delve/cmd/dlv@v1.28.0; \
    rm -rf /tmp/go-build /tmp/go-mod; \
    gopls version; \
    dlv version | head -n 1

# Rust 1.99.1 with IDE/component support. Proxies stay in /usr/local/cargo;
# user-installed crates go to CARGO_HOME=/home/blue/.cargo.
RUN set -eux; \
    export RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo; \
    curl --proto '=https' --tlsv1.2 -fsSL https://sh.rustup.rs -o /tmp/rustup-init.sh; \
    sh /tmp/rustup-init.sh -y --no-modify-path --profile minimal --default-toolchain 1.99.1 \
      --component clippy --component rustfmt --component rust-analyzer --component rust-src; \
    rm -f /tmp/rustup-init.sh; \
    chmod -R a+rX /usr/local/rustup /usr/local/cargo; \
    /usr/local/cargo/bin/rustc --version; \
    /usr/local/cargo/bin/cargo --version; \
    /usr/local/cargo/bin/rustup component list --installed

# Bun 1.4.4 and uv 0.13.9.
RUN set -eux; \
    tmp=$(mktemp -d); \
    trap 'rm -rf "$tmp"' EXIT; \
    curl -fsSL -o "$tmp/bun.zip" https://github.com/oven-sh/bun/releases/download/bun-v1.4.4/bun-linux-x64.zip; \
    unzip -q "$tmp/bun.zip" -d "$tmp"; \
    install -m0755 "$tmp/bun-linux-x64/bun" /usr/local/bin/bun; \
    curl -fsSL -o "$tmp/uv.tar.gz" https://github.com/astral-sh/uv/releases/download/0.13.9/uv-x86_64-unknown-linux-gnu.tar.gz; \
    tar -xzf "$tmp/uv.tar.gz" -C "$tmp"; \
    install -m0755 "$tmp/uv-x86_64-unknown-linux-gnu/uv" /usr/local/bin/uv; \
    install -m0755 "$tmp/uv-x86_64-unknown-linux-gnu/uvx" /usr/local/bin/uvx; \
    bun --version; \
    uv --version

RUN set -eux; \
    export UV_TOOL_DIR=/usr/local/share/uv/tools UV_TOOL_BIN_DIR=/usr/local/bin UV_CACHE_DIR=/tmp/uv-cache; \
    uv tool install --python /usr/bin/python3 pyrefly==1.5.3; \
    uv tool install --python /usr/bin/python3 sqlfluff==4.6.1; \
    rm -rf /tmp/uv-cache /root/.cache/uv; \
    pyrefly --version; \
    sqlfluff --version

# Terminal and editor CLIs pinned to the NixOS workstation versions.
RUN set -eux; \
    tmp=$(mktemp -d); \
    trap 'rm -rf "$tmp"' EXIT; \
    curl -fsSL -o "$tmp/gh.tgz" https://github.com/cli/cli/releases/download/v2.105.0/gh_2.105.0_linux_amd64.tar.gz; \
    mkdir "$tmp/gh"; tar -xzf "$tmp/gh.tgz" -C "$tmp/gh"; \
    install -m0755 "$tmp/gh"/gh_*/bin/gh /usr/local/bin/gh; \
    mkdir -p /opt/nvim; \
    curl -fsSL https://github.com/neovim/neovim/releases/download/v0.12.6/nvim-linux-x86_64.tar.gz \
      | tar -xz -C /opt/nvim --strip-components=1; \
    curl -fsSL -o "$tmp/lazygit.tgz" https://github.com/jesseduffield/lazygit/releases/download/v0.66.3/lazygit_0.66.3_Linux_x86_64.tar.gz; \
    mkdir "$tmp/lazygit"; tar -xzf "$tmp/lazygit.tgz" -C "$tmp/lazygit"; \
    install -m0755 "$tmp/lazygit/lazygit" /usr/local/bin/lazygit; \
    curl -fsSL -o "$tmp/fzf.tgz" https://github.com/junegunn/fzf/releases/download/v0.75.0/fzf-0.75.0-linux_amd64.tar.gz; \
    mkdir "$tmp/fzf"; tar -xzf "$tmp/fzf.tgz" -C "$tmp/fzf"; \
    install -m0755 "$tmp/fzf/fzf" /usr/local/bin/fzf; \
    curl -fsSL -o "$tmp/rg.tgz" https://github.com/BurntSushi/ripgrep/releases/download/15.2.0/ripgrep-15.2.0-x86_64-unknown-linux-musl.tar.gz; \
    mkdir "$tmp/rg"; tar -xzf "$tmp/rg.tgz" -C "$tmp/rg"; \
    install -m0755 "$tmp"/rg/ripgrep-*/rg /usr/local/bin/rg; \
    curl -fsSL -o "$tmp/eza.tgz" https://github.com/eza-community/eza/releases/download/v0.23.5/eza_x86_64-unknown-linux-gnu.tar.gz; \
    mkdir "$tmp/eza"; tar -xzf "$tmp/eza.tgz" -C "$tmp/eza"; \
    install -m0755 "$tmp/eza/eza" /usr/local/bin/eza; \
    curl -fsSL -o "$tmp/fd.tgz" https://github.com/sharkdp/fd/releases/download/v10.5.2/fd-v10.5.2-x86_64-unknown-linux-gnu.tar.gz; \
    mkdir "$tmp/fd"; tar -xzf "$tmp/fd.tgz" -C "$tmp/fd"; \
    install -m0755 "$tmp"/fd/fd-v*/fd /usr/local/bin/fd; \
    curl -fsSL -o "$tmp/zoxide.tgz" https://github.com/ajeetdsouza/zoxide/releases/download/v0.10.0/zoxide-0.10.0-x86_64-unknown-linux-musl.tar.gz; \
    mkdir "$tmp/zoxide"; tar -xzf "$tmp/zoxide.tgz" -C "$tmp/zoxide"; \
    install -m0755 "$tmp/zoxide/zoxide" /usr/local/bin/zoxide; \
    curl -fsSL https://github.com/tree-sitter/tree-sitter/releases/download/v0.27.1/tree-sitter-linux-x64.gz \
      | gzip -dc > /usr/local/bin/tree-sitter; \
    chmod 0755 /usr/local/bin/tree-sitter; \
    curl -fsSL -o /usr/local/bin/jq https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-linux-amd64; \
    curl -fsSL -o /usr/local/bin/yq https://github.com/mikefarah/yq/releases/download/v4.54.1/yq_linux_amd64; \
    chmod 0755 /usr/local/bin/jq /usr/local/bin/yq; \
    curl -fsSL -o "$tmp/talhelper.tgz" https://github.com/budimanjojo/talhelper/releases/download/v3.1.17/talhelper_linux_amd64.tar.gz; \
    mkdir "$tmp/talhelper"; tar -xzf "$tmp/talhelper.tgz" -C "$tmp/talhelper"; \
    install -m0755 "$tmp/talhelper/talhelper" /usr/local/bin/talhelper; \
    curl -fsSL -o "$tmp/rtk.tgz" https://github.com/rtk-ai/rtk/releases/download/v1.2.0/rtk-x86_64-unknown-linux-musl.tar.gz; \
    mkdir "$tmp/rtk"; tar -xzf "$tmp/rtk.tgz" -C "$tmp/rtk"; \
    install -m0755 "$tmp/rtk/rtk" /usr/local/bin/rtk; \
    curl -fsSL -o "$tmp/tuicr.tgz" https://github.com/agavra/tuicr/releases/download/v0.29.0/tuicr-0.29.0-x86_64-unknown-linux-musl.tar.gz; \
    mkdir "$tmp/tuicr"; tar -xzf "$tmp/tuicr.tgz" -C "$tmp/tuicr"; \
    install -m0755 "$tmp/tuicr/tuicr" /usr/local/bin/tuicr; \
    curl -fsSL -o "$tmp/fnm.zip" https://github.com/Schniz/fnm/releases/download/v1.39.0/fnm-linux.zip; \
    mkdir "$tmp/fnm"; unzip -q "$tmp/fnm.zip" -d "$tmp/fnm"; \
    install -m0755 "$tmp/fnm/fnm" /usr/local/bin/fnm; \
    curl -fsSL -o "$tmp/infisical.tgz" https://github.com/Infisical/cli/releases/download/v0.45.6/cli_0.45.6_linux_amd64.tar.gz; \
    mkdir "$tmp/infisical"; tar -xzf "$tmp/infisical.tgz" -C "$tmp/infisical"; \
    install -m0755 "$tmp/infisical/infisical" /usr/local/bin/infisical; \
    curl -fsSL -o "$tmp/helm.tgz" https://get.helm.sh/helm-v4.3.2-linux-amd64.tar.gz; \
    mkdir "$tmp/helm"; tar -xzf "$tmp/helm.tgz" -C "$tmp/helm"; \
    install -m0755 "$tmp/helm/linux-amd64/helm" /usr/local/bin/helm; \
    curl -fsSL -o "$tmp/golangci.tgz" https://github.com/golangci/golangci-lint/releases/download/v2.16.0/golangci-lint-2.16.0-linux-amd64.tar.gz; \
    mkdir "$tmp/golangci"; tar -xzf "$tmp/golangci.tgz" -C "$tmp/golangci"; \
    install -m0755 "$tmp/golangci/golangci-lint-2.16.0-linux-amd64/golangci-lint" /usr/local/bin/golangci-lint; \
    gh --version; \
    nvim --version | head -n 1; \
    lazygit --version; \
    fzf --version; \
    rg --version | head -n 1; \
    eza --version | head -n 1; \
    fd --version; \
    zoxide --version; \
    tree-sitter --version; \
    jq --version; \
    yq --version; \
    talhelper --version; \
    rtk --version; \
    tuicr --version; \
    fnm --version; \
    infisical --version; \
    helm version; \
    golangci-lint --version

# Kubernetes, cloud and infrastructure CLIs.
RUN set -eux; \
    tmp=$(mktemp -d); \
    trap 'rm -rf "$tmp"' EXIT; \
    curl -fsSL -o /usr/local/bin/kubectl https://dl.k8s.io/release/v1.37.2/bin/linux/amd64/kubectl; \
    curl -fsSL -o /usr/local/bin/talosctl https://github.com/siderolabs/talos/releases/download/v1.14.6/talosctl-linux-amd64; \
    curl -fsSL -o /usr/local/bin/telepresence https://github.com/telepresenceio/telepresence/releases/download/v2.35.0/telepresence-linux-amd64; \
    chmod 0755 /usr/local/bin/kubectl /usr/local/bin/talosctl /usr/local/bin/telepresence; \
    curl -fsSL -o "$tmp/terraform.zip" https://releases.hashicorp.com/terraform/1.17.2/terraform_1.17.2_linux_amd64.zip; \
    unzip -p "$tmp/terraform.zip" terraform > /usr/local/bin/terraform; \
    curl -fsSL -o "$tmp/vault.zip" https://releases.hashicorp.com/vault/2.0.3/vault_2.0.3_linux_amd64.zip; \
    unzip -p "$tmp/vault.zip" vault > /usr/local/bin/vault; \
    chmod 0755 /usr/local/bin/terraform /usr/local/bin/vault; \
    kubectl version --client; \
    talosctl version --client; \
    telepresence version; \
    terraform version; \
    vault version

# Google Cloud SDK and the GKE auth plugin.
RUN set -eux; \
    tmp=$(mktemp -d); \
    trap 'rm -rf "$tmp" /tmp/gcloud-config' EXIT; \
    curl -fsSL -o "$tmp/gcloud.tar.gz" https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-593.0.0-linux-x86_64.tar.gz; \
    tar -xzf "$tmp/gcloud.tar.gz" -C /opt; \
    export CLOUDSDK_CONFIG=/tmp/gcloud-config CLOUDSDK_CORE_DISABLE_PROMPTS=1; \
    gcloud components install gke-gcloud-auth-plugin --quiet; \
    gcloud --version; \
    gke-gcloud-auth-plugin --version | head -n 1

# omp is installed from the official installer at image build time, using the
# newest stable release. Updates ship with a new image version instead of
# downloading a binary into each workspace's home directory.
RUN set -eux; \
    export PI_INSTALL_DIR=/usr/local/bin; \
    curl -fsSL https://omp.sh/install | sh; \
    test -x /usr/local/bin/omp; \
    /usr/local/bin/omp --version

ENV HOME=/home/blue \
    USER=blue \
    SHELL=/bin/zsh \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    EDITOR=nvim \
    VISUAL=nvim \
    GOROOT=/usr/local/go \
    GOPATH=/home/blue/go \
    RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/home/blue/.cargo \
    JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 \
    NPM_CONFIG_PREFIX=/home/blue/.local

WORKDIR /home/blue
USER blue
