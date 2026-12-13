# Derived Omnigent host image with the GitLab CLI (`glab`) added, for
# microsandbox runners that serve GitLab trigger automations. The stock
# host image (deploy/docker/Dockerfile `host` target) ships `gh` but not
# `glab`; the GitLab trigger template expects glab or a GitLab MCP server
# on the runner (see web/src/components/scheduled/triggerTemplates.ts and
# docs/GITLAB.md).
#
# Build (from repo root), multi-arch like the official image:
#
#   docker buildx build --platform linux/amd64,linux/arm64 \
#     -t ghcr.io/acme/omnigent-host:glab -f deploy/microsandbox/Dockerfile \
#     --push .
#
# Then point the server at it via `sandbox.microsandbox.image` or
# OMNIGENT_MICROSANDBOX_HOST_IMAGE (see README.md in this directory).
#
# Credentials are NOT baked in: glab reads GITLAB_TOKEN from the
# environment at runtime, so inject that name through
# `sandbox.microsandbox.env` (the host→runner hop forwards GITLAB_TOKEN
# by default, like GIT_TOKEN). The ENV line at the bottom bakes in
# OMNIGENT_RUNNER_ENV_PASSTHROUGH=GITLAB_TOKEN (names, not secrets) so the
# agent CLI's filtered environment inside a session keeps the token too.

ARG BASE_IMAGE=ghcr.io/omnigent-ai/omnigent-host:latest
FROM ${BASE_IMAGE}

# GitLab CLI (`glab`) — pinned + SHA256-verified per arch, same pattern as
# the `gh` install in deploy/docker/Dockerfile. To bump, update
# GLAB_VERSION and both SHA256s from the release's checksums.txt at
# https://gitlab.com/gitlab-org/cli/-/releases.
ARG GLAB_VERSION=1.138.0
ARG GLAB_SHA256_AMD64=e05114f037d4d93a80003c410473c271421808c2939163d490fc30d4107d9971
ARG GLAB_SHA256_ARM64=568c4b073c3d5c3740e03652e54fdd879424108571c5d4b91313ad1ca2143f93
RUN set -eu; \
    arch="$(dpkg --print-architecture)"; \
    case "$arch" in \
      amd64) sha="$GLAB_SHA256_AMD64" ;; \
      arm64) sha="$GLAB_SHA256_ARM64" ;; \
      *) echo "ERROR: unsupported arch '$arch' for glab" >&2; exit 1 ;; \
    esac; \
    asset="glab_${GLAB_VERSION}_linux_${arch}.tar.gz"; \
    curl -fsSL -o /tmp/glab.tar.gz \
      "https://gitlab.com/gitlab-org/cli/-/releases/v${GLAB_VERSION}/downloads/${asset}"; \
    echo "${sha}  /tmp/glab.tar.gz" | sha256sum -c -; \
    tar -xzf /tmp/glab.tar.gz -C /tmp bin/glab; \
    install -m 0755 /tmp/bin/glab /usr/local/bin/glab; \
    rm -rf /tmp/glab.tar.gz /tmp/bin; \
    test -x /usr/local/bin/glab; \
    installed="$(/usr/local/bin/glab --version 2>&1 | grep -oE '[0-9]+\.[0-9]+\.[0-9]+' | head -n1)"; \
    if [ "$installed" != "$GLAB_VERSION" ]; then \
      echo "ERROR: glab reports '${installed:-<unparseable>}', expected '$GLAB_VERSION'." >&2; \
      exit 1; \
    fi; \
    echo "glab ${GLAB_VERSION} pinned (sha256 verified)"

# Name (not value) the GitLab credential the runner→agent-session hop must
# keep: the agent CLI's environment is deny-by-default
# (omnigent/inner/agent_env.py), so without this the `glab auth status` step in
# the GitLab trigger template reports no authenticated tokens even though the
# host→runner hop already forwards GITLAB_TOKEN by default. Names only — the
# token itself still arrives at runtime via `sandbox.microsandbox.env`.
ENV OMNIGENT_RUNNER_ENV_PASSTHROUGH=GITLAB_TOKEN
