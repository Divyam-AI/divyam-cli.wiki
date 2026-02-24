## Table of Contents

- [Overview](#overview)
- [Create an Organization](#create-an-organization)
- [Create a Service Account](#create-a-service-account)
- [Register a Model Provider](#register-a-model-provider)
- [Create a Model Selector](#create-a-model-selector)
- [Promote Selector to Production](#promote-selector-to-production)
- [Test with Chat](#test-with-chat)

---

## Overview

Run these steps once to get from zero to a live model selector.

---

## Create an Organization

```bash
divyam org create --name "Acme Corp"
```

Note the `id` in the output, then export it:
```bash
export DIVYAM_ORG=42
```

---

## Create a Service Account

A service account is the operational identity your applications use. It holds model info, selectors, and its own API token.

```bash
divyam sa create -o $DIVYAM_ORG --name "prod-sa"
```

Note the `id` and `apiToken` fields in the output:
```bash
export DIVYAM_SA="sa-abc-123"
export DIVYAM_TOKEN="<apiToken from output>"   # update your wrapper token
```

---

## Register a Model Provider

Connect your AI provider's API key and models. The `--provider-api-key` flag is prompted interactively (no echo).

```bash
divyam model-info create \
  -o $DIVYAM_ORG -s $DIVYAM_SA \
  --provider-name "openai" \
  --provider-api-key \
  --provider-base-url "https://api.openai.com/v1" \
  --model-names "gpt-4o,gpt-4o-mini"
```

---

## Create a Model Selector

A selector defines which candidate models to route between.

```bash
divyam selector create \
  -o $DIVYAM_ORG -s $DIVYAM_SA \
  --name "my-selector" \
  -m "openai:gpt-4o,openai:gpt-4o-mini"
```

Note the `id` and export it:
```bash
export DIVYAM_SELECTOR=7
```

---

## Promote Selector to Production

> **Note:** Selectors start as `INACTIVE`. Promote when ready.

```bash
divyam selector update --id $DIVYAM_SELECTOR --to-prod
```

---

## Test with Chat

```bash
divyam chat --model-name "gpt-4o" --latency
```

Expected output:
```
 ____  _
|  _ \(_)_   _ _   _  __ _ _ __ ___
| | | | \ \ / / | | |/ _` | '_ ` _ \
| |_| | |\ V /| |_| | (_| | | | | | |
|____/|_| \_/  \__, |\__,_|_| |_| |_|
               |___/

Divyam: Hello, my name is Divyam. I'm a simple chatbot. How may I assist you today?
You: What is 2 + 2?
Thinking |
Divyam: 2 + 2 equals 4.
Latency: Took 1.23 sec
You: bye
Divyam: Goodbye!
```

Type `exit` or `bye` to end the session.

---
