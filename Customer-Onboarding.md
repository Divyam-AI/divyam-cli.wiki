## Table of Contents

- [Overview](#overview)
- [Initialize Divyam](#initialize-divyam)
- [Basic Verification](#basic-verification)
- [Change admin password](#change-admin-password)
- [Create your org](Create-Org)
- [Create a service account](Create-Service-Account)
- [Add model information](Create-Model-Info)
- [Verify chat completions](#verify-chat-completions)

---

## Overview

Setting up Divyam using the CLI — covering admin initialization, org and service account creation, model provider configuration, and chat completions verification.

---

##On Prem Deployment

###Azure


## Initialize Divyam

Post successful installation the following will be created by default:

- `org_admins` — a default organization with default admin user
- `admin@dashboard.divyam.ai` — an overall system admin user, with default password `Divyam#2025`, having privileges to create other Divyam entities, like users and service accounts.

---

## Basic Verification

This step verifies that the following basic Divyam services are configured, up and reachable:

- **the API endpoint** — provides the admin and the model APIs
- **the core database** — stores Divyam configuration and Divyam entities

Get the Divyam API endpoint, which should be the DNS name configured or the Azure application gateway IP address in the deployment above.

For ease of use, create environment variables:

```bash
# E.g https://divyam.acme.org
export DIVYAM_ENDPOINT=<endpoint above>
export DIVYAM_ADMIN_USER=admin@dashboard.divyam.ai
export DIVYAM_ADMIN_PASSWD="Divyam#2025"
```

List the orgs and users:

```bash
divyam org ls -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD
```

This should show output similar to the following:

```
┌──┬──────────┬────────┐
│Id│Name      │Security│
│  │          │Policy  │
├──┼──────────┼────────┤
│1 │org_admins│        │
└──┴──────────┴────────┘
```

---

## Change admin password

```bash
divyam user update -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD \
  --email $DIVYAM_ADMIN_USER --user-password
```

This will prompt you for a new password which you should provide.

Update the environment with the new password for further use:

```bash
export DIVYAM_ADMIN_PASSWD=<new password>
```

---

## Create your org

> See [Create an Organization](Create-Org) for the full guide.

---

## Create a service account

> See [Create a Service Account](Create-Service-Account) for the full guide.

---

## Add model information

> See [Manage Model Info](Manage-Model-Info) for the full guide.

---

## Verify chat completions

At this point you are ready to use and test the Divyam chat completions API.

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