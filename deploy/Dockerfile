# The Go stage runs on the build machine's own architecture and
# cross-compiles: under QEMU an arm64 compile of this module took over 20
# minutes. Only the final stage is per-platform.
FROM --platform=$BUILDPLATFORM golang:1.27.5-trixie@sha256:9e90ede802d84ae4c908cea5ebd9751386bd5c925d94e51c45b38844341e4e50 AS build
ARG TARGETOS TARGETARCH

WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
# The commit this image was built from, so every log line names its release.
# The build workflow passes it; a local build without it says "unknown".
ARG GIT_SHA=unknown
RUN CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -trimpath -ldflags "-s -w -X main.revision=${GIT_SHA}" -o /out/orbit ./cmd/orbit

# Node is the runtime the agent CLIs need (Codex is a Node launcher; Claude
# Code's npm package installs a native binary through a postinstall script).
FROM node:24.24.0-trixie-slim@sha256:fc3d17e5f2086c620cceb5410af6a7b1e44e6e3079865fbd991101784c896fe6

# git is the build runner's: orbit clones, commits and pushes a ticket's
# branch itself (internal/build), with the token in git's environment only.
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates tini git \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Exactly the lockfile. Renovate bumps deploy/cli/package.json, so a CLI
# release reaches the image through a reviewed change like any other pin.
WORKDIR /opt/cli
COPY deploy/cli/package.json deploy/cli/package-lock.json ./
RUN npm ci --omit=dev --no-audit --no-fund && npm cache clean --force

COPY --from=build /out/orbit /usr/local/bin/orbit

# uid 10001 owns nothing else in the image. /data holds scratch run
# directories (every byte a run reads is stored in Postgres) and the Claude
# Code sessions of agents with `session`, so it is a volume: on a tmpfs or the
# container layer those agents start fresh after a restart.
RUN useradd --uid 10001 --create-home --home-dir /home/orbit --shell /usr/sbin/nologin orbit \
    && mkdir -p /data && chown orbit:orbit /data
USER orbit
ENV PATH="/opt/cli/node_modules/.bin:${PATH}" \
    ORBIT_DATA_DIR=/data \
    ORBIT_CONFIG_DIR=/config \
    ORBIT_LISTEN=:8080
EXPOSE 8080

# Liveness, not readiness: a draining instance is alive and must not be
# restarted (traefik health-checks /readyz for routing). start-interval
# makes a new container healthy, and so routable by traefik's docker
# provider, within seconds of listening rather than at the first 30 s tick.
HEALTHCHECK --interval=30s --timeout=5s --retries=3 --start-period=2m --start-interval=2s CMD ["orbit", "healthcheck"]
# tini reaps the CLIs' child processes, which orbit starts in their own
# process groups and kills as a group on timeout.
ENTRYPOINT ["tini", "--", "orbit"]
CMD ["serve"]
