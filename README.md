# Xray Core

The existing Dockerfile and `deplexo.yaml` continue to define the Xray/NGINX
deployment. The repository also contains a separate Encore app linked to
Encore Cloud app `xray-core-qte2`; its Go service exposes `GET /health`.
That endpoint reports the Encore service's health and does not start or monitor
the Docker-based Xray service.

## Run and deploy the Encore app

Install and authenticate the [Encore CLI](https://encore.dev/docs/install), then
run the app from this repository root:

```sh
encore run
```

The local API is available at `http://localhost:4000/health`. To deploy the
Encore app to Encore Cloud, use:

```sh
encore deploy
```
