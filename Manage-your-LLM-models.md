# Manage your LLM Models

## Table of Contents

- [Prerequisites](#prerequisites)
- [Register a New Model](#register-a-new-model)
- [Disable an Existing Model](#disable-an-existing-model)
- [Enable an Existing Model](#enable-an-existing-model)
- [Verify Chat Completions](#verify-chat-completions)

---

## Prerequisites

Please ensure you have successfully completed [Set Up Your Account](Setup-Your-Account) before proceeding. You will need the following environment variables configured:

```bash
export DIVYAM_ENDPOINT=<your endpoint>
export DIVYAM_ADMIN_USER=<your admin username>
export DIVYAM_ADMIN_PASSWD=<your admin password>
export DIVYAM_ORG_ID=<your org id>
export DIVYAM_SA_ID=<your service account id>
export DIVYAM_SA_API_KEY=<your service account api key>
```

---

## Register a New Model

Before the running the below command, you should have file containing model pricing details such as [mock-model-pricing.yaml](utils/mock-model-pricing.yaml). Add the pricing details of your model and provide the file during model-info creation

```bash
divyam model-info create -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD \
  --org-id $DIVYAM_ORG_ID \
  --service-account-id $DIVYAM_SA_ID \
  --provider-name openai \
  --provider-baseurl <provider url> \
  --provider-api-key <provider key> \
  --model-names gpt-4.1,gpt-4.1-mini,gpt-4.1-nano,o4-mini
  --model-pricing-yaml <path-to-model-pricing-yaml-file>
```

> The `--provider-api-key` flag can also be omitted to be prompted for the key interactively.

> Once registered, [verify the model with chat completions](manage-model-info#verify-chat-completions).

---

## Disable an Existing Model

```bash
divyam model-info update --id <model-info-id> --is-selection-enabled false --is-active false -t "$DIVYAM_SA_API_KEY"
```

---

## Enable an Existing Model

```bash
divyam model-info update --id <model-info-id> --is-selection-enabled true --is-active true -t "$DIVYAM_SA_API_KEY"
```

> After enabling, [verify the model with chat completions](manage-model-info#verify-chat-completions).

---

## Verify chat completions

Run the sample CLI based chat-bot to ensure Divyam routes the chat completions successfully to the target model:

```bash
divyam chat -e $DIVYAM_ENDPOINT -t $DIVYAM_SA_API_KEY --model-name gpt-4.1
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