FROM python:3.11.13-slim-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY dbt_intro/ /app/
COPY dbt_prod/ /root/.dbt/

RUN python -m pip install --upgrade pip \
    && python -m pip install --no-cache-dir dbt-postgres

ENTRYPOINT ["dbt"]
