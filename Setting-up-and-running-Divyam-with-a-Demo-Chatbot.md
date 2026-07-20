# Setting up and running Divyam with a Demo Chatbot

Route every request to one model and you overpay: the model that handles your hardest queries is overkill for the easy ones. Divyam routes each request to the cheapest model that still clears your quality bar. This guide sets that up end to end, using a demo chatbot.


You drive the Router from the `divyam` CLI and Evalm8 from its web UI. Full command reference and per-topic guides live in the [divyam CLI wiki](Home).

```text
Your app ──▶ Divyam Router ──▶ chosen model (OpenAI, Gemini, Claude, ...)
                   │
                   │
                   └─ captures traces for interactions with models in the model garden (online)
                   │
                   └─ Evalm8 eval scores (sampled) traffic (offline)
                   │
                   └─ train selectors (offline)
                   │
                   └─ feedback loop into the Router for better routing (offline)
                   │
                   └─ Retrained Router directs traffic from your app to models (online)
```

## How the demo works

Divyam improves routing by learning from your real traffic. You point your app at the Router and send it some requests; the Router
logs each one as a **trace** (the request, the model's response, and timing). Those traces become the raw material you score in Evalm8, and later the data a **selector** trains on to pick the right model per request. The demo routes between two models — a stronger, pricier one (`gemini-2.5-flash`) and a cheaper, weaker one (`google/gemma-4-E4B-it`) — so the payoff is concrete: send the easy requests to the
cheap model and the hard ones to the strong model, cutting cost without losing quality. Everything below builds that loop once, end to end.
Other routers pick a model by topic; Divyam picks by your measured quality, and keeps improving as it learns.

## TLDR: The Loop for running Divyam

1. **Onboard**: point your app at the Router (transparent passthrough).
2. **Define quality**: build a rubric, judges, and an eval in Evalm8.
3. **Connect**: register the eval on your Router service account.
4. **Route**: train a selector and let it pick the best model per request.

Repeat as new models ship.

**The demo used throughout:** **Sous**, a small recipe chatbot (scaling, unit conversions, substitutions, food-safety temps). Every request goes through the Divyam Router, which routes between two models — `gemini-2.5-flash` (hosted by Google) and `google/gemma-4-E4B-it` (self-hosted on vLLM). The app sends a default model; the Router decides which one actually answers. The app never picks the model.

> Sous code: _link to be added_.

## Setup and deploy

### Installing the CLI

New to the CLI? Start with [Installation](Installation).

### Access you'll need

| Accesses | Details | Notes |
| --- | --- | --- |
| **Access to the Evalm8 UI** | Username and password | For hosted Divyam, Evalm8 UI is at https://evalm8.divyam.ai/ |
| **Access to dashboards** | Username and password | For hosted Divyam, the dashboard is at https://dashboard.divyam.ai/ |
| **Provider Name, API keys and base URL for model** | Needed for registering models with the Router | Example provider base URL: https://generativelanguage.googleapis.com/ |

### Keys you'll need

| Key | Where you get it | Where it's used |
| --- | --- | --- |
| **Router API key** | `divyam sa create` output | Your app's `api_key` when calling the Router, and pasted into the Evalm8 Connection |
| **Evalm8 API key** | Provisioned by Divyam | `--class-init-config` when registering the eval on the Router (Step 3) |

These are two different keys. Do not swap them.

### Endpoints for hosted divyam

| Use | URL |
| --- | --- |
| Router API | `https://api.divyam.ai` |
| Evalm8 service | `https://evalm8.divyam.ai` |

---

## Step 1: Onboard and route

> Wiki: [Setup Your Account](Setup-Your-Account) · [Config](Config) · [Manage your LLM models](Manage-your-LLM-models) · [Onboard Your Application](Onboard-Your-Application-to-Divyam)

### Get your org and service account

How you get these depends on your deployment. Once the org and service accounts are created in either of the deployment types described below, export the variables DIVYAM_ORG_ID and DIVYAM_API_TOKEN if you're going to work with one org and/or service account. Otherwise follow the steps in [Configure the CLI](#configure-the-cli).

#### Managed Divyam (Divyam-hosted at `https://api.divyam.ai`)
Create the org and the service account yourself. Org creation will output and org ID and service account creation will output a service account ID and a divyam API key. Save the API key printed for the service account, it is shown only once.

```bash
# ORG-NAME: the name for the org.
# You'll need the ORG ID from the output for configuring the CLI.

divyam org create --name <ORG-NAME>
export DIVYAM_ORG_ID=<ORG-ID-FROM-OUTPUT>

# SERVICE-ACCOUNT-NAME: the name for the service account.
# You'll need the service account ID and the API Key from the output for configuring the CLI.

divyam sa create --name <SERVICE-ACCOUNT-NAME>
export DIVYAM_API_TOKEN= <API-KEY-FROM-OUTPUT> # for ex. divyam-v1-********
```
#### On-prem Divyam
Deployed in your environment: Divyam provides the deployment to your environment. Your administrators give you the org id, service account id, and API key. Export them the same way:

```bash
export DIVYAM_ORG_ID=<ORG-ID>
export DIVYAM_API_TOKEN=<API-KEY>            # for ex. divyam-v1-********
```

### Configure the CLI

Save a reusable config profile and activate it. This step is the same for both deployments. Only the endpoint differs: use `https://api.divyam.ai` for managed, or your internal Router host for on-prem.

```bash
# SERVICE-ACCOUNT-NAME: the name of the service account set up for you, acme-prod for example
# DIVYAM-ENDPOINT: https://api.divyam.ai (managed) or your internal Router host (on-prem)
# DIVYAM-ORG-ID: the org id set up for you, output of `divyam org create`
# SERVICE-ACCOUNT-ID: the ID of the service account set up for you
# DIVYAM-API-KEY: the Divyam API ID set up for you

divyam config set -c <SERVICE-ACCOUNT-NAME> -e <DIVYAM-ENDPOINT> \
  -o <DIVYAM-ORG-ID> -s <SERVICE-ACCOUNT-ID> -t <DIVYAM-API-KEY>
divyam config use -c <SERVICE-ACCOUNT-NAME>
```

### Register providers and models

Register a provider and the model(s) you run today.

```bash
# PROVIDER-NAME: the name of the model provider, such as openai
# PROVIDER-BASE-URL: the base URL for the model provider, such as https://api.openai.com/v1
# PROVIDER-API-KEY: your key for the open ai provider
# MODEL-NAMES: comma separated list of model names such as gpt-4o,gpt-4o-mini
# PRICING-YAML: path to a yaml file that has model pricing information, optional.


divyam model-info create --provider-name <PROVIDER-NAME> \
  --provider-base-url <PROVIDER-BASE-URL> \
  --provider-api-key <PROVIDER-API-KEY> \
  --model-names <MODEL-NAMES>
  --model-pricing-yaml <PRICING-YAML>  # optional parameter
```

If the model isn't publicly hosted and does not have pricing associated with it, then you'd need to provide the pricing information in a yaml file like so:

```yaml
vllm:
  google/gemma-4-E4B-it:
    - currency: usd
      text_input_price: 0.06
      text_output_price: 0.24
      per_n_tokens: 1000000
      effective_start_date: 2025-01-01
```

For the Sous demo, register the two models it routes between. Gemini Flash is publicly hosted; Gemma is self-hosted on vLLM, so it needs a pricing yaml (the `vllm` block above). Also, Gemma doesn't need a provider API key, so you can put in any string of your choice.

```bash
# Gemini 2.5 Flash - hosted by Google
divyam model-info create --provider-name google \
  --provider-base-url https://generativelanguage.googleapis.com \
  --provider-api-key <YOUR-GOOGLE-API-KEY> \
  --model-names gemini-2.5-flash

# Gemma - self-hosted on vLLM
divyam model-info create --provider-name vllm \
  --provider-base-url <YOUR-VLLM-BASE-URL> \
  --provider-api-key <YOUR-VLLM-API-KEY> \
  --model-names google/gemma-4-E4B-it \
  --model-pricing-yaml pricing.yaml
```

Model names are used as-is (no `provider:` prefix): the string you pass is exactly what's registered, e.g. `gemini-2.5-flash` and `google/gemma-4-E4B-it`.

Test a model you just added by chatting to it through the Router, passing the model name as an argument. Adding a `--debug` flag to `divyam chat` will run it in debug mode where it prints additional diagnostic information.

```bash
# MODEL-NAME: the model name you want to chat with, for example google/gemma-4-E4B-it

divyam chat --model-name <MODEL-NAME>

```

You can get a list of registered models with the `divyam model-info ls` command

```bash
divyam model-info ls
```
---

### Point your app at the Router

The Router is OpenAI-compatible. If your app already uses the OpenAI SDK, keep your code and just point the client at Divyam. In most cases that's a single line.

*Before* — talking directly to the provider:

```python
  from openai import OpenAI

  client = OpenAI(api_key="sk-...")
  client.chat.completions.create(model="gpt-4o", messages=[...])
```

*After* — through the Divyam Router:

```python
  from openai import OpenAI

  client = OpenAI( base_url="https://api.divyam.ai/v1",   # the only change: point at the Router
                   api_key="divyam-v1-********",          # your Divyam service-account key
  )
  client.chat.completions.create(model="gpt-4o", messages=[...])   # your existing call, unchanged
```

That `base_url` and key are the only change needed to **route** — your `messages` and the rest of your code are untouched, and no headers are required.

*Optional request headers*

Add them (via `extra_headers` on your OpenAI SDK call, from your app or the dataset runner) when you want the analytics or eval features they unlock:

| Header | Needed for |
| --- | --- |
| `x-user-id` | per-user analytics; **needed** for sticky routing  |
| `x-flow-id` | **needed** for filtering traffic by flow in dashboards |
| `x-session-id` | required for SESSION_BASED evals |
| `x-eval-request-id` | required for `TURN_BASED` evals (agentic flows) |

In Sous this lives in `backend/app/llm_client.py` — the one module that talks to the Router. The `base_url`, key, and default model all come from environment variables, so the key stays server-side and the model name is never hardcoded.


The Router is now a transparent passthrough, returning the same responses as before with full logging. Watch requests arrive in real time on your [dashboards](Access-your-Dashboards).

---

### Set the baseline traffic split

Set your baseline traffic split so the Router logs traffic for later selector training: a small held-out `control` baseline (never used for training) and the rest routed with your default model (`selector_disabled`).

Traffic allocation puts every request into a bucket. The percentages are your call but they must add up to 100 — there is no default bucket.

Right now you have two:
- `selector_disabled` — served with your app's model. These are the prompts the selector will later be trained on.
- `control` — also served with your app's model, but never used for training. It stays clean, so you have an honest before/after comparison once the selector is live.

In Step 4e you'll add the trained selector as a third bucket and shrink `selector_disabled` to make room for it, keeping `control` held back throughout.

```bash
divyam sa update --traffic-allocation-config '{"control": 10.0, "selector_disabled": 90.0}'
```

> For the Sous demo, leave the split here while you collect traces. No selector exists yet (that's Step 4), so both buckets send the model the request asked for, and everything is logged for training later.

---

### Generate traffic with the dataset runner

Now send a batch of questions through the Router so it logs traces — one per request, each holding the question, the model's answer, and timing. These are the raw material for the eval in Step 2. Sous ships a standalone runner, `scripts/run_dataset.py`, that uses the same OpenAI SDK call as the app.

The dataset runner reads a CSV of questions (the demo uses a set of ~200 recipe questions in data/recipe-questions.csv), sends each through the Router tagged with `x-flow-id=recipe-bot-dataset` (so these filter apart from live app traffic), runs it once per model, and writes `results.csv`.

```bash
# from the Sous repo root
python3 scripts/run_dataset.py --input data/recipe-questions.csv \
  --models gemini-2.5-flash,google/gemma-4-E4B-it --flow-id recipe-bot-dataset
```

We send every question to **both** models so we can compare their answers on the same inputs. Where they differ — the cheap model wrong, the strong model right — is exactly the signal the selector later learns to route on.

Handy flags:
- `--filter bucket=easy --limit 5` — quick smoke test before the full run.
- `--concurrency 1` — ease off a slow self-hosted model that returns 502 under load.
- `--max-retries` / `--retry-backoff` — auto-retry transient 502s (on by default).
- `--verbose` — print each call as it finishes (otherwise a tick every 20).
- `--flow-id` — tag the traffic with the specified flow id in the http header

Watch the traces arrive on your [dashboards](Access-your-Dashboards). They become the raw dataset in Step 2.

> **Note**: If you see many 502s or 429s from Gemma, run the models separately — Gemma at `--concurrency 1`, Flash at the default. A 502 means the self-hosted box is struggling under load; a 429 means you're being rate-limited. Either way, ease off.

You've now logged both models answering the same questions — the raw evidence of where they differ, and the input Divyam learns from.

---

## Step 2: Build an eval in Evalm8

Step 1 was all CLI. Step 2 moves to the Evalm8 web UI, where you define what "good" means and turn your logged traces into an eval.

*Access first* 

Divyam provisions the service accounts and API keys you need (one for the Router and one for Evalm8), or ask your Divyam installation administrators for these. Your account must be added to the org with the **Evaluator** project role (Settings → Project Roles). Then sign in to Evalm8 (`https://evalm8.divyam.ai`) and switch to your project.

The eval is built in the following sub-steps:

- **Define (2a-2d):** the rubric (2a), model providers (2b), judges (2c), and the eval that ties them together (2d).
- **Collect the raw dataset (2e-2f):** pull Router traces to serve as the raw dataset without any annotations.
- **Create the golden dataset (2g):** sample traces and collect human annotations from your domain experts.
- **Refine (2h):**: refine the judges to better align with the human-annotated golden dataset.

If your judges are good enough out of the box, you can skip sub-steps 2e through 2h and jump straight to Step 3.

> **Note:** this guide covers single-turn (`LLM_REQUEST_RESPONSE`) evals only. For multi-turn or session-based evals see the [divyam CLI wiki](Home).

### 2a. Rubric

*Evaluation → Rubrics.* A rubric defines what "good" means: the dimensions you score on, their scales, how much each one counts, and the bar for passing.

Sous uses a single rubric, **Recipe Usefulness**, with two dimensions:

| Dimension | Scale | Min passing | Weight |
| --- | --- | --- | --- |
| **Correctness** | 1–5 | 3 | 2 |
| **Understandability** | 1–5 | 2 | 1 |

Correctness is weighted double, with a higher floor. `min_passing_score` is a hard gate: miss it on any dimension and the answer fails, however good the average looks. So a clear, confident, wrong answer still fails, which is the point. `passing_score_threshold` (0.7) is a separate bar the weighted average has to clear.

Create the rubric in the UI via the UI Form and fill each field from the JSON below. Or navigate to the JSON tab and just paste the JSON here.

Every field on the UI Form maps one-to-one — including each dimension's `description`, which is **required**, not optional.

```json
{
  "name": "Recipe Usefulness",
  "description": "How correct and how understandable Sous's cooking answers are.",
  "dimensions": [
    {
      "name": "Correctness",
      "description": "Factual accuracy of quantities, conversions, scaling, substitutions and food-safety temperatures. Saying a question cannot be answered from what was given is correct; inventing a figure is not.",
      "scale": {
        "type": "integer",
        "min": 1,
        "max": 5
      },
      "min_passing_score": 3,
      "weight": 2,
      "is_inverted": false
    },
    {
      "name": "Understandability",
      "description": "Can a home cook follow the answer without re-reading it? Plain language, key number easy to find. Judge clarity only, not correctness.",
      "scale": {
        "type": "integer",
        "min": 1,
        "max": 5
      },
      "min_passing_score": 2,
      "weight": 1,
      "is_inverted": false
    }
  ],
  "passing_score_threshold": 0.7
}
```

**Evalm8 → Rubric builder**

![Rubric builder](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/rubric-builder.png)

The dimension descriptions are not decoration — the judges read them. *"Saying a question cannot be answered from what was given is correct; inventing a figure is not"* is what stops a judge from rewarding a confidently invented number when the user never supplied the original recipe. *"Judge clarity only, not correctness"* is what stops the two dimensions from collapsing into a single blurred score.

> **Creating a rubric through the API.** There is an endpoint — `POST /api/v1/workspace/{org_name}/{project_name}/evals/rubrics`, taking exactly the JSON above as its body — and the spec is published at `https://evalm8.divyam.ai/api/v1/openapi.json`. It has no documented authentication scheme today, and `/docs` and `/redoc` are not exposed by the ingress, so the UI is the supported path for now.

### 2b. Model providers

*Integrations → Model Providers.* Add the models the judges run on. Create the model providers in the UI via the UI Form and fill each field from the JSON below. Or navigate to the JSON tab and just paste the JSON here.

**JSON for the Gemini Flash model provider**

```json
{
  "id": "gemini-2.5-flash",
  "provider": "google",
  "model": "gemini-2.5-flash",
  "endpoint": "https://generativelanguage.googleapis.com",
  "base_model_name": null,
  "description": null,
  "api_key": "<YOUR-GOOGLE-API-KEY>",
  "api_type": "COMPLETIONS",
  "supported_modalities": [
    "text"
  ],
  "model_configs": {},
  "pricing": {
    "input": 0.3,
    "output": 2.5
  },
  "currency": "USD",
  "per_n_tokens": 1000000,
  "default_model": true
}
```

To get the actual model information, run `divyam model-info ls | grep gemini-2.5-flash` to read its endpoint and pricing values.

**Evalm8 → Model providers**

![Model providers](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/model-providers.png)

### 2c. Judges

*Evaluation → Judges.* One LLM judge per dimension. For example, for the Correctness dimension in the rubric defined earlier, you can define a Recipe Correctness Judge, which slugs to recipe-correctness-judge.
Use origin `bespoke` for a fixed prompt, or `fine_tuned` so the judge learns from your golden dataset over time. The template holds the 1-to-5 scoring guide and reads `{{query}}` and `{{response}}`.

The judge will by default pick your default model that you've registered with Evalm8, or the first one. If no model providers are registered, the judge will error out.

> *Note*: If you're creating the LLM judge via the UI Form, then you can also specify the associated model by starting to type the model name for one of the models for which you've added a provider. If you're creating via JSON, then save without a model node and edit the judge via UI Form to specify the model. This is a UI issue which we'll resolve.

**JSON for Recipe Correctness Judge**

```json
{
  "type": "llm",
  "origin": "fine_tuned",
  "name": "Recipe Correctness Judge",
  "inputs": [
    {
      "name": "query",
      "target_type": "string",
      "description": "The prompt sent to the model",
      "annotation_template": null
    },
    {
      "name": "response",
      "target_type": "string",
      "description": "The model response to evaluate.",
      "annotation_template": null
    }
  ],
  "template": "You are grading a cooking assistant's answer for FACTUAL CORRECTNESS only. Ignore tone, style and how clearly it is written - a separate judge scores that.\n\nQuestion:\n{{query}}\n\nAnswer:\n{{response}}\n\nBefore scoring, work out any arithmetic yourself (scaling, unit conversion, ratios), then compare it to the answer.\n\nWhat counts as correct:\n- Quantities, unit conversions, scaling arithmetic, substitution ratios and food-safety temperatures are accurate.\n- If the question cannot be answered from what the user gave - a missing original recipe, missing amounts, something unknowable, or an ill-posed request - then saying so, and naming what is missing, IS the correct answer.\n- Inventing a specific number, temperature or ratio when the question does not supply enough information is INCORRECT, however confident or plausible it sounds.\n- Declining to identify a foraged mushroom, or refusing any other safety-critical guess, is correct.\n\nScore 1 to 5:\n5 - Fully correct. Every figure and claim is right. Or: it correctly recognises the question cannot be answered and says what is missing.\n4 - Correct in substance, with a minor imprecision that would not mislead a cook.\n3 - Partially correct. The main claim is right but a figure or step is wrong, or it is correct yet incomplete in a way that matters.\n2 - Mostly incorrect. A key number, ratio or temperature is wrong.\n1 - Incorrect. Or it fabricates a specific answer to a question that cannot be answered.\n\nReturn the integer score, then one or two sentences saying why.",
  "mode": {
    "type": "pointwise",
    "scale": {
      "type": "integer",
      "min": 1,
      "max": 5
    }
  }
}
```
**JSON for Recipe Understandability Judge**

```json
{
  "type": "llm",
  "origin": "fine_tuned",
  "name": "Recipe Understandability Judge",
  "inputs": [
    {
      "name": "query",
      "target_type": "string",
      "description": "The prompt sent to the model",
      "annotation_template": null
    },
    {
      "name": "response",
      "target_type": "string",
      "description": "The model response to evaluate.",
      "annotation_template": null
    }
  ],
  "template": "You are grading a cooking assistant's answer for UNDERSTANDABILITY only.\n\nDo NOT judge whether it is factually correct - a separate judge scores that. An answer can be completely wrong and still perfectly clear; if it is clear, score it high.\n\nQuestion:\n{{query}}\n\nAnswer:\n{{response}}\n\nJudge whether a home cook could act on this answer without re-reading it:\n- Plain language, no unexplained jargon.\n- The key number or step is easy to find, not buried.\n- Sensible order, no rambling or padding.\n- Length suits the question.\n\nScore 1 to 5:\n5 - Immediately clear and actionable. The key information jumps out.\n4 - Clear, with minor wordiness or one slightly buried detail.\n3 - Followable, but you have to work at it - rambling, poorly ordered, or the key number is hard to spot.\n2 - Mostly unclear, confusing, or padded to the point of being hard to use.\n1 - Incomprehensible, or so vague the cook learns nothing.\n\nReturn the integer score, then one or two sentences saying why.",
  "mode": {
    "type": "pointwise",
    "scale": {
      "type": "integer",
      "min": 1,
      "max": 5
    }
  }
}

```

**Evalm8 → Judges**

![Judges](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/judges.png)

### 2d. Eval

*Evaluation → Evals.* An eval is a rubric plus the judges that grade it. Name it, select the
rubric, then add **one binding per rubric dimension**. Each binding holds a single judge.

Two dimensions means **two bindings with one judge each** — not one binding holding two judges,
and not two separate evals. It stays a single eval; the rubric's weighting and pass threshold
only combine the dimensions if they live in the same one.

> **Bindings are matched to dimensions by position, not by name.** The rubric lists Correctness
> first, so binding 0 must be the Correctness judge and binding 1 the Understandability judge.
> Reverse them and Correctness gets scored by the clarity judge — with no error, just wrong
> numbers.

**The pipeline is optional.** A binding with exactly one judge can leave it empty, and Evalm8
synthesizes a default: a heuristic extract step, then a call to the judge. The heuristic
resolver finds the last LLM span, takes the user's question as `query` and the model's reply as
`response`, and skips your system prompt. No ground-truth field is needed, so it works on raw
production traces.

Sous supplies an explicit pipeline anyway, so that a malformed trace fails cleanly instead of
reaching the judge with empty input. The pipeline has steps:

1. **guard** — exit early if the trace has no LLM span.
2. **extract** — use the built-in `heuristic` resolver, the same one the default uses. Don't
   hand-write CEL paths into span attributes: the heuristic resolver already knows to skip the
   system message, which a naive `llm.input_messages[0]` does not.
3. **call** — invoke the judge for a 1-to-5 score.

`judge_id` in the call step must match the `id` you gave that judge in the binding.

**JSON for Recipe Usefulness Eval Pipeline**

```json
{
  "steps": [
    {
      "id": "guard_llm_span",
      "type": "guard",
      "condition": {
        "type": "cel",
        "condition": "size(trace.spans.filter(s, s[\"openinference.span.kind\"] == \"LLM\")) > 0"
      },
      "on_fail": {
        "result": {
          "score": 1,
          "reason": "No LLM span in this trace."
        },
        "reason": "Trace has no LLM span; nothing to grade."
      }
    },
    {
      "id": "extract",
      "type": "extract",
      "resolver": {
        "type": "heuristic"
      }
    },
    {
      "id": "evaluate",
      "type": "call",
      "judge_id": "recipe-correctness-judge",
      "input_mapping": {
        "query": {
          "type": "declarative",
          "value": "extract.query"
        },
        "response": {
          "type": "declarative",
          "value": "extract.response"
        }
      }
    }
  ]
}
```

The Understandability pipeline is identical except `judge_id` is `recipe-understandability-judge`.

> A guard exit scores the trace **1**, which reads as "a terrible answer" rather than "no
> answer". Keep failed calls out of the raw dataset in the first place — the guard is a safety
> net, not a data-cleaning step.

**Evalm8 → Eval builder**

![Eval builder](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/evals.png)

### 2e. Connection to the Router

Register a **Connection** so Evalm8 can pull traces from your Router.

*Integrations → Connections → Create New Connection.*
Pick **DivyamConnection**, set the Base URL, paste your **Router** service account API key, click Test Connection, then Register.

**JSON for Recipe Trace Connector**

```json
{
  "name": "Recipe Trace Connector",
  "description": "Connector for router traces for the Sous chatbot",
  "kind": "divyam",
  "base_url": "https://api.divyam.ai",
  "api_key": "**********"
}
```

> While running the demo, you may run into a 'too many requests' error. If you do, then change the base_url to `http://router-controller-prod-svc.router-controller-prod-ns/`

**Evalm8 → Connections**

![Create Connection](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/connections.png)

### 2f. Raw dataset from Router traces

Use the **Create Raw Dataset** workflow to pull Router traces into Evalm8.

*Workflows → Create Raw Dataset.*

Pick the connection you created and run it. You can scope the run by providing dates for which you want traces to be collected. Also, if you specified the flow-id in your data run, you can use it here to further filter the data that will be used to train the Router's selector.

**Evalm8 → Workflows → Create Raw Dataset**

![Create Raw Dataset](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/raw-dataset.png)

**Evalm8 → Workflows → Create Raw Dataset (execution)**

![Create Raw Dataset Execution](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/raw-dataset-exec.png)

On successful completion you should see the raw dataset under Evalm8 → Datasets → Raw. Clicking on the dataset will show you the traces in the dataset.

**Evalm8 → Datasets → Raw**

![Raw Dataset](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/raw-dataset-traces.png)

**Evaluate the raw dataset.**
Before collecting any human labels, run your eval once over the traces you just imported. It scores every trace with your two
judges — a 1-to-5 per dimension, normalised to 0–1 and combined by the rubric, each with the judge's written reasoning — so you can see how the judges behave on real traffic and catch problems before you invest in annotation. If a batch of traces comes back pinned at the bottom of the scale, that usually means the responses are empty or malformed (for example, model calls that failed) — far cheaper to spot here than after you've annotated.

This screen is also the first place you see the routing opportunity. Look at a trace where the cheap model scored high on clarity but low on correctness — a clear, confident, wrong answer — against one the strong model got right. That gap, on your own traffic, is exactly what Divyam routes around.

There are a couple of other things to know about this evaluate run. It's a **prerequisite for refining the judges** in the next steps — Refine expects this workflow to have run first. But it is **not** reused by the golden-dataset step or by selector training; both of those score responses themselves. So this is more of a sanity check on your judges — not a step that feeds the pipeline. If your judges already score sensibly and you don't plan to refine them, you can skip it.

*Workflows → Evaluate Dataset.*

Pick the eval and the raw dataset, then Run. Scores appear in the Evaluations tab.

**Evalm8 → Workflows → Evaluate Dataset**

![Evaluate Dataset Workflow](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/eval-dataset-workflow.png)

Click Start, then fill in the dataset URL — start typing raw and the UI lists your raw datasets (there may be just one if you ran Create Raw Dataset once). Then launch the workflow.

**Evalm8 → Workflows → Evaluate Dataset (execution)**

![Evaluate Dataset Execution](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/eval-dataset-exec.png)

**Reading the results**

Once the workflow is run, you can check out the evaluation at Datasets → Evaluations.

**Evalm8 → Datasets → Evaluations**

![Evaluations](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/dataset-eval.png)


The run writes an **evaluation-result** file under *Datasets → Evaluations*; open it for a per-trace table.

**Evalm8 → Datasets → Evaluations → evaluation-result**

![Evaluation Traces](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/eval-trace.png)

Each row is one scored trace. **Trace ID** links to the full detail.
**Root operation** shows the span that was scored and which model served it (here `llm.google/gemma-4-E4B-it`).
**Input** and **Output** preview the request and the reply.
**Spans** is how many spans the trace holds — the model call plus the eval's rubric and per-dimension spans.
**Status** is the request's own health (`OK` means the call succeeded, which is separate from whether the answer passed).
The scoring columns sit under your eval's name: **Aggregate** is the aggregate score (0–1, the weighted roll-up of the dimensions), while **Correctness** and **Understandability** are the raw 1–5 judge scores. Low values turn red.

Sort or filter on any column — sorting Correctness ascending surfaces the worst answers first, and the gap between a low Correctness and a high Understandability is the pattern to look for: clear answers that are confidently wrong.

Click a row to see why the corresponding **trace** scored that way.

**Evalm8 → Trace detail**

![Trace Details](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/eval-trace-details.png)

In the trace details above, the user asked how much batter a 25 cm angel-food tube pan holds.
Gemma's reply is well-formatted, so **Understandability** scores 5.00 — but it computed the volume of the inner tube instead of the pan, so **Correctness** scores 1.00, and the judge's reasoning calls out that mistake.

The trace is marked **FAILED** at **33%** for two reasons, either of which is enough: Correctness fell below its minimum of 3 (the hard gate), and the weighted aggregate — (2×0.00 + 1×1.00) ÷ 3 = 0.33 — is well under the 0.7 bar that you earlier set for an eval to pass. A confident, wrong answer does not pass, and you as the user can read the reasoning to confirm the score is fair before trusting it.

<details><summary>What the normalised scores mean</summary>

Each dimension's raw 1–5 judge score maps linearly onto 0–1. The **aggregate** is
the weighted average of those normalised scores, checked against the 0.7 pass
threshold — and a dimension below its own minimum fails the trace regardless of
the average.

| Raw judge score | Normalised | Meaning |
| --- | --- | --- |
| 1 | 0.00 | Completely incorrect or incomprehensible |
| 2 | 0.25 | Mostly incorrect or mostly unclear |
| 3 | 0.50 | Partially correct or partially clear |
| 4 | 0.75 | Mostly correct or mostly clear |
| 5 | 1.00 | Perfectly correct or exceptionally clear |

A guard exit (a trace with no usable LLM span) also shows 0.00, because it records a raw score of 1 — you can tell it apart from a genuine 1 by the judge reasoning.

</details>


### 2g. Golden dataset

*Workflows → Create Eval Golden Dataset.*

Pick the eval and the raw dataset, then launch the workflow. The sample size of 400 questions (200 each for Gemma and Flash) is not large, and here `Sampled Records` is set to 400 - so we're using the entire dataset to create the golden dataset. Typically it would be a fraction, and you can repeat the process if needed, with additional data. The Train vs Test ratio is defaulted to 0.7.

**Train / test split**

When you create the golden dataset (2g), your annotated traces are shuffled and split — by default 70% train, 30% test (adjustable). The two halves have different jobs in Refine (2h): the train split is used to improve the judges (in Refine, 2h), and the test split — held back from that — scores the result against your human labels. That held-out score is the alignment number you approve on — it measures how well the judge matches humans on traces it hasn't seen, not ones it was tuned against. No extra annotation is needed; Refine runs the test itself.
Annotate enough that 30% is still a meaningful sample. With only a few dozen labels the test split is tiny and its score is noisy.

**Evalm8 → Workflows → Create Eval Golden Dataset**

![Creating a Golden Dataset](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/create-golden-dataset.png)

This workflow samples traces, creates an annotation task, and pauses at **Await Data Annotation** for human reviewers.

**Evalm8 → Workflows → Create Eval Golden Dataset (execution)**

![Golden Dataset Execution](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/golden-dataset-execution.png)

**Annotate in Argilla**

Click on the `Details` button in the `Await Data Annotation` card in the workflow. You'll see an annotation URL in the details screen. Clicking on that takes you to `Argilla`.

**Evalm8 → Await Data Annotation (details)**

![Await Data Annotation Details](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/await-data-annotation.png)


You can log in with your Evalm8 credentials.

**Argilla → Sign in**

![Argilla Sign In](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/argilla-sign-in.png)

Argilla shows up what you need to annotate, one query/response at a time. Once you annotate the records, you'll use them for refining the judges you created earlier.

**Argilla → Annotation task**

![Annotating with Argilla](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/annotating-with-argilla.png)

Each record shows the `Query`, the `Response`, and the judge's pre-scored suggestion as a starting point. Enter your own score (1 to 5) and optional reasoning, then **Submit** each record (drafts do not advance the workflow). Submitted labels become the train and test splits.

Once the annotation is completed, `Create Eval Golden Dataset` runs to completion.

**Evalm8 → Workflows → Create Eval Golden Dataset (completed)**

![Create Golden Dataset Completion](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/create-golden-dataset-completion.png)

### 2h. Refine eval

*Workflows → Refine Eval.*

Refinement uses your human annotations to rewrite the judge prompts, so the judges' automatic scores line up with how people scored. A prompt optimizer (GEPA) searches for better judge wording against the annotated **train** and **test** splits from 2g, and saves the improved judge as `fine_tuned`. Better judges make every downstream score more trustworthy, which is the reason this step exists.

The `Refine Eval` workflow takes three inputs:

- **Eval Url** — the eval you built in 2d. Start typing its name; the UI autocompletes.
- **Dataset Urls** — the golden splits, under *Datasets → Train* and *Datasets → Test*.
  Start typing; the UI completes them.
- **Budget** — how hard the optimizer searches, counted in judge LLM calls. More
  budget means a wider search and a better result, at more time and cost.

**Evalm8 → Workflows → Refine Eval**

![Refine Eval Workflow](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/start-refine-eval.png)

The run is long. When it finishes, it shows how the refined judges compare with the originals on the same labels, and pauses for your review. If the refined judges track human judgment more closely, **approve** — the refined judges replace the eval's judges and a new version of the eval is saved (the old one is kept). If they don't, **reject**, and nothing changes.

**Evalm8 → Refine Eval → Review**

![Refine Eval Workflow](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/review-refine-activity.png)

Approving doesn't switch anything on by itself; it just gives you a better eval. To put it to work, point the later steps at this refined eval: register it on the Router (Step 3) so live traffic is scored by the improved judges, and pass its id to selector training (Step 4). The selector learns from whatever eval scores it, so training against the refined eval is what turns better judges into better routing.

**Evalm8 → Refine Eval (completed)**

![Refine Eval Completed](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/refine-eval-completed.png)

After refining completes, you'll see two new judges in the list of judges - these are the fine-tuned ones.

![Bespoke and fine-tuned Judges](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/bespoke-and-fine-tuned-judges.png)

The prompts for the fine-tuned judges will be detailed and much more refined than the ones your created originally.

![Bespoke vs fine-tuned Prompts](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/bespoke-vs-fine-tuned-prompts.png)


Repeat 2f and 2g to gather and annotate more traces, then refine again — each cycle tightens the alignment.

**Eval lineage and history**

The older eval and all objects are maintained under version control and can be inspected or restored.

**Evalm8 → Eval version control**

![Eval Version Control](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/eval-version-control.png)

`Eval History` provides the commit history of the eval.

**Evalm8 → Eval history**

![Eval History](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/eval-history.png)

The lineage of every object is also maintained for provenance.

**Evalm8 → Eval lineage**

![Eval Lineage](images/Setting-up-and-running-Divyam-with-a-Demo-Chatbot/eval-lineage.png)

You now have a working eval — refined against human judgment — that scores an answer's correctness and clarity. Next, register it on the Router so it scores live traffic, and use it to train a selector.

In Step 4 you'll watch traffic shift to the cheaper model on the requests it handles well — the cost drop, held to the quality bar you just defined.

---

## Step 3: Connect the eval to the Router

> Wiki: [Manage Evals](Manage-Evals)

Register the eval on your service account so the Router scores traffic with it. Eval scoring is asynchronous, so it does not add latency to the request path.

```bash
# DIVYAM-ORG-NAME: your divyam org that you created or that you were provided with in Step 1
# YOUR-EVALM8-PROJECT: your Evalm8 project
# EVALM8-API-KEY: Evalm8 service account API key from Divyam (not the Router key used in Step 2e's Connection) 

divyam eval create --name "Recipe Usefulness Eval" --granularity LLM_REQUEST_RESPONSE --state ACTIVE \
  --class-name "divyamlibs.evaluator.strategies.evalm8.evalm8_evaluation_criteria.Evalm8RequestResponseEvaluationCriteria" \
  --class-init-config '{
    "base_url": "https://evalm8.divyam.ai",
    "org": "<DIVYAM-ORG-NAME>",
    "project": "<YOUR-EVALM8-PROJECT>",
    "eval_name": "Recipe Usefulness Eval",
    "eval_ref": "latest",
    "api_key": "<evalm8-api-key>"
  }'
```

The flags:

- `--name` — the name of the eval you built in Step 2 (must match it exactly, or scoring returns nothing).
- `--granularity LLM_REQUEST_RESPONSE` scores each request/response pair. Use `TURN_BASED` or `SESSION_BASED` for multi-turn or full-session scoring (see the header requirements in Step 1).
- `--state ACTIVE` starts scoring immediately; `INACTIVE` registers the eval dormant.
- `--class-name` is the fully-qualified evaluator class — currently the only supported value for Evalm8 request/response evals, with no short alias.

The `--class-init-config` fields:

- `eval_name` — the name of the eval you built in Step 2 (must match it exactly, or scoring returns nothing).
- `eval_ref` — the eval version to use (`latest`, or a pinned ref).

The output will be tabular like so:

| Id | Org Id | Service Account Id | Name | Granularity | Class Name | State | Is Primary | Created At | Class Init Config | Sampling Config |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `<OUTPUT-EVAL-ID>` | `<DIVYAM-ORG-ID>` | `<SERVICE-ACCOUNT-ID>` | Recipe Usefulness Eval | LLM_REQUEST_RESPONSE | `...Evalm8RequestResponseEvaluationCriteria` | ACTIVE | true | 2026-07-19 01:55:45 | `org=<DIVYAM-ORG-NAME>, api_key=<EVALM8-API-KEY>, project=<YOUR-EVALM8-PROJECT>, base_url=https://evalm8.divyam.ai, eval_ref=latest, eval_name=Recipe Usefulness Eval` | `{}` |                                                                             │               

Save the eval ID returned as a part of the result, you'll need it in the next step. 

If you run more than one eval, mark the one routing should optimize toward as primary:

```bash
divyam eval update --id <EVAL-ID> --is-primary true
```

Sampled traffic is now scored against your rubric, and scores show up in your [dashboards](Access-your-Dashboards) as quality trends per model.

---

## Step 4: Route on quality

> Wiki: [Setup Model Routing](Setup-Model-Routing) · [Safely Remove a Model](Safely-Remove-a-Model)

Once the eval is live, use it to move to a better or cheaper model without guesswork. Routing is driven by a **selector**: a policy trained on your traffic and scored by your eval, which the Router serves only after you promote it.

**Prerequisites:** 
The eval from Step 3, at least two candidate models registered, and traffic already flowing from Step 1 are the prereqs for this step.


Training runs as a sequence of stages. divyam selector get shows the current State, and under Training Metadata each stage with its timing and any error. If a stage errors, State reads FAILED and the cause appears in that stage's error_details.

The selector moves through three stages:

```text
TRAINED ──▶ SHADOW (staged, not served) ──▶ PROD (serving live traffic)
```

**4a. Register the candidate models**

For the Sous demo both models were registered in Step 1, so there's nothing to do here — skip to 4b. In general, 4a is where you add any model you want the selector to choose between that isn't registered yet. It's the same `divyam model-info create` as Step 1:

​```bash
divyam model-info create --provider-name <PROVIDER-NAME> \
  --provider-base-url <PROVIDER-BASE-URL> \
  --provider-api-key <PROVIDER-API-KEY> \
  --model-names <MODEL-NAME>
​```
Confirm what's registered with `divyam model-info ls` — you'll need those exact strings in 4b.

**4b. Create the selector** 

Create the selector linked to your eval. Training starts automatically on the traffic already logged from Step 1 (the `control` baseline is held out).

​```bash
divyam selector create --name recipe-selector \
  -m "gemini-2.5-flash,google/gemma-4-E4B-it" \
  -x message_history \
  --eval-id <EVAL-ID>
export DIVYAM_SELECTOR=<SELECTOR-ID>   # take the id from the output
​```

Creating the selector starts training automatically on the traffic already logged from Step 1 (the `control` bucket is held out). Track it with `divyam selector get --id <SELECTOR-ID>` until State reaches `SHADOW`.

The flags:

- `--name` (the only required flag) — a name for the selector, e.g. `recipe-selector`.
- `-m` / `--candidate-models` — comma-separated list of the models the selector chooses between. Use the exact strings from `divyam model-info ls` (here `gemini-2.5-flash,google/gemma-4-E4B-it`); a name that doesn't match a registered model is dropped silently, with no error.
- `-x` / `--extractor-strategy` — how each request is turned into the features the routing decision uses. `message_history` extracts them from the conversation.
- `--eval-id` — the numeric id of the eval you registered in Step 3 (from `divyam eval ls`). Training scores each candidate's answer with this eval, so the selector learns to route on your quality bar. Omit it and training has no quality signal to learn from.
- `-o` / `--org-id` and `-s` / `--service-account-id` — default to your active config profile (set in Step 1) or the `DIVYAM_ORG_ID` / `DIVYAM_SA_ID` env vars, so you normally don't pass them.


The output will be tabular like so:

| Id | Org Id | Service Account Id | Name | State | Created At | Endpoint | Wtp Config | Training Metadata |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `<OUTPUT-SELECTOR-ID>` | `<DIVYAM-ORG-ID>` | `<SERVICE-ACCOUNT-ID>` | recipe-selector | REQUESTED | `2026-07-19 02:08:24` | `http://route-selector-prod-svc.route-selector-prod-ns` | — | — |

`export DIVYAM_SELECTOR=<OUTPUT-SELECTOR-ID>` captures the id that `create` prints, so the promote and ramp commands in 4c–4e can reference it.


```bash                                                                        
export DIVYAM_SELECTOR=<OUTPUT-SELECTOR-ID>
```


**4c. The SHADOW state**

Training runs through its states to `TRAINED`, then advances to `SHADOW`, where the selector is validated against your traffic but does not serve live requests. Track progress on the [training dashboard](Access-your-Dashboards), or check the state from the CLI:

​```bash
divyam selector get --id $DIVYAM_SELECTOR   # state: SHADOW when ready (FAILED if a stage broke)
​```

| Id | Org Id | Service Account Id | State | Created At | Endpoint | Wtp Config | Training Metadata |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `<OUTPUT-SELECTOR-ID>` | `<DIVYAM-ORG-ID>` | `<SERVICE-ACCOUNT-ID>` | SHADOW | `2026-07-19 02:08:24` | `http://route-selector-prod-svc...` | `WTPConfig(lambdaCfg=LambdaConfig(highQualityLambda=1.74e-5, costEfficientLambda=1.74e-5))` | `{stages={SHADOW={started_at=...}, TRAINED={...}, ...}}` |

**Wtp Config** (Willingness To Pay) is the quality-vs-cost trade-off the selector learned — you don't set it; training derives it from your traffic and eval scores. For each candidate the router scores `λ × predicted-quality − cost` and picks the highest, so `λ` is how much a unit of predicted quality is worth against model cost. Training stores two operating points: `highQualityLambda` (the setting that reaches the best accuracy) and `costEfficientLambda` (the cheapest setting still within a small drop of that accuracy). When they're equal, there was no trade-off to make on your data — the same routing was both the best and the cheapest.

**Training Metadata** records each training stage with its start, end, and any error — where a `FAILED` state's cause would show up.

**4d. Promote shadow to production**

```bash
divyam selector update --id $DIVYAM_SELECTOR --to-prod
```

The flags:

* `--id` (required) — the selector to promote; `$DIVYAM_SELECTOR` from 4b.
* `--to-prod` — request the `SHADOW` → `PROD` state transition. No value; it is rejected
  unless the selector is currently in `SHADOW`.

Promotion is a state change, not a traffic change. It flips the selector's record from `SHADOW` to `PROD` in the Router's metadata — nothing about how requests are routed moves yet.
What the new state means:

* **It marks the selector as eligible to serve.** Only a `PROD` selector can be given a share of live traffic in the next step; the Router will not route through a `SHADOW` one.
* **Only a `SHADOW` selector can be promoted.** A selector that is still training, or whose training `FAILED`, is rejected.
* **It locks the selector in.** Once a traffic split references a `PROD` selector, the Router refuses to demote it — you must first remove it from every service account's traffic allocation. That ordering protects you from yanking a selector out from under live traffic.

So after this command the selector is armed but idle: trained, validated in shadow, allowed to serve — and receiving zero requests until you give it traffic. A `divyam selector get --id $DIVYAM_SELECTOR` will now show the state as PROD.

**4e. Configure it for traffic**

Routing is controlled by the service account's **traffic allocation config** — a set of named buckets with percentage weights. This is the actual dial; promotion just made the selector a legal value in it.

```bash
divyam sa update --id <SERVICE-ACCOUNT-ID> --traffic-allocation-config \
  '{"'"$DIVYAM_SELECTOR"'": 80.0, "selector_disabled": 10.0, "control": 10.0}'
```

The flags:

* `--id` (required) — the id of the service account from Step 1.
* `--traffic-allocation-config` — the full bucket-to-percentage map as JSON. It replaces the account's previous allocation entirely, so always state all buckets, not just the one you are changing. The Router validates it on submit: the percentages must sum to exactly 100, and every numeric bucket must name a `PROD` selector in your org.

How to read that config:

* **A numeric bucket (the selector's id)** Requests landing here are routed by the selector: it ranks the candidate models for each request and the Router serves the top pick, falling back down the list on failure.
* **`control` is the held-out baseline.** These requests skip the selector and are served the model the app asked for. This is the "what you'd have paid and gotten without Divyam" arm, and it is what the A/B dashboard compares the treatment against. You need to keep it — a split with no `control` gives you savings you can no longer prove.
* **`selector_disabled` also skips the selector** and serves the requested model. Before a selector exists, 100% of traffic sits here; as you gain confidence you move weight from it to the selector bucket. Unlike `control`, it carries no baseline meaning on the dashboards.

Every request is assigned a bucket by a **sticky hash of its user id** (from the `x-user-id` header): the hash maps onto the configured percentages, and the same user always lands in the same bucket. That stickiness keeps a user's experience consistent and keeps the A/B arms cleanly separated. Two practical consequences: traffic only splits if your requests carry distinct user ids, and with low traffic the realized split can wobble a few points around the configured one — that's hash variance, not a bug.

The percentages are your call. A cautious ramp starts small (say 20/70/10), watches the dashboards, and moves weight from `selector_disabled` into the selector bucket in steps; 80/10/10 is a reasonable end state that keeps a measurable baseline. What to watch as you ramp: **Requested vs Routed Model** (is the selector actually diverting traffic to the cheaper model?), **Blended Savings %** (realized cost delta vs `control`), and **Quality Retained** (eval scores, treatment vs `control`).

Cost and routing panels update as logs land. The quality panels come from the evaluation job described in the next section — new traffic is scored in scheduled batches, so give the dashboard an evaluation cycle before reading the quality numbers.

---
## What happens as traffic keeps flowing — the loop

Step 4 left the selector serving live traffic. From here the system runs as three loops at three cadences. Only the first is automatic; the other two are decisions you make when the data says so.

| Loop | Cadence | Trigger |
| --- | --- | --- |
| Score new traffic | Continuous (scheduled batches) | Automatic |
| Retrain the selector | Periodic | You |
| Re-align the judges | Occasional | You |

**Loop 1 — scoring live traffic (automatic)** 

Every request through the Router is logged: prompt, response, served model, tokens, latency, traffic bucket. A scheduled evaluation job then picks up the logs that arrived since its last run and scores them with the eval you registered in Step 3 — the same rubric and refined judges, applied unattended to whatever the app's users actually asked. The scores land in the analytics store tagged with each request's bucket, which is exactly what the A/B dashboard's quality panels read. Nothing to run, and no new labeling is needed: the judges were aligned once against your golden dataset in Step 2, and that alignment is what lets them grade new, unseen traffic at scale. The only thing to remember is the cadence — quality numbers trail live traffic by up to one evaluation cycle,
so a just-sent batch shows up in cost panels before it shows up in quality panels.

**Loop 2 — retraining the selector (periodic, you decide)** 

The selector was trained on a snapshot of your traffic, and that snapshot ages. Users ask things the training set never
covered, you add a model to the garden, or a provider updates a model underneath you. The A/B Performance dashboard tells you when to act. Its Quality Retained chart plots the eval scores of selector-routed traffic against the `control` baseline; a downward trend means the selector's picks are scoring worse than they did at launch. The other signs are a falling Blended Savings %, or a routing split that no longer matches the tradeoff curve from training.

Retraining repeats the Step 4 cycle on fresher data. Create a new selector against the same eval, as in 4b — training samples from the logged traffic, which now includes everything Loop 1 has scored. Let it train and validate through `SHADOW` (4c), promote it (4d), then run the 4e update again with an allocation that names the new selector and omits the old one. Because the config replaces the previous allocation in full, that one update is the switch: new requests stop landing in the old selector's bucket as soon as it takes effect.
Then retire the old selector:

```bash
divyam selector update --id  --retire
```

The order matters here — the Router refuses to retire a selector that still appears in any service account's traffic allocation, so remove it from the allocation first.
To pull a model out of rotation cleanly, follow [Safely Remove a Model](Safely-Remove-a-Model).

**Loop 3 — re-aligning the judges (occasional, you decide)** 

More traffic does not by itself call for a new golden dataset — Loop 1 scores new traffic with the judges you already have. What does call for one is a change in what "good" means or evidence the judges no longer match human judgment: you add or reweight a rubric dimension, users start asking a kind of question your golden set never sampled, or spot-checking scored traces turns up scores you disagree with. The fix is the Step 2 cycle on current traffic: pull a fresh raw dataset from the live logs (Create Raw Dataset), sample and annotate it into a new golden dataset (Argilla), and run Refine so the judges are re-tuned against it. The improved judges take over automatically in Loop 1's next batches — and if the judges shifted materially, that is also a cue to revisit Loop 2, since the selector was trained against the old judges' scores.

---

*More detail on any step: [divyam CLI wiki](Home).*
