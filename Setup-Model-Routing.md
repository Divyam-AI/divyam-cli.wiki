# Setup Model Routing

## Table of Contents

- [Prerequisites](#prerequisites)
- [Create a Selector](#create-a-selector)
- [Update WTP for a Selector](#update-wtp-for-a-selector)
- [Promote a Selector to Prod](#promote-a-selector-to-prod)
- [Manage traffic to a selector](#manage-traffic-to-a-selector)
- [Deprecate a Selector](#deprecate-a-selector)

---

## Prerequisites

- [Setup Your Account](Setup-Your-Account)
After completion, Set the following env vars:

```bash
export DIVYAM_ENDPOINT=<your endpoint>
export DIVYAM_SA_ID=<your service account id>
export DIVYAM_SA_API_KEY=<your service account api key>
export DIVYAM_ORG_ID=<your org id>
```
- [Register Model Info](Manage-Model-Info) — register at least two models 

---

## Create a Selector

A selector defines which candidate models to route between for an incoming request.

```bash
divyam selector create \
  -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID \
  --name "my-selector" \
  -m "openai:gpt-4o,openai:gpt-4o-mini"
```

> Note the `id` and export it:

```bash
export DIVYAM_SELECTOR=<selector-id>
```

> Verify whether the state of your selector is `TRAINED`:

```bash
divyam selector ls --org-id $DIVYAM_ORG_ID --api-token $DIVYAM_SA_API_KEY --states TRAINED
```

---

## Update WTP for a Selector

WTP lambda controls how the selector balances response quality against cost.

- `0.0` — pure quality, cost ignored
- `0.5` — balanced (recommended starting point)
- `1.0` — strong cost preference

Single lambda (sets both high-quality and cost-efficient to the same value):
```bash
divyam selector update --id $DIVYAM_SELECTOR --lambda 0.5
```

Separate lambdas for each mode:
```bash
divyam selector update --id $DIVYAM_SELECTOR --high-quality-lambda 0.8 --cost-savings-lambda 0.2
```

---

## Promote a Selector to Prod
```bash
divyam selector update --id $DIVYAM_SELECTOR --to-prod
```

---

## Manage traffic to a selector

> Configure traffic split to the new selector. To start, route 10% with:

```bash
divyam sa update --id $DIVYAM_SA_ID --traffic-allocation-config '{"control": 10.0, "selector_disabled": 80.0, "'"$DIVYAM_SELECTOR"'": 10.0}' -t $DIVYAM_SA_API_KEY
```

---

## Deprecate a Selector
```bash
divyam selector update --id $DIVYAM_SELECTOR --retire
```

---
