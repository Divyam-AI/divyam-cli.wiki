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
>   asia-south1-docker.pkg.dev/prod-benchmarking/divyam-router-docker-as1/divyam-cli:0.0.12"
> ```

> If docker is not available locally, it can be run directly on the cluster as a pod:
> ```bash
> alias divyam="kubectl -n router-controller-dev-ns run divyam-cli \
>   --image=asia-south1-docker.pkg.dev/prod-benchmarking/divyam-router-docker-as1/divyam-cli:0.0.11 \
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
export DIVYAM_ADMIN_USER=admin@dashboard.divyam.ai
export DIVYAM_ADMIN_PASSWD="Divyam#2025"
```

---

## Basic Verification

Verify that the Divyam API and database are reachable:

```bash
divyam org ls -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD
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
divyam user update -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD \
  --email $DIVYAM_ADMIN_USER --user-password
```

You will be prompted to enter a new password. Then update your environment variable:

```bash
export DIVYAM_ADMIN_PASSWD=<new password>
```

---

## Create Your Org

An organization is the top-level container for all Divyam entities.

```bash
divyam org create -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD \
  --name <your org name>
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

---

## Create a Service Account

A service account is the operational identity your applications use to access the Divyam API. Choose a name that captures the use case and environment, for example `acme-planner-agent-dev-sa`.

```bash
divyam sa create -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD \
  --org-id $DIVYAM_ORG_ID --name <your sa name>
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

Export the service account ID and API key:

```bash
export DIVYAM_SA_ID=<id from above>
export DIVYAM_SA_API_KEY=<api key from above>
```
