## Overview

A service account is the operational identity your applications use to access the Divyam API. It holds model info, selectors, and its own API key. Choose a name that captures the use/scope and environment, for example:

```
acme-planner-agent-dev-sa
```

---

## Create a Service Account

```bash
divyam sa create -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD \
  --org-id $DIVYAM_ORG_ID --name=<your sa name>
```

Expected output:

```
┌──────────────────┬────────────────┬────────┬────────────────┬──────────────────────┐
│ Id               │ Name           │ Org Id │ Org Name       │ Api Key              │
├──────────────────┼────────────────┼────────┼────────────────┼──────────────────────┤
│ cVFlYm99R49k98ZC │ <your-sa-name> │ 2      │ <your org name>│ divyam-v1-**********  │
└──────────────────┴────────────────┴────────┴────────────────┴──────────────────────┘
```

> **IMPORTANT:** Save the API Key (starts with `divyam-v1-`) from the output. Client applications will need this key to access Divyam services. Make sure to save this API key.

Export the service account ID and API key for use in further commands:

```bash
export DIVYAM_SA_ID=<id from above>
export DIVYAM_SA_API_KEY=<api key from above>
```
