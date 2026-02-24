## Table of Contents

- [Overview](#overview)
- [Create an Organization](Create-Org)
- [Create a Service Account](Create-Service-Account)
- [Register a Model Provider](Create-Model-Info)
- [Create a Model Selector](#create-a-model-selector)
- [Promote Selector to Production](#promote-selector-to-production)
- [Test with Chat](#test-with-chat)

---

## Overview

Run these steps once to get from zero to a live model selector.

---

## Create an Organization

> See [Create an Organization](Create-Org) for the full guide.

---

## Create a Service Account

> See [Create a Service Account](Create-Service-Account) for the full guide.

---

## Register a Model Provider

> See [Register a Model Provider](Create-Model-Info) for the full guide.

---

## Create a Model Selector

A selector defines which candidate models to route between.

```bash
divyam selector create \
  -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID \
  --name "my-selector" \
  -m "openai:gpt-4o,openai:gpt-4o-mini"
```

Note the `id` and export it:
```bash
export DIVYAM_SELECTOR=7
```

---

## Verify whether the state of your selector is TRAINED
```bash
divyam selector ls --org-id $DIVYAM_ORG_ID --api-token $DIVYAM_SA_API_KEY --states TRAINED
```

---

## Run the below command to set the wtp-lambda parameter
Single lambda (sets both high-quality and cost-efficient to the same value):
```bash
divyam selector update --id $DIVYAM_SELECTOR --lambda 0.5
```

Separate lambdas for each mode:
```bash
divyam selector update --id $DIVYAM_SELECTOR --high-quality-lambda 0.8 --cost-savings-lambda 0.3
```

---

## Promote Selector to Production
```bash
divyam selector update --id $DIVYAM_SELECTOR --to-prod
```

---

## Update traffic allocation config for your service account
```bash
divyam sa update --id $DIVYAM_SA_ID --traffic-allocation-config '{"control": 10.0, "selector_disabled": 90.0}' -t $DIVYAM_SA_API_KEY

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
