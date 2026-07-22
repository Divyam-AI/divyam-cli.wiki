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
export DIVYAM_API_TOKEN=<your service account api token>
export DIVYAM_ORG_ID=<your org id>
```

Once these are set, the corresponding flags can be omitted from all CLI commands below.

> **Tip:** Instead of exporting these values each session, you can save them as a named config:
> ```bash
> divyam config set -c <config-name> -e $DIVYAM_ENDPOINT \
>   -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID -t $DIVYAM_API_TOKEN
> divyam config use <config-name>
> ```
> See [Manage CLI Configuration](Config) for details. Once activated, the CLI picks up all stored values automatically.

- [Register Model Info](Manage-your-LLM-models): register at least two models

---

## Create a Selector

A selector defines which candidate models to route between for an incoming request. Either a config file (-c/--config-file) or an extractor strategy (-x/--extractor-strategy) must be provided with the selector create command.

```bash
divyam selector create \
  --name "my-selector" \
  -m "openai:gpt-4o,openai:gpt-4o-mini"
  -x message_history
```
When using `-c/--config-file`, the file captures the selector training and evaluation setup:
datasets, stage settings, and model provider metadata used to build routing behavior.
For a minimal starter example, use
[`sample-selector-config.yaml`](utils/mmlu-pro-selector-config.yaml).

```bash
divyam selector create \
  --name "my-selector" \
  -m "openai:gpt-4o,openai:gpt-4o-mini"
  -c <path/to/config/file>
```

> Note the `id` and export it:

```bash
export DIVYAM_SELECTOR=<selector-id>
```

> Verify whether the state of your selector is `TRAINED`:

```bash
divyam selector get --id <model-selector-id>
```

> The selector output hides the internal endpoint by default. Add `--details` to include the selector config and training metadata. Sensitive values such as API keys stay redacted.

---

## Update WTP for a Selector

WTP lambda controls how the selector balances response quality against cost.

- `0.0`: pure quality, cost ignored
- `0.5`: balanced (recommended starting point)
- `1.0`: strong cost preference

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
divyam sa update --traffic-allocation-config '{"control": 10.0, "selector_disabled": 80.0, "'"$DIVYAM_SELECTOR"'": 10.0}'
```

---

## Deprecate a Selector
```bash
divyam selector update --id $DIVYAM_SELECTOR --retire
```

---
