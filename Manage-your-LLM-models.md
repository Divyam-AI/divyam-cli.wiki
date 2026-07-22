# Manage your LLM Models

## Table of Contents

- [Prerequisites](#prerequisites)
- [Register a New Model](#register-a-new-model)
- [Register a Fine-tuned Model](#fine-tuned-models)
- [List Registered Models](#list-registered-models)
- [Disable an Existing Model](#disable-an-existing-model)
- [Enable an Existing Model](#enable-an-existing-model)
- [Verify Chat Completions](#verify-chat-completions)

---

## Prerequisites

Please ensure you have successfully completed [Set Up Your Account](Setup-Your-Account) before proceeding. You will need the following environment variables configured:

```bash
export DIVYAM_ENDPOINT=<your endpoint>
export DIVYAM_USER=<your username>
export DIVYAM_PASSWORD=<your password>
export DIVYAM_API_TOKEN=<your service account api token>
export DIVYAM_ORG_ID=<your org id>
export DIVYAM_SA_ID=<your service account id>
```

Once these are set, the corresponding flags can be omitted from all CLI commands below.

> **Tip:** Instead of exporting these values each session, you can save them as a named config:
> ```bash
> divyam config set -c <config-name> -e $DIVYAM_ENDPOINT -u $DIVYAM_USER -p $DIVYAM_PASSWORD \
>   -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID -t $DIVYAM_API_TOKEN
> divyam config use -c <config-name>
> ```
> See [Manage CLI Configuration](Config) for details. Once activated, the CLI picks up all stored values automatically.

---

## Register a New Model

Before the running the below command, you should have file containing model pricing details such as [mock-model-pricing.yaml](utils/mock-model-pricing.yaml). Add the pricing details of your model and provide the file during model-info creation

```bash
divyam model-info create \
  --provider-name openai \
  --provider-base-url <provider url> \
  --provider-api-key <provider key> \
  --api-type COMPLETIONS \
  --model-names gpt-4.1,gpt-4.1-mini,gpt-4.1-nano,o4-mini \
  --model-pricing-yaml <path-to-model-pricing-yaml-file>
```

> The `--provider-api-key` flag can also be omitted to be prompted for the key interactively.

> Once registered, [verify the model with chat completions](#verify-chat-completions).

> Set `--api-type` to `COMPLETIONS` for providers that implement `/chat/completions`, or `RESPONSES` for the `/responses` interface.

### Set pricing directly

Instead of `--model-pricing-yaml`, you can pass pricing inline. Use `--input-price` and `--output-price` together, with optional `--currency` (default `USD`) and `--per-n-tokens` (default `1000000`):

```bash
divyam model-info create \
  --provider-name vllm \
  --provider-base-url <provider url> \
  --provider-api-key <provider key> \
  --model-names google/gemma-4-E4B-it \
  --input-price 0.06 --output-price 0.24 \
  --currency USD --per-n-tokens 1000000
```

The same pricing flags apply to `divyam model-info update`.

---

## Fine-tuned Models

Divyam maintains a catalog of known model names to determine the API request/response format schema for each model. Fine-tuned model IDs are not in this catalog, so without a base model, Divyam cannot resolve the correct format schema for the fine-tuned model. Setting a base model tells Divyam to use the base model's catalog entry for format resolution instead.

To associate a fine-tuned model with its base model at registration time,
use `<fine-tuned-name>:<base-model-name>` in `--model-names`
(model names must not contain colons):

```bash
divyam model-info create \
  --provider-name <provider> \
  --provider-base-url <provider url> \
  --provider-api-key <provider key> \
  --model-names <fine-tuned-model-name>:<base-model-name> \
  --model-pricing-yaml <path-to-model-pricing-yaml-file>
```

To set or update the base model on an already-registered model:

```bash
divyam model-info update --id <model-info-id> --base-model-name <base-model-name>
```

To remove the base model association:

```bash
divyam model-info update --id <model-info-id> --unset-base-model-name
```

---

## List Registered Models

To view all models registered under your service-account, run:

```bash
divyam model-info ls
```

---

## Disable an Existing Model

```bash
divyam model-info update --id <model-info-id> --is-selection-enabled false --is-active false
```

---

## Enable an Existing Model

```bash
divyam model-info update --id <model-info-id> --is-selection-enabled true --is-active true
```

> After enabling, [verify the model with chat completions](manage-model-info#verify-chat-completions).

---

## Verify chat completions

Run the sample CLI based chat-bot to ensure Divyam routes the chat completions successfully to the target model:

```bash
divyam chat --model-name <your-model-name>
```

You should see successful responses to your prompts:

```
oooooooooo.      o8o
`888'   `Y8b     `"'
 888      888   oooo   oooo    ooo   oooo    ooo    .oooo.     ooo. .oo.  .oo.
 888      888   `888    `88.  .8'     `88.  .8'    `P  )88b    `888P"Y88bP"Y88b
 888      888    888     `88..8'       `88..8'      .oP"888     888   888   888
 888     d88'    888      `888'         `888'      d8(  888     888   888   888
o888bood8P'     o888o      `8'           .8'       `Y888""8o   o888o o888o o888o
                                      .o..P'
                                      `Y8P'


Divyam: Hello, my name is Divyam. I'm a simple chatbot. How may I assist you today?

You: Hi
Divyam: Hello! How can I help you today?

You: Do you know what is the date today
Divyam: Yes, today is June 12, 2024.

You: is that your birthday
Divyam: As an AI, I don't have a birthday like humans do. I was created by OpenAI, and my
development has gone through many versions and updates over time, rather than a single
birthdate. But thanks for asking! If you have a birthday coming up, I'd love to hear about it.
```

### Test with a production payload

Test the onboarded model with a production-representative payload:

```bash
curl $DIVYAM_ENDPOINT/v1/chat/completions \
  -H "Authorization: Bearer $DIVYAM_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<your-model-name>",
    "messages": <your-production-messages>
  }'
```

> Replace `<your-production-messages>` with the actual messages array from your production payload.