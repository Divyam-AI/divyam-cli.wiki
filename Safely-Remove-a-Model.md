# Safely Remove a Model

Safely remove a model from your service account without breaking active routing. Instead of deleting a model outright, the recommended approach is to train a new selector that excludes the model, promote it to production, retire the old selector, and then disable the model.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Step 1: Create a New Selector Without the Model](#step-1-create-a-new-selector-without-the-model)
- [Step 2: Route Traffic to the New Selector](#step-2-route-traffic-to-the-new-selector)
- [Step 3: Promote the New Selector to Prod](#step-3-promote-the-new-selector-to-prod)
- [Step 4: Retire the Old Selector](#step-4-retire-the-old-selector)
- [Step 5: Disable the Model in Model Info](#step-5-disable-the-model-in-model-info)

---

## Prerequisites

Before starting, ensure the following are set up and exported:

- **Organization** — a Divyam organization; export its ID as `$DIVYAM_ORG_ID`
- **Service Account** — a service account under that organization; export its ID as `$DIVYAM_SA_ID` and its API token as `$DIVYAM_API_TOKEN`

You will also need:
- `$OLD_SELECTOR` — the ID of the selector currently in production
- `<model-info-id>` — the ID of the model-info entry for the model you want to remove

Export the standard connection values:

```bash
export DIVYAM_ORG_ID=<your org id>
export DIVYAM_SA_ID=<your service account id>
export DIVYAM_API_TOKEN=<your service account api token>
```

Once these are set, the corresponding flags can be omitted from all CLI commands below.

> **Tip:** Instead of exporting these values each session, you can save them as a named config:
> ```bash
> divyam config set -c <config-name> -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID -t $DIVYAM_API_TOKEN
> divyam config use <config-name>
> ```
> See [Manage CLI Configuration](Config) for details. Once activated, the CLI picks up all stored values automatically.

---

## Step 1: Create a New Selector Without the Model

Create a new selector that includes all candidate models **except** the one you want to remove. This ensures the new selector is trained and ready before any routing changes are made.

```bash
divyam selector create \
  --name "selector-without-removed-model" \
  -m "openai:gpt-4o,openai:gpt-4o-mini"
```

Note the `id` from the output and export it:

```bash
export NEW_SELECTOR=<id>
```

Verify the selector reaches the `TRAINED` state before proceeding:

```bash
divyam selector ls --states TRAINED
```

---

## Step 2: Route Traffic to the New Selector

Gradually route a portion of traffic to the new selector to validate behavior before full promotion.

```bash
divyam sa update \
  --traffic-allocation-config '{"control": 10.0, "selector_disabled": 80.0, "'"$NEW_SELECTOR"'": 10.0}'
```

---

## Step 3: Promote the New Selector to Prod

Once you are confident in the new selector's behavior, promote it to production:

```bash
divyam selector update --id $NEW_SELECTOR --to-prod
```

---

## Step 4: Retire the Old Selector

After the new selector is live in production, retire the old one:

```bash
divyam selector update --id $OLD_SELECTOR --retire
```

---

## Step 5: Disable the Model in Model Info

As a final cleanup step, disable the model so it is no longer active or selectable:

```bash
divyam model-info update \
  --id <model-info-id> \
  --is-selection-enabled false \
  --is-active false
```

The model is now fully removed from routing and inactive in your service account.
