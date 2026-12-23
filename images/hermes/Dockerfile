FROM debian:13-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979 AS tools

# renovate: datasource=github-releases depName=cli/cli
ARG GH_VERSION=2.108.0
# renovate: datasource=github-releases depName=coder/coder
ARG CODER_VERSION=2.40.3

RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /download
RUN base="https://github.com/cli/cli/releases/download/v${GH_VERSION}" \
 && tarball="gh_${GH_VERSION}_linux_arm64.tar.gz" \
 && curl -fsSLO "$base/$tarball" \
 && curl -fsSLO "$base/gh_${GH_VERSION}_checksums.txt" \
 && awk -v f="$tarball" '$2 == f' "gh_${GH_VERSION}_checksums.txt" | sha256sum -c - \
 && tar xzf "$tarball" --strip-components=2 "gh_${GH_VERSION}_linux_arm64/bin/gh"
RUN base="https://github.com/coder/coder/releases/download/v${CODER_VERSION}" \
 && tarball="coder_${CODER_VERSION}_linux_arm64.tar.gz" \
 && curl -fsSLO "$base/$tarball" \
 && curl -fsSLO "$base/coder_${CODER_VERSION}_checksums.txt" \
 && awk -v f="$tarball" '$2 == f' "coder_${CODER_VERSION}_checksums.txt" | sha256sum -c - \
 && tar xzf "$tarball" ./coder

FROM nousresearch/hermes-agent:v1.0.8@sha256:9e2becbb852d515be0261ae813bffbfc5bd0389446e90e7518f93b4d58be90a0

LABEL org.opencontainers.image.source=https://github.com/jangroth/homekube-bakery

# Upstream's uv directory is versioned, so the link target is resolved at build time.
RUN apt-get update \
 && apt-get upgrade -y \
 && apt-get install -y --no-install-recommends jq \
 && rm -rf /var/lib/apt/lists/* \
 && set -- /opt/hermes/tools/uv-*-linux-arm64 \
 && [ $# -eq 1 ] && [ -x "$1/uv" ] && [ -x "$1/uvx" ] \
 && ln -s "$1/uv" /usr/local/bin/uv \
 && ln -s "$1/uvx" /usr/local/bin/uvx

COPY --from=tools --chown=root:root --chmod=755 /download/gh /download/coder /usr/local/bin/
