# Manage Model Providers

## Table of Contents

- [Pre-requisites](#pre-requisites)
- [Register a new model](#register-a-new-model)
- [Disable an existing model](#disable-an-existing-model)
- [Enable an existing model](#enable-an-existing-model)

---

## Pre-requisites

Create org-id and service account if not already done. Follow links in [Create an Organization](Create-Org) and [Create a Service Account](Create-Service-Account).

---

## Register a new model

```bash
divyam model-info create -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD \
  --org-id $DIVYAM_ORG_ID \
  --service-account-id $DIVYAM_SA_ID \
  --provider-name openai \
  --provider-baseurl <provider url> \
  --provider-api-key <provider key> \
  --model-names gpt-4.1,gpt-4.1-mini,gpt-4.1-nano,o4-mini
```

> **Note:** The `--provider-api-key` flag can also be omitted to be prompted for the key interactively.

> Once registered, [verify the model with chat completions](Getting-Started#verify-chat-completions).

---

## Disable an existing model

```bash
divyam model-info update --id <model-info-id> --is-selection-enabled false --is-active false -t "$DIVYAM_TOKEN"
```

---

## Enable an existing model

```bash
divyam model-info update --id <model-info-id> --is-selection-enabled true --is-active true -t "$DIVYAM_TOKEN"
```

> After enabling, [verify the model with chat completions](Getting-Started#verify-chat-completions).
