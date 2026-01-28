# Caddy Layer 4 Docker Image

A repo that just handles building a docker image of Caddy with the caddy-l4 plugin.

This repo builds a new image every week to ensure the image stays up to date.

Run it with the associated `compose.yaml` file or use the following command:

```sh
docker run -it --rm -v ./caddy:/etc/caddy ghcr.io/bianchidotdev/caddy-l4:latest
```
