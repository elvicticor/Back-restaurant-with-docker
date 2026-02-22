# ── Etapa 1: Builder ────────────────────────────────────────────────────────
# Usamos latest para que Cargo resuelva siempre dependencias con el compilador actual.
FROM rust:latest AS builder

WORKDIR /app

# Dependencias del sistema para compilar con SQLx
RUN apt-get update && apt-get install -y --no-install-recommends \
    pkg-config libssl-dev libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# SQLX_OFFLINE=true: compila sin conectarse a la BD.
# Genera los metadatos (.sqlx/) localmente con:
#   cargo install sqlx-cli && cargo sqlx prepare
ENV SQLX_OFFLINE=true

# Copiar manifiestos primero para cachear la descarga de dependencias.
# Este paso solo se re-ejecuta si Cargo.toml cambia.
COPY Cargo.toml ./
RUN cargo fetch

# Compilar el código fuente real
COPY src ./src
COPY migrations ./migrations
RUN cargo build --release

# ── Etapa 2: Runtime (imagen mínima) ────────────────────────────────────────
FROM debian:bookworm-slim AS runtime

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates libpq5 curl \
    && rm -rf /var/lib/apt/lists/*

# Usuario sin privilegios (no ejecutar como root)
RUN useradd -ms /bin/bash appuser
USER appuser
WORKDIR /app

COPY --from=builder /app/target/release/order-service .
COPY --from=builder /app/migrations ./migrations

EXPOSE 3001

HEALTHCHECK --interval=15s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -sf http://localhost:3001/health || exit 1

CMD ["./order-service"]
