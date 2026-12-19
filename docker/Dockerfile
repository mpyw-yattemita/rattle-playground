# Rattle builds and runs only on x86-64 Linux, so mise.toml builds this image for linux/amd64.
# On Apple silicon, Docker Desktop runs it under Rosetta.
FROM debian:trixie-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      bash coreutils findutils gawk sed grep diffutils git ca-certificates curl \
      build-essential musl-tools procps time \
 && rm -rf /var/lib/apt/lists/*

# mise installs the toolchains listed in docker/mise.toml.
ENV MISE_DATA_DIR=/opt/mise \
    MISE_CONFIG_DIR=/etc/mise \
    MISE_YES=1 \
    RUSTUP_HOME=/opt/rustup \
    CARGO_HOME=/opt/cargo \
    PATH=/opt/mise/shims:/opt/cargo/bin:$PATH
RUN curl -fsSL https://mise.run | MISE_INSTALL_PATH=/usr/local/bin/mise sh
COPY mise.toml /etc/mise/config.toml
RUN mise install && mise reshim \
 && ln -s "$(mise which bazelisk)" /usr/local/bin/bazel \
 && rustup show

WORKDIR /work
