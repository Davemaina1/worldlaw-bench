FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 python3-pip python3-venv ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN python3 -m pip install --break-system-packages --no-cache-dir \
    python-docx==1.1.2 openpyxl==3.1.5 pypdf==5.1.0 lxml==5.3.0 formulas==1.3.4

WORKDIR /app
COPY deal_room/ /app/deal_room/
RUN mkdir -p /app/output /logs/verifier
