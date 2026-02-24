## Overview

Model Info entities hold the connection details for your AI providers — the provider URL, API key, and model names. You need at least one before creating a selector or running chat completions.

Ensure you have:

- **Model provider URL**, for example:
  - `https://api.openai.com/v1`
  - `https://acme-eastus2.services.ai.azure.com/models`
- **Model provider API key**
- **List of models to use**, for example:
  - `gpt-4.1, gpt-4.1-mini, gpt-4.1-nano, o4-mini`

---

## Register a Model Provider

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
