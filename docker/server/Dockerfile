# syntax=docker/dockerfile:1

# Python 3.11 é a versão do Raspberry Pi OS bookworm: o piwheels tem wheels ARM
# prontas para ela, o que evita compilar tudo no Pi 3.
# Fixada por digest (índice multi-arch); o Dependabot atualiza o digest.
FROM python:3.11-slim-bookworm@sha256:ef56ae98435cc40d8a27020b0b32a9941515acd5840f0fba34858bb34dd362d1 AS base

FROM base AS build
ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_EXTRA_INDEX_URL=https://www.piwheels.org/simple
RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential \
    && rm -rf /var/lib/apt/lists/*
RUN python -m venv /opt/venv
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

# O libgpiod_pulsein do Blinka (quem lê o DHT) é estático: o runtime não
# precisa de bibliotecas de sistema extras, só do /dev/gpiochip0.
FROM base
COPY --from=build /opt/venv /opt/venv
ENV PATH=/opt/venv/bin:$PATH \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1
WORKDIR /app
COPY app.py sensors.py ./
EXPOSE 5000
# Sem root. O acesso a /dev/gpiochip0 e /dev/gpiomem vem do grupo gpio do host,
# cujo GID varia: o compose.yaml o adiciona com group_add (GPIO_GID).
USER 1000:1000
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s \
    CMD python -c "import sys, urllib.request; sys.exit(urllib.request.urlopen('http://127.0.0.1:5000/health', timeout=3).status != 200)"
CMD ["python", "app.py"]
