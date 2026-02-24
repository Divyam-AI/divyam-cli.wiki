# Manage Model Selectors

## Table of Contents

- [Prerequisites](#prerequisites)
- [Create a Selector](#create-a-selector)
- [Update WTP for a Selector](#update-wtp-for-a-selector)
- [Promote a Selector to Prod](#promote-a-selector-to-prod)
- [Add Selector to Traffic Config](#add-selector-to-traffic-config)
- [Deprecate a Selector](#deprecate-a-selector)

---

## Prerequisites

Before managing selectors, complete the following setup:

- [Create an Organization](Create-Org) — exports `$DIVYAM_ORG_ID`
- [Create a Service Account](Create-Service-Account) — exports `$DIVYAM_SA_ID` and `$DIVYAM_SA_API_KEY`
- [Register a Model Provider](Create-Model-Info) — registers at least one model provider

---

## Create a Selector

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

Verify whether the state of your selector is TRAINED:
```bash
divyam selector ls --org-id $DIVYAM_ORG_ID --api-token $DIVYAM_SA_API_KEY --states TRAINED
```

---

## Update WTP for a Selector

Single lambda (sets both high-quality and cost-efficient to the same value):
```bash
divyam selector update --id $DIVYAM_SELECTOR --lambda 0.5
```

Separate lambdas for each mode:
```bash
divyam selector update --id $DIVYAM_SELECTOR --high-quality-lambda 0.8 --cost-savings-lambda 0.3
```

---

## Promote a Selector to Prod
```bash
divyam selector update --id $DIVYAM_SELECTOR --to-prod
```

---

## Add Selector to Traffic Config
```bash
divyam sa update --id $DIVYAM_SA_ID --traffic-allocation-config '{"control": 10.0, "selector_disabled": 90.0}' -t $DIVYAM_SA_API_KEY
```

---

## Deprecate a Selector
```bash
divyam selector update --id $DIVYAM_SELECTOR --retire
```

---
