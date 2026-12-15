FROM ubuntu/bind9:latest
LABEL authors="Sebastux" version="1.0" commentaire="Conteneur dns pour le site saveurs et vins."

ENV TZ=Europe/Paris

RUN apt-get update \
 && apt-get install -y --no-install-recommends bind9-dnsutils \
 && rm -rf /var/lib/apt/lists/*