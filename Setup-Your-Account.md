# Setup Your Account

## Table of Contents

- [Overview](#overview)
- [Self Managed Deployment](#self-managed-deployment)
- [Initialize Divyam](#initialize-divyam)
- [Basic Verification](#basic-verification)
- [Change Admin Password](#change-admin-password)
- [Create Your Org](#create-your-org)
- [Create a Service Account](#create-a-service-account)

---

## Overview
      
This page is only for admins of self-managed divyam deployments. If you are not an admin 
- contact [hello@divyam.ai](mailto:hello@divyam.ai) when using Divyam as a fully managed cloud deployment
- contact your instance admin when using Divyam as a self-managed (on premise or private cloud) deployment 


**Prerequisite:** The Divyam CLI must be installed on your machine before proceeding. See [Installation](Installation).

> If the Divyam CLI cannot be installed locally, it can be run with a docker container:
> ```bash
> alias divyam="docker run --rm -it \
>   --entrypoint /bin/bash \
>   asia-south1-docker.pkg.dev/prod-benchmarking/divyam-router-docker-as1/divyam-cli:latest"
> ```

> If docker is not available locally, it can be run directly on the cluster as a pod:
> ```bash
> alias divyam="kubectl -n router-controller-dev-ns run divyam-cli \
>   --image=asia-south1-docker.pkg.dev/prod-benchmarking/divyam-router-docker-as1/divyam-cli:latest \
>   --restart=Never --rm -it --"
> ```
> Add this alias to your shell profile (e.g. `~/.bashrc` or `~/.zshrc`) and then use the `divyam` command as normal throughout this guide.

---

## Self Managed Deployment

Divyam can be deployed as a self-managed deployment using the [official deployment guide](https://github.com/Divyam-AI/divyam-deployment/tree/main/azure#divyam-deployment-on-azure). Follow the steps in the guide to provision the required infrastructure and deploy the Divyam services.

---

## Initialize Divyam

After a successful deployment, the following are created by default:

- `org_admins` — a default organization with a default admin user
- `admin@dashboard.divyam.ai` — system admin user with default password `Divyam#2025`, with privileges to create orgs, users, and service accounts

Set up environment variables for ease of use in the commands below:

```bash
# E.g. https://divyam.acme.org
export DIVYAM_ENDPOINT=<your endpoint>
export DIVYAM_USER=admin@dashboard.divyam.ai
export DIVYAM_PASSWORD="Divyam#2025"
```

> **Tip:** Instead of exporting these values each session, you can save them as a named config:
> ```bash
> divyam config set -c <config-name> -e <divyam-endpoint> -u <user> -p <password>
> divyam config use -c <config-name>
> ```
> See [Manage CLI Configuration](Config) for details. Once activated, the CLI picks up all stored values automatically.

---

## Basic Verification

Verify that the Divyam API and database are reachable:

```bash
divyam org ls
```

Expected output:

```
┌──┬──────────┬────────┐
│Id│Name      │Security│
│  │          │Policy  │
├──┼──────────┼────────┤
│1 │org_admins│        │
└──┴──────────┴────────┘
```

---

## Change Admin Password

```bash
divyam user update --email $DIVYAM_USER --user-password
```

You will be prompted to enter a new password. Then update your environment variable:

```bash
export DIVYAM_PASSWORD=<new password>
```

---

## Create Your Org

An organization is the top-level container for all Divyam entities.

```bash
divyam org create --name <your org name>
```

Expected output:

```
┌──┬───────────────────────┬────────┐
│Id│Name                   │Security│
│  │                       │Policy  │
├──┼───────────────────────┼────────┤
│2 │<your org name>        │        │
└──┴───────────────────────┴────────┘
```

Note the `Id` from the first column and export it:

```bash
export DIVYAM_ORG_ID=<id from above>
```
or use config command
```bash
divyam config set -c <your-config-name> -o <id from above>
```

---

## Create a Service Account

A service account is the operational identity your applications use to access the Divyam API. Choose a name that captures the use case and environment, for example `acme-planner-agent-dev-sa`.

```bash
divyam sa create --name <your sa name>
```

Expected output:

```
┌──────────────────┬────────────────┬────────┬─────────────────┬──────────────────────┐
│ Id               │ Name           │ Org Id │ Org Name        │ Api Key              │
├──────────────────┼────────────────┼────────┼─────────────────┼──────────────────────┤
│ cVFlYm99R49k98ZC │ <your-sa-name> │ 2      │ <your org name> │ divyam-v1-**********  │
└──────────────────┴────────────────┴────────┴─────────────────┴──────────────────────┘
```

> **IMPORTANT:** Save the API Key (starts with `divyam-v1-`) from the output. You will not be able to retrieve it again.

Export the service account ID and API token:

```bash
export DIVYAM_SA_ID=<id from above>
export DIVYAM_API_TOKEN=<api key from above>
```

> **Tip:** You can save all these values as a named config instead of exporting each session. See [Manage CLI Configuration](Config).
