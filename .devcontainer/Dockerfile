FROM mcr.microsoft.com/devcontainers/rust:1

# Optional: install extra tools
RUN apt-get update && apt-get install -y \
    pkg-config \
    libssl-dev \
    build-essential

# Create vscode user
RUN useradd -m -s /bin/bash vscode && \
    echo "vscode ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/vscode && \
    chmod 0440 /etc/sudoers.d/vscode

USER vscode
WORKDIR /workspace