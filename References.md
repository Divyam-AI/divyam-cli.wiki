## Table of Contents

- [`org` — Organizations](#org--organizations)
- [`sa` — Service Accounts](#sa--service-accounts)
- [`user` — Users](#user--users)
- [`model-info` — Model Provider Registration](#model-info--model-provider-registration)
- [`selector` — Model Selectors](#selector--model-selectors)
- [`eval` — Evaluations](#eval--evaluations)
- [`chat` — Interactive Chatbot](#chat--interactive-chatbot)
- [`debug chat` — Raw API Debugging](#debug-chat--raw-api-debugging)
- [`version`](#version)

---

## `org` — Organizations

Manage top-level organizations. Orgs contain service accounts and users.

| Verb | What it does |
|------|-------------|
| `ls` | List all orgs you have access to |
| `create` | Create a new org |
| `get` | Get details of a specific org |
| `update` | Rename an org or update its security policy |

```bash
# List
divyam org ls

# Create
divyam org create --name "My Org"

# Get
divyam org get --id $DIVYAM_ORG_ID

# Update
divyam org update --id $DIVYAM_ORG_ID --name "New Name"
```

---

## `sa` — Service Accounts

Service accounts are the operational identities for your applications. Each has its own API token, model config, and routing selectors.

| Verb | What it does |
|------|-------------|
| `ls` | List service accounts in an org |
| `create` | Create a new service account |
| `get` | Get details of a specific SA |
| `update` | Update name, goal, or regenerate the API token |

```bash
# List
divyam sa ls -o $DIVYAM_ORG_ID

# Create (defaults: HIGH_QUALITY, API_KEYS_SAVED)
divyam sa create -o $DIVYAM_ORG_ID --name "prod-sa"

# Create with cost optimization
divyam sa create -o $DIVYAM_ORG_ID --name "cost-sa" --optimization-goal COST_EFFICIENT

# Get
divyam sa get --id $DIVYAM_SA_ID

# Update name
divyam sa update --id $DIVYAM_SA_ID --name "renamed-sa"
```

**Key options for `sa create`:**

| Flag | Values | Default | Description |
|------|--------|---------|-------------|
| `--optimization-goal` | `HIGH_QUALITY` \| `COST_EFFICIENT` | `HIGH_QUALITY` | Routing optimization objective |
| `--auth-mode` | `API_KEYS_SAVED` \| `BEARER_TOKEN_HEADER` | `API_KEYS_SAVED` | How provider API keys are passed |
| `--is-admin` | `true` \| `false` | `false` | Grant admin privileges |
| `--is-org-admin` | `true` \| `false` | `false` | Grant org-admin privileges |
| `--traffic-allocation-config` | JSON string | `{"control":10.0,"selector_disabled":90.0}` | Traffic split config |

---

## `user` — Users

Manage human users within an organization.

| Verb | What it does |
|------|-------------|
| `ls` | List users in an org |
| `create` | Create a new user |
| `get` | Get details of a specific user |
| `update` | Update user details |

```bash
# List
divyam user ls -o $DIVYAM_ORG_ID

# Create (password prompted interactively)
divyam user create \
  -o $DIVYAM_ORG_ID \
  --name "Jane Doe" \
  --email jane@mycompany.com \
  --user-password

# Create admin user
divyam user create \
  -o $DIVYAM_ORG_ID \
  --name "Admin User" \
  --email admin@mycompany.com \
  --user-password \
  --is-org-admin true

# Get
divyam user get --id <user-id>
```

---

## `model-info` — Model Provider Registration

Connect AI provider APIs to a service account. Each entry represents one provider's API key and the models you want to expose through it.

| Verb | What it does |
|------|-------------|
| `ls` | List registered model providers |
| `create` | Register a new provider + models |
| `get` | Get details of a specific model-info entry |
| `update` | Update provider config |
| `delete` | Remove a model-info entry |

```bash
# List
divyam model-info ls -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID

# Register OpenAI models (API key prompted)
divyam model-info create \
  -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID \
  --provider-name "openai" \
  --provider-api-key \
  --provider-base-url "https://api.openai.com/v1" \
  --model-names "gpt-4o,gpt-4o-mini"

# Register Google models
divyam model-info create \
  -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID \
  --provider-name "google" \
  --provider-api-key \
  --provider-base-url "https://generativelanguage.googleapis.com/v1beta" \
  --model-names "gemini-2.0-flash"

# Delete
divyam model-info delete --id <model-info-id>
```

**Key options for `model-info create`:**

| Flag | Example | Notes |
|------|---------|-------|
| `--provider-name` | `openai` `google` `anthropic` `azure_openai` | Must match built-in pricing key |
| `--provider-api-key` | _(prompted)_ | Always interactive — never logged |
| `--provider-base-url` | `https://api.openai.com/v1` | Provider's API base URL |
| `--model-names` | `gpt-4o,gpt-4o-mini` | Comma-separated list |
| `--model-names` (aliased) | `my-gpt4:gpt-4o` | `alias:base_model_name` — expose a model under a custom name |
| `--api-type` | `COMPLETIONS` \| `RESPONSES` | Defaults to `COMPLETIONS` |
| `--model-pricing-yaml` | `pricing.yaml` | For models not in built-in pricing list |
| `--supported-modalities` | `text,image` | Defaults to `text` |

---

## `selector` — Model Selectors

Selectors define intelligent routing logic between candidate models. A selector starts `INACTIVE`, is tuned, then promoted to `PROD`.

| Verb | What it does |
|------|-------------|
| `ls` | List selectors |
| `create` | Create a new selector |
| `update` | Rename, change state, or tune lambda weights |
| `delete` | Delete a selector |
| `clone` | Clone an existing selector |

```bash
# List all
divyam selector ls -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID

# List by state
divyam selector ls -o $DIVYAM_ORG_ID --states PROD
divyam selector ls -o $DIVYAM_ORG_ID --states PROD,INACTIVE

# Create
divyam selector create \
  -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID \
  --name "my-selector" \
  -m "openai:gpt-4o,openai:gpt-4o-mini"

# Create with config file
divyam selector create \
  -o $DIVYAM_ORG_ID -s $DIVYAM_SA_ID \
  --name "configured-selector" \
  -m "openai:gpt-4o,openai:gpt-4o-mini" \
  -c selector-config.yaml

# Promote to production
divyam selector update --id $DIVYAM_SELECTOR --to-prod

# Retire (set to INACTIVE)
divyam selector update --id $DIVYAM_SELECTOR --retire

# Tune routing weights — single lambda (same for quality + cost)
divyam selector update --id $DIVYAM_SELECTOR --lambda 0.5

# Tune routing weights — separate lambdas
divyam selector update --id $DIVYAM_SELECTOR \
  --high-quality-lambda 0.3 \
  --cost-savings-lambda 0.7

# Clone
divyam selector clone --id $DIVYAM_SELECTOR

# Delete
divyam selector delete --id $DIVYAM_SELECTOR
```

**Selector states:**
```
INACTIVE  →  (tuning & testing)  →  PROD
    ↑                                  │
    └──────────── --retire ─────────────┘
```

**Lambda tuning — choose one form, not both:**
```bash
# Form 1: one value applies to both dimensions
--lambda 0.5

# Form 2: control quality vs cost independently (both flags required together)
--high-quality-lambda 0.3 --cost-savings-lambda 0.7
```

---

## `eval` — Evaluations

Evaluations define custom scoring logic that selectors use to learn routing preferences.

| Verb | What it does |
|------|-------------|
| `ls` | List evaluations |
| `create` | Register a new evaluation class |
| `get` | Get details of a specific eval |
| `update` | Update eval config or state |

```bash
# List
divyam eval ls -s $DIVYAM_SA_ID

# Create
divyam eval create \
  -s $DIVYAM_SA_ID \
  --name "quality-scorer" \
  --granularity GLOBAL \
  --class-name "com.mycompany.QualityEvaluator" \
  --state ACTIVE

# Create with init config
divyam eval create \
  -s $DIVYAM_SA_ID \
  --name "custom-scorer" \
  --granularity REQUEST_LEVEL \
  --class-name "com.mycompany.CustomEval" \
  --class-init-config '{"threshold": 0.8, "metric": "bleu"}' \
  --state ACTIVE

# Get
divyam eval get --id <eval-id>

# Deactivate
divyam eval update --id <eval-id> --state INACTIVE
```

**Key options:**

| Flag | Values | Description |
|------|--------|-------------|
| `--granularity` | `GLOBAL` \| `REQUEST_LEVEL` | Scope of evaluation |
| `--state` | `ACTIVE` \| `INACTIVE` | Whether the eval is in use |
| `--class-name` | FQCN | Fully-qualified Java/Kotlin class name of your evaluator |
| `--class-init-config` | JSON object | Initialization config passed to your evaluator class |

---

## `chat` — Interactive Chatbot

Start an interactive chat session with any registered model. The CLI shows a spinner while waiting and displays latency on request.

```bash
# Basic chat
divyam chat --model-name "gpt-4o"

# With streaming + latency display
divyam chat --model-name "gpt-4o" --stream --latency

# With debug output (shows HTTP details before the response)
divyam chat --model-name "gpt-4o" --debug --format JSON

# With custom HTTP headers
divyam chat --model-name "gpt-4o" \
  -H "X-Trace-Id: my-trace-123" \
  -H "X-Custom: value"

# Using the Responses API instead of Completions
divyam chat --model-name "gpt-4o" --api-type RESPONSES
```

**All chat options:**

| Flag | Default | Description |
|------|---------|-------------|
| `--model-name` | _(required)_ | The model to use |
| `--stream` | `false` | Stream the response token by token |
| `--latency` | `false` | Print response time after each reply |
| `--debug` | `false` | Print HTTP response headers and full body |
| `--api-type` | `COMPLETIONS` | `COMPLETIONS` or `RESPONSES` |
| `-H` / `--header` | — | Custom header, format `"Name: Value"` — repeatable |

**Session controls:** type `exit` or `bye` to end the session.

---

## `debug chat` — Raw API Debugging

Send a raw JSON (or YAML) payload to the chat API and inspect the full HTTP response — status code, headers, and body.

```bash
# Basic debug call
echo '{"model":"gpt-4o","messages":[{"role":"user","content":"hello"}]}' \
  | divyam debug chat

# With latency and JSON output
echo '{"model":"gpt-4o","messages":[{"role":"user","content":"hello"}]}' \
  | divyam debug chat --latency --format JSON

# Using Responses API
echo '{"model":"gpt-4o","input":[...]}' \
  | divyam debug chat --api-type RESPONSES

# From a file
cat my-request.json | divyam debug chat --format YAML
```

**Example output:**
```yaml
statusCode: 200
headers:
  content-type: ["application/json"]
  x-request-id: ["req-abc-123"]
body:
  id: chatcmpl-xyz
  choices:
    - message:
        role: assistant
        content: Hello! How can I help you?
Latency: Took 980 ms
```

---

## `version`

```bash
divyam version
```

Prints the CLI version, git commit, and build timestamp.
