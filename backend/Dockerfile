FROM python:3.12-slim
USER root
# Pull in Debian's security fixes that landed after the base image was built
# (tunegrab's pattern; trivy flags e.g. libzstd1/zlib1g until this runs).
RUN apt-get update && apt-get -y upgrade && rm -rf /var/lib/apt/lists/*
RUN useradd --system --uid 10001 flyby && mkdir /data && chown flyby /data
COPY server.py /app/server.py
USER flyby
WORKDIR /app
EXPOSE 8787
CMD ["python", "-u", "server.py"]
