# Built from the workspace root: `docker build -f services/allocation-agent/Dockerfile .`
# (the Cargo workspace manifest and lockfile live at the repository root).
FROM rust:1-bookworm AS builder
RUN apt-get update && apt-get install -y --no-install-recommends \
    cmake make g++ pkg-config libssl-dev libsasl2-dev libcurl4-openssl-dev libzstd-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY Cargo.toml Cargo.lock ./
COPY services ./services
RUN cargo build --release --locked -p allocation-agent

FROM gcr.io/distroless/cc-debian12:nonroot
WORKDIR /
COPY --from=builder /app/target/release/allocation-agent /allocation-agent
COPY --from=builder /app/services/allocation-agent/config.yaml /config.yaml
USER 65532:65532
EXPOSE 8083
ENTRYPOINT ["/allocation-agent"]
