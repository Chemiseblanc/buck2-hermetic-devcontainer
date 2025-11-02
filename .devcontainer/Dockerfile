################################################################################
# Build stage: buck2
################################################################################
FROM rust:1.83-slim-bookworm AS buck2-builder

# Install build dependencies for buck2
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y \
    git \
    build-essential \
    pkg-config \
    libssl-dev \
    protobuf-compiler

# Clone and build buck2
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/usr/local/cargo/git \
    git clone --depth 1 --branch latest https://github.com/facebook/buck2.git /tmp/buck2 \
    && cd /tmp/buck2 \
    && cargo build --release \
    && strip target/release/buck2

################################################################################
# Build stage: lazygit
################################################################################
FROM golang:1.23-bookworm AS lazygit-builder

# Clone and build lazygit
RUN --mount=type=cache,target=/go/pkg/mod \
    git clone --depth 1 --branch v0.44.1 https://github.com/jesseduffield/lazygit.git /tmp/lazygit \
    && cd /tmp/lazygit \
    && go build -ldflags="-s -w" -o lazygit

################################################################################
# Build stage: fzf
################################################################################
FROM golang:1.23-bookworm AS fzf-builder

# Clone and build fzf
RUN --mount=type=cache,target=/go/pkg/mod \
    git clone --depth 1 https://github.com/junegunn/fzf.git /tmp/fzf \
    && cd /tmp/fzf \
    && go build -ldflags="-s -w" -o fzf

################################################################################
# Build stage: ripgrep
################################################################################
FROM rust:1.83-slim-bookworm AS ripgrep-builder

# Install build dependencies for ripgrep
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y \
    git \
    build-essential

# Clone and build ripgrep
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/usr/local/cargo/git \
    git clone --depth 1 --branch 14.1.1 https://github.com/BurntSushi/ripgrep.git /tmp/ripgrep \
    && cd /tmp/ripgrep \
    && cargo build --release \
    && strip target/release/rg

################################################################################
# Build stage: lf
################################################################################
FROM golang:1.23-bookworm AS lf-builder

# Clone and build lf
RUN --mount=type=cache,target=/go/pkg/mod \
    git clone --depth 1 --branch r32 https://github.com/gokcehan/lf.git /tmp/lf \
    && cd /tmp/lf \
    && go build -ldflags="-s -w" -o lf

################################################################################
# Build stage: delta
################################################################################
FROM rust:1.83-slim-bookworm AS delta-builder

# Install build dependencies for delta
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y \
    git \
    build-essential \
    pkg-config \
    libssl-dev

# Clone and build delta
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/usr/local/cargo/git \
    git clone --depth 1 --branch 0.18.2 https://github.com/dandavison/delta.git /tmp/delta \
    && cd /tmp/delta \
    && cargo build --release \
    && strip target/release/delta

################################################################################
# Build stage: uv
################################################################################
FROM rust:1.83-slim-bookworm AS uv-builder

# Install build dependencies for uv
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y \
    git \
    build-essential \
    pkg-config \
    libssl-dev

# Clone and build uv
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/usr/local/cargo/git \
    git clone --depth 1 --branch 0.5.5 https://github.com/astral-sh/uv.git /tmp/uv \
    && cd /tmp/uv \
    && cargo build --release \
    && strip target/release/uv

################################################################################
# Build stage: bazelisk
################################################################################
FROM golang:1.23-bookworm AS bazelisk-builder

# Clone and build bazelisk
RUN --mount=type=cache,target=/go/pkg/mod \
    git clone --depth 1 --branch v1.24.0 https://github.com/bazelbuild/bazelisk.git /tmp/bazelisk \
    && cd /tmp/bazelisk \
    && go build -ldflags="-s -w" -o bazelisk

################################################################################
# Final stage: Development container
################################################################################
FROM debian:stable-slim

# Avoid prompts from apt
ENV DEBIAN_FRONTEND=noninteractive

# Update and install essential packages including locales
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y \
    curl \
    wget \
    git \
    git-lfs \
    apt-transport-https \
    ca-certificates \
    gnupg \
    lsb-release \
    vim \
    unzip \
    zip \
    jq \
    tree \
    qemu-system-x86 \
    qemu-system-arm \
    qemu-user-static \
    qemu-utils \
    locales

# Configure locale
RUN sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen \
    && dpkg-reconfigure --frontend=noninteractive locales \
    && update-locale LANG=en_US.UTF-8

ENV LANG=en_US.UTF-8 \
    LANGUAGE=en_US:en \
    LC_ALL=en_US.UTF-8

# Install Node.js (LTS)
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    curl -fsSL https://deb.nodesource.com/setup_lts.x | bash - \
    && apt-get install -y nodejs

# Install Python
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    python3-venv

# Install GitHub CLI
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg \
    && chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
    && apt-get update \
    && apt-get install -y gh

# Install AI CLI tools
RUN npm install -g @anthropic-ai/claude-code @openai/codex @github/copilot @google/gemini-cli

# # Install Docker CLI and Docker Compose for Docker-in-Docker
# RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
#     --mount=type=cache,target=/var/lib/apt,sharing=locked \
#     curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg \
#     && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null \
#     && apt-get update \
#     && apt-get install -y docker-ce-cli docker-compose-plugin

# Copy all binaries from builder stages
COPY --from=buck2-builder /tmp/buck2/target/release/buck2 /usr/local/bin/buck2
COPY --from=lazygit-builder /tmp/lazygit/lazygit /usr/local/bin/lazygit
COPY --from=fzf-builder /tmp/fzf/fzf /usr/local/bin/fzf
COPY --from=ripgrep-builder /tmp/ripgrep/target/release/rg /usr/local/bin/rg
COPY --from=lf-builder /tmp/lf/lf /usr/local/bin/lf
COPY --from=delta-builder /tmp/delta/target/release/delta /usr/local/bin/delta
COPY --from=uv-builder /tmp/uv/target/release/uv /usr/local/bin/uv
# COPY --from=bazelisk-builder /tmp/bazelisk/bazelisk /usr/local/bin/bazelisk

# Create symlink for bazel command to point to bazelisk
# RUN ln -s /usr/local/bin/bazelisk /usr/local/bin/bazel

# Create a non-root user
ARG USERNAME=dev
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update \
    && apt-get install -y sudo \
    && echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

# Set the default user
USER $USERNAME

# Set working directory
WORKDIR /workspace