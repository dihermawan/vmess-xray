# Xray Core

The existing Dockerfile and `deplexo.yaml` continue to define the Xray/NGINX
deployment. The repository also contains a separate Encore app configured for
Encore Cloud app `xray-core-qte2`; its Go service exposes `GET /health`.
That endpoint reports the Encore service's health and does not start or monitor
the Docker-based Xray service.

## Run and deploy the Encore app

Install the [Encore CLI](https://encore.dev/docs/install), authenticate, and link
this repository to the existing Encore app from the repository root:

```sh
encore auth login
encore platform link --attach xray-core-qte2 --github dihermawan/vmess-xray
```

Run the app locally:

```sh
encore run
```

The local API is available at `http://localhost:4000/health`. After pushing a
branch, deploy it to an Encore Cloud environment with:

```sh
encore deploy new --env <environment> --branch <branch> --wait
```
