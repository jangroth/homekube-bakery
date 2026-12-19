FROM debian:13-slim@sha256:353279db7fe205451ab3aaf24621c31ce51c344b72fc8a1e9e8003dc03833747 AS tools

# renovate: datasource=github-releases depName=anomalyco/opencode
ARG OPENCODE_VERSION=2.6.5
# renovate: datasource=github-releases depName=cli/cli
ARG GH_VERSION=2.108.0

RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /download
RUN base="https://github.com/anomalyco/opencode/releases/download/v${OPENCODE_VERSION}" \
 && curl -fsSLO "$base/opencode-linux-arm64.tar.gz" \
 && curl -fsSLO "$base/SHA256SUMS" \
 && grep '  opencode-linux-arm64\.tar\.gz$' SHA256SUMS | sha256sum -c - \
 && tar xzf opencode-linux-arm64.tar.gz opencode
RUN base="https://github.com/cli/cli/releases/download/v${GH_VERSION}" \
 && tarball="gh_${GH_VERSION}_linux_arm64.tar.gz" \
 && curl -fsSLO "$base/$tarball" \
 && curl -fsSLO "$base/gh_${GH_VERSION}_checksums.txt" \
 && awk -v f="$tarball" '$2 == f' "gh_${GH_VERSION}_checksums.txt" | sha256sum -c - \
 && tar xzf "$tarball" --strip-components=2 "gh_${GH_VERSION}_linux_arm64/bin/gh"

FROM debian:13-slim@sha256:353279db7fe205451ab3aaf24621c31ce51c344b72fc8a1e9e8003dc03833747

LABEL org.opencontainers.image.source=https://github.com/jangroth/homekube-bakery

RUN apt-get update \
 && apt-get upgrade -y \
 && apt-get install -y --no-install-recommends curl git openssh-client bash tree ca-certificates \
 && rm -rf /var/lib/apt/lists/* \
 && groupadd -g 1000 coder \
 && useradd -u 1000 -g 1000 -d /home/coder -s /bin/bash coder \
 && find / -xdev -type f -perm /6000 -exec chmod a-s {} +

COPY --from=tools --chown=root:root --chmod=755 /download/opencode /download/gh /usr/local/bin/

USER coder
