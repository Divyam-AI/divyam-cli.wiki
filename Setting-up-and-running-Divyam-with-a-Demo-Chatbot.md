# Set up Divyam with a demo chatbot

Sending every request to your strongest model is expensive. Most requests do not need it.

Divyam learns which model can handle each request. It then chooses the lowest-cost model that meets your quality standard.

This guide builds that loop with **Sous**, a demo recipe chatbot. Sous answers questions about recipes, conversions, substitutions, and food safety.

You will connect Sous to Divyam, define quality, and train routing.

## What you will build

You will complete four stages:

1. **Onboard:** Send your application's traffic through the Divyam Router.
2. **Define quality:** Build a rubric, judges, and an eval in Evalm8.
3. **Connect:** Register the Evalm8 eval with the Router.
4. **Route:** Train a selector and give it live traffic.

The result is a measured feedback loop:

![The Router and Evalm8 feedback loop](assets/demo-chatbot/router-evalm8-loop.svg)

The Router handles live requests. Evalm8 scores recorded traffic offline. Those scores train the next selector.

Repeat this loop as traffic changes or new models become available.

## How the demo works

Sous provides a small, concrete domain for comparing model quality. Its questions range from simple conversions to safety-sensitive cooking advice.

Every request passes through the Divyam Router. The Router can choose between two models:

| Model | Role in the demo | Hosting |
| --- | --- | --- |
| `gemini-2.5-flash` | Stronger and more expensive | Google |
| `google/gemma-4-E4B-it` | Cheaper and less capable | Self-hosted with vLLM |

The application sends a default model with each request. It does not choose the routed model.

The Router records each request as a **trace**. For chat requests, the trace preserves the complete message history.

This history includes system prompts, user prompts, and earlier messages.

The trace also records the response and routed model. It stores timestamps, token usage, and request metadata.

Evalm8 scores those traces against your quality definition. A **selector** learns from those scores and predicts the best model.

This is different from routing by topic. Divyam routes against quality measured on your traffic.

## Before you start

### Install the Divyam CLI

Install the `divyam` command before continuing. See [Install the Divyam CLI](https://github.com/Divyam-AI/divyam-cli/wiki/Installation).

### Confirm your access

You need the following access:

| Access | What you need | Hosted Divyam location |
| --- | --- | --- |
| Evalm8 | Username and password | `https://evalm8.divyam.ai/` |
| Dashboards | Username and password | `https://dashboard.divyam.ai/` |
| Model providers | Provider name, base URL, and credentials | Provider-specific |

You also need permission to create or use a Divyam organization and service account.

### Keep the two API keys separate

This workflow uses two different keys:

| Key | Where it comes from | Where you use it |
| --- | --- | --- |
| Divyam API token | `divyam sa create` or your administrator | Your application and the Evalm8 Router connection |
| Evalm8 API key | Divyam or your administrator | The eval registration in Part 3 |

Do not swap these keys. They authenticate different services.

### Hosted Divyam endpoints

| Service | Base URL |
| --- | --- |
| Router API | `https://api.divyam.ai` |
| Evalm8 | `https://evalm8.divyam.ai` |

For an on-premises deployment, replace these URLs with your internal endpoints.

### Replace placeholder values

Angle brackets mark values that you must replace. Remove the brackets when you enter the value.

[Appendix F](#appendix-f-placeholder-value-reference) lists every placeholder and where to get it.

## Part 1: Onboard your application and collect traffic

In this part, you will register models and send requests through the Router. The Router initially acts as a transparent passthrough.

### 1a. Create or obtain an organization and service account

An organization is the top-level tenant. A service account identifies the application sending Router traffic.

Choose the instructions for your deployment.

#### Divyam-hosted deployment

Create an organization. Save the organization ID from the output.

```bash
divyam org create --name <ORG-NAME>
export DIVYAM_ORG_ID=<ORG-ID-FROM-OUTPUT>
```

Set `--name` to a recognizable organization name. The command returns the organization ID used by later commands.

Exporting `DIVYAM_ORG_ID` lets the CLI use that organization when `--org-id` is omitted.

Create a service account. Save its ID and Divyam API token.

```bash
divyam sa create --name <SERVICE-ACCOUNT-NAME> \
  --optimization-goal HIGH_QUALITY
export DIVYAM_SA_ID=<SERVICE-ACCOUNT-ID-FROM-OUTPUT>
export DIVYAM_API_TOKEN=<API-TOKEN-FROM-OUTPUT>
```

Set `--name` to the application or environment using the Router. For example, use `recipe-prod`.

`--optimization-goal HIGH_QUALITY` selects the selector's quality-focused WTP preset. Part 4 explains the other preset and how to switch.

The command uses `DIVYAM_ORG_ID` to select the organization. It returns the service-account ID and Divyam API token.

The Divyam API token begins with `divyam-v1-`. It is shown only once.

#### On-premises deployment

Your Divyam administrator provides the organization ID, service-account ID, and Divyam API token.

```bash
export DIVYAM_ORG_ID=<ORG-ID>
export DIVYAM_SA_ID=<SERVICE-ACCOUNT-ID>
export DIVYAM_API_TOKEN=<API-TOKEN>
```

### 1b. Configure the CLI

Save a named configuration so you do not repeat credentials on every command.

Use `https://api.divyam.ai` for hosted Divyam. Use your internal Router host for an on-premises deployment.

```bash
divyam config set -c <CONFIG-NAME> \
  -e <DIVYAM-ENDPOINT> \
  -o <DIVYAM-ORG-ID> \
  -s <SERVICE-ACCOUNT-ID> \
  -t <DIVYAM-API-TOKEN>

divyam config use -c <CONFIG-NAME>
```

The configuration flags have these values:

| Flag | Value |
| --- | --- |
| `-c`, `--config-name` | A local profile name, such as `recipe-app-config` |
| `-e`, `--endpoint` | `https://api.divyam.ai` or your on-premises Router base URL |
| `-o`, `--org-id` | The organization ID from `divyam org create` or your administrator |
| `-s`, `--service-account-id` | The service-account ID from `divyam sa create` or your administrator |
| `-t`, `--api-token` | The Divyam API token issued for that service account |

`divyam config use -c` activates the named profile. Later commands read the endpoint, organization, service account, and API token from it.

You normally omit organization and service-account options. Pass them only when overriding the active profile.

### 1c. Register providers and models

Register every model the Router may serve.

```bash
divyam model-info create --provider-name <PROVIDER-NAME> \
  --provider-base-url <PROVIDER-BASE-URL> \
  --provider-api-key <PROVIDER-API-KEY> \
  --api-type <COMPLETIONS-OR-RESPONSES> \
  --model-names <MODEL-NAME-1,MODEL-NAME-2> \
  --model-pricing-yaml <PRICING-YAML>
```

The registration flags have these values:

| Flag&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Meaning | Example |
| --- | --- | --- |
| `--provider-name` | Short name for the provider | `google` or `vllm` |
| `--provider-base-url` | Provider endpoint that the Router calls | `https://generativelanguage.googleapis.com/v1beta/openai` |
| `--provider-api-key` | Credential that the Router sends to the provider | `<YOUR-GOOGLE-API-KEY>` |
| `--api-type` | `COMPLETIONS` for `/chat/completions`; `RESPONSES` for `/responses` | `COMPLETIONS` for both Sous models |
| `--model-names` | One or more exact model names, separated by commas | `gemini-2.5-flash,google/gemma-4-E4B-it` |
| `--model-pricing-yaml` | Optional pricing file when the built-in card lacks the model | `pricing.yaml` for the self-hosted Gemma model |

Use `RESPONSES` only when the provider implements the Responses interface. This guide uses `COMPLETIONS` for both models.

The active CLI profile supplies the Divyam organization, service account, and Divyam API token.

#### Add pricing for a self-hosted model

Self-hosted models do not have public provider pricing. Add their pricing to a YAML file.

Create `pricing.yaml` with this content:

```yaml
vllm:
  google/gemma-4-E4B-it:
    - currency: usd
      text_input_price: 0.06
      text_output_price: 0.24
      per_n_tokens: 1000000
      effective_start_date: 2025-01-01
```

Pricing lets Divyam compare the cost of candidate models. The values use price per one million tokens.

The YAML fields have these meanings:

| Field | Value |
| --- | --- |
| `vllm` | Provider name used in the registration command |
| `google/gemma-4-E4B-it` | Exact registered model name |
| `currency` | Pricing currency |
| `text_input_price` | Input-token price for each `per_n_tokens` units |
| `text_output_price` | Output-token price for each `per_n_tokens` units |
| `per_n_tokens` | Token quantity covered by each input and output price |
| `effective_start_date` | Date this price became effective |

#### Register the Sous models

Use the Google API key issued for your Gemini account. Your provider administrator can also supply this key.

Register Gemini Flash through Google's hosted API:

```bash
divyam model-info create --provider-name google \
  --provider-base-url https://generativelanguage.googleapis.com/v1beta/openai \
  --provider-api-key <YOUR-GOOGLE-API-KEY> \
  --api-type COMPLETIONS \
  --model-names gemini-2.5-flash
```

Register the self-hosted Gemma model:

```bash
divyam model-info create --provider-name vllm \
  --provider-base-url <YOUR-VLLM-BASE-URL> \
  --provider-api-key <YOUR-VLLM-API-KEY> \
  --api-type COMPLETIONS \
  --model-names google/gemma-4-E4B-it \
  --model-pricing-yaml pricing.yaml
```

Ask the operator of your vLLM deployment for its base URL and API key.

If your vLLM endpoint does not validate a provider key, use any non-empty placeholder.

Model names are stored exactly as entered. Do not add a `provider:` prefix unless it is part of the model name.

### 1d. Verify the registered models

List the models available to the current service account:

```bash
divyam model-info ls
```

Start an interactive chat through the Router:

```bash
divyam chat --model-name <MODEL-NAME>
```

Add `--debug` to print HTTP response details:

```bash
divyam chat --model-name <MODEL-NAME> --debug
```

`--model-name` must exactly match a registered model. `--debug` takes no value and prints HTTP response details.

Confirm that both Sous model names appear in `divyam model-info ls` before continuing.

### 1e. Point your application at the Router

The Router supports the OpenAI Chat Completions interface. Existing OpenAI SDK code usually needs only a new base URL and key.

Before Divyam, your application talks directly to a provider:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://generativelanguage.googleapis.com/v1beta/openai",
    api_key="<YOUR-GOOGLE-API-KEY>",
)

client.chat.completions.create(model="gemini-2.5-flash", messages=[...])
```

After onboarding, it talks through the Divyam Router:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.divyam.ai/v1",
    api_key="divyam-v1-********",
)

client.chat.completions.create(model="gemini-2.5-flash", messages=[...])
```

Your messages and request structure stay unchanged. No extra headers are required for basic routing.

Store the base URL, key, and default model in your application's environment configuration.

Keeping the Divyam API token server-side prevents it from reaching the browser. Environment variables also avoid hard-coded model names.

#### Add tracking headers

This guide evaluates one model request and response at a time. You do not need session or turn IDs for this workflow.

Add these headers for analytics, filtering, and sticky traffic allocation:

| Header | Value to send | What it enables |
| --- | --- | --- |
| `x-user-id` | A stable, opaque user identifier, such as `user-4821` | Per-user analytics and sticky allocation |
| `x-flow-id` | A readable workflow identifier, such as `recipe-chat` | Optional Evalm8 trace-import filtering and Router analytics tagging |

Pass them through `extra_headers` in the OpenAI SDK call:

```python
tracking_headers = {
    "x-user-id": "<YOUR-OPAQUE-USER-ID>",
    "x-flow-id": "recipe-chat",
}

response = client.chat.completions.create(
    model="gemini-2.5-flash",
    messages=[...],
    extra_headers=tracking_headers,
)
```

Turn-based and session-based evals need additional grouping headers. See [Appendix E](#appendix-e-turn-based-and-session-based-evals).

The Router now returns the same model responses and records each request.

Open the [A/B Performance Dashboard](https://dashboard.divyam.ai/superset/dashboard/ab_perf_dashboard_client_side/) to watch traffic arrive.

### 1f. Set the baseline traffic split

Create two traffic buckets before training a selector:

- `selector_disabled` bypasses model selection. The Router passes each request to the model chosen by your application and logs it for training.
- `control` also bypasses model selection. Divyam holds this traffic out from training as a clean baseline.

No trained selector participates in either bucket at this stage. The Router acts as a passthrough while it collects traces.

The percentages must total 100. The service account has no implicit default bucket.

```bash
divyam sa update --id <SERVICE-ACCOUNT-ID> \
  --traffic-allocation-config '{"control": 10.0, "selector_disabled": 90.0}'
```

The update flags have these values:

| Flag | Value |
| --- | --- |
| `--id` | Service-account ID from `divyam sa create` or your administrator |
| `--traffic-allocation-config` | Complete JSON map of traffic buckets to percentage weights |

This command replaces the account's complete traffic allocation. Always include every bucket.

For this demo, keep this split while you collect traces. Both buckets continue to serve the application-selected model.

Part 4 adds a selector bucket. It keeps `control` intact and reduces `selector_disabled`.

### 1g. Generate comparable traffic

Train routing on evidence, not assumptions. Send the same questions to both candidate models.

The Sous repository includes `scripts/run_dataset.py`. It reads recipe questions from a CSV file and calls the Router.

The Sous dataset contains about 200 questions in `data/recipe-questions.csv`. The runner tags requests with a flow ID.

From the Sous repository root, run:

```bash
python3 scripts/run_dataset.py --input data/recipe-questions.csv \
  --models gemini-2.5-flash,google/gemma-4-E4B-it \
  --flow-id recipe-bot-dataset
```

The runner sends each question to both models. It writes the results to `results.csv`.

Differences between the two answers provide the training signal. Divyam learns where the cheaper model meets your quality bar.

The runner flags have these values:

| Option | When to use it |
| --- | --- |
| `--input <PATH>` | Read a CSV or JSONL file containing a `question` column |
| `--models <MODEL-1,MODEL-2>` | Call each listed model for every question |
| `--flow-id <VALUE>` | Set the `x-flow-id` request header |
| `--filter <COLUMN=VALUE>` | Keep rows whose column matches the value |
| `--limit <COUNT>` | Process only the first matching rows |
| `--concurrency <COUNT>` | Limit simultaneous requests; use `1` for a slow model |
| `--max-retries <COUNT>` | Set retries for transient errors; use `0` to disable retries |
| `--retry-backoff <SECONDS>` | Set the base delay between retries |
| `--output <PATH>` | Choose the results file |
| `--verbose` | Print each completed request |

The runner retries transient failures by default. Without `--verbose`, it prints progress every 20 requests.

Open the [A/B Dashboard](https://dashboard.divyam.ai/superset/dashboard/ab_perf_dashboard_client_side/) and check its live traffic breakdown.

In the **ServiceAccount** filter, select the service account you created in step 1a. The filter lists service account names.

Set **Time Range** to include today. In **Traffic Breakdown**, confirm that **Total Requests** increases after the dataset run starts.

Before selector training, the traffic buckets are `control` and `selector_disabled`.

The dashboard shows aggregate traffic, not individual trace contents.

For an on-premises deployment, open `/superset/dashboard/ab_perf_dashboard_client_side/` on your dashboard host.

You will import the underlying traces into Evalm8 next.

> **If Gemma returns many 502 or 429 responses:** Run each model separately. Use `--concurrency 1` for Gemma.
>
> A 502 often indicates model overload. A 429 indicates rate limiting.

At this point, both models have answered the same questions. You now have evidence of where their quality differs.

## Part 2: Define and align quality in Evalm8

Part 1 collected Router traces. Part 2 defines what a good response means for Sous.

You will use the Evalm8 web interface for this work.

### Confirm your Evalm8 access

Sign in at `https://evalm8.divyam.ai` and switch to your project.

Your account needs the **Evaluator** project role. An administrator can assign it under **Settings → Project Roles**.

Divyam provides the required service accounts and API keys. For an on-premises deployment, ask your administrator.

### Understand the Evalm8 workflow

You will complete these stages:

1. Create a rubric that defines quality.
2. Register the model used by the judges.
3. Create one judge for each rubric dimension.
4. Combine the rubric and judges into an eval.
5. Connect Evalm8 to the Router.
6. Import Router traces as a raw dataset.
7. Create a human-annotated golden dataset.
8. Refine the judges against human annotations.

If your judges already match human judgment, you can skip stages 5 through 8. Continue to Part 3.

This guide uses single-turn `LLM_REQUEST_RESPONSE` evals. Multi-turn evals require the tracking headers described in Part 1.

### 2a. Create the quality rubric

In Evalm8, go to **Evaluation → Rubrics**.

A rubric names the dimensions you care about. It also defines their scales, weights, and passing rules.

Sous uses the **Recipe Usefulness** rubric:

| Dimension | Scale | Minimum passing score | Weight |
| --- | --- | --- | --- |
| Correctness | 1–5 | 3 | 2 |
| Understandability | 1–5 | 2 | 1 |

Correctness counts twice as much as understandability. It also has a higher minimum score.

A response fails if any dimension falls below its minimum. A clear but incorrect answer therefore fails.

The weighted, normalized score must also reach `0.7`. [Appendix A](#appendix-a-how-evalm8-calculates-the-score) explains the calculation.

Create the rubric with the form, or open the JSON tab and paste:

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

Every form field maps to this JSON. Each dimension's `description` is required.

![Recipe Usefulness in the rubric builder](assets/demo-chatbot/rubric-builder-readable.png)

The descriptions guide the judges. Write them as explicit decision rules.

For example, the Correctness description allows a model to identify missing information. It prevents judges from rewarding invented numbers.

The Understandability description says not to judge correctness. This keeps the two dimensions separate.

### 2b. Register the judge model

Go to **Integrations → Model Providers**.

Divyam supports model-backed and code-based judges. This guide uses model-backed judges, so register the model first.

Create the Gemini Flash provider with the form, or paste this JSON:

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

Use the same Google API key issued for Gemini in Part 1.

Use your current endpoint and pricing values. You can check the Router registration with:

```bash
divyam model-info ls
```

![Gemini Flash in Model Providers](assets/demo-chatbot/model-providers.png)

Mark the provider as the default model if the judges should use it automatically.

### 2c. Create one judge per dimension

Go to **Evaluation → Judges**.

Create one language-model judge for Correctness. Create another for Understandability.

New judges are saved with the `bespoke` origin. Refining the eval later creates new judges with the `fine_tuned` origin.

The prompt templates receive `{{query}}` and `{{response}}`. Each judge returns a score from 1 to 5.

The JSON examples do not specify a model. Evalm8 automatically uses the provider marked as the default.

To use a different provider, edit the judge with the form. Start typing a registered model name to select it.

A judge cannot run without either a default provider or a provider selected in its form.

#### Create the Recipe Correctness Judge

Paste this JSON:

```json
{
  "type": "llm",
  "origin": "bespoke",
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

#### Create the Recipe Understandability Judge

Paste this JSON:

```json
{
  "type": "llm",
  "origin": "bespoke",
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

![The two Sous judges](assets/demo-chatbot/judges.png)

### 2d. Combine the rubric and judges into an eval

Go to **Evaluation → Evals**.

An eval combines one rubric with the judges that score it.

Name the eval **Recipe Usefulness Eval**. Select the **Recipe Usefulness** rubric.

Add one binding for each rubric dimension:

| Binding position | Rubric dimension | Judge |
| --- | --- | --- |
| 0 | Correctness | Recipe Correctness Judge |
| 1 | Understandability | Recipe Understandability Judge |

Bindings match dimensions by position, not by name. Reversing them produces incorrect scores without an error.

Each binding contains one judge. Do not place both judges in one binding or create two separate evals.

![Recipe Usefulness in the eval builder](assets/demo-chatbot/evals-readable.png)

#### Add the explicit evaluation pipeline

A one-judge binding can use Evalm8's default pipeline. Sous chose an explicit pipeline to handle traces that contain no LLM span.

Paste this pipeline into the Correctness binding:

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

Use the same pipeline for Understandability. Change `judge_id` to `recipe-understandability-judge`.

The `judge_id` must match the judge's binding ID. [Appendix B](#appendix-b-how-the-eval-pipeline-works) explains the pipeline.

The guard does not remove traces from the raw dataset. It assigns a score of 1 when a trace contains no LLM span.

### 2e. Connect Evalm8 to the Router

Evalm8 needs a Router connection before it can import traces.

Go to **Integrations → Connections → Create New Connection**.

Select **DivyamConnection**. Enter the Router base URL and your **Divyam API token**.

Test the connection before registering it.

You can also paste this JSON:

```json
{
  "name": "Recipe Trace Connector",
  "description": "Connector for Router traces for the Sous chatbot",
  "kind": "divyam",
  "base_url": "https://api.divyam.ai",
  "api_key": "<DIVYAM-API-TOKEN>"
}
```

Use the key from your Divyam service account. Do not use the Evalm8 API key here.

![The Recipe Trace Connector](assets/demo-chatbot/connections-readable.png)

### 2f. Import and inspect a raw dataset

Go to **Workflows → Create Raw Dataset**.

Select the Router connection and choose a date range. Filter by `recipe-bot-dataset` if you used that flow ID.

Evalm8 passes this value to the Router logs query. The query imports only traces tagged with that flow ID.

This filter changes which traces enter the raw dataset. It does not change how the Router serves requests.

![Configure the Create Raw Dataset workflow](assets/demo-chatbot/raw-dataset-readable.png)

Start the workflow and wait for it to finish.

![A Create Raw Dataset execution](assets/demo-chatbot/raw-dataset-exec-readable.png)

Open **Datasets → Raw** after the workflow completes. Select the dataset to inspect its traces.

![Router traces in the raw dataset](assets/demo-chatbot/raw-dataset-traces-readable.png)

#### Evaluate the raw dataset

Evaluate the imported traces before asking people to annotate them. This catches judge and data problems early.

Go to **Workflows → Evaluate Dataset**. Select the Recipe Usefulness eval and the raw dataset.

![Configure the Evaluate Dataset workflow](assets/demo-chatbot/eval-dataset-workflow-readable.png)

Select **Start**. Enter the dataset URL when prompted. Typing `raw` shows available raw datasets.

![An Evaluate Dataset execution](assets/demo-chatbot/eval-dataset-exec-readable.png)

This run is required before refining judges. It is not reused by golden-dataset creation or selector training.

If your judges already behave well and you will not refine them, you can skip this evaluation run.

#### Read the evaluation results

Go to **Datasets → Evaluations** when the run finishes.

![Evaluation datasets](assets/demo-chatbot/dataset-eval-readable.png)

Open the generated `evaluation-result` file.

![Scored traces in the evaluation result](assets/demo-chatbot/eval-trace-readable.png)

Each row represents one scored trace:

| Column | Meaning |
| --- | --- |
| Trace ID | Opens the full trace details |
| Root operation | Shows the scored span and served model |
| Input and Output | Preview the request and response |
| Spans | Counts the model, rubric, and dimension spans |
| Status | Shows whether the request itself succeeded |
| Aggregate | Shows the weighted score from 0 to 1 |
| Correctness | Shows the raw 1–5 Correctness score |
| Understandability | Shows the raw 1–5 Understandability score |

A request status of `OK` does not mean the answer passed the eval. It only means the request succeeded.

Sort Correctness from low to high. Look for answers with high Understandability and low Correctness.

This pattern identifies answers that sound clear but contain incorrect information.

Compare both models on the same question. If one model is wrong and the other is correct, the pair provides useful selector-training data.

The selector can learn that similar questions may need the stronger model, even when it costs more.

Open a row to inspect the judge reasoning.

![Judge scores and reasoning in a trace](assets/demo-chatbot/eval-trace-details-readable.png)

In this example, the user asked about a 25 cm angel-food tube pan.

Gemma formatted the answer clearly, so Understandability scored 5. It calculated the inner tube volume, so Correctness scored 1.

The trace failed at 33%. Correctness missed its minimum, and the weighted aggregate stayed below 0.7.

Reviewing this reasoning helps you decide whether the judges match human judgment.

### 2g. Create a human-annotated golden dataset

Go to **Workflows → Create Eval Golden Dataset**.

A human annotation is the score that a person gives a response for one rubric dimension. It can also include optional reasoning.

For this demo, each response receives a Correctness score and an Understandability score. Evalm8 stores these scores with the original trace.

Machine-learning documentation often calls these human scores **labels**. This guide calls them **human annotations**.

Select the Recipe Usefulness eval and the raw dataset.

The Sous demo has about 400 responses: roughly 200 questions answered by two models.

Set **Sampled Records** to `400` to use the entire demo dataset. Production workflows usually sample a smaller fraction.

Keep the default train-to-test ratio of `0.7` unless you have a reason to change it.

![Configure the golden-dataset workflow](assets/demo-chatbot/create-golden-dataset-readable.png)

Start the workflow. It samples traces, creates an annotation task, and pauses at **Await Data Annotation**.

![The golden-dataset workflow waiting for annotation](assets/demo-chatbot/golden-dataset-execution-readable.png)

#### Understand the train and test split

Evalm8 attaches the submitted human annotations to their traces. It then shuffles and splits the annotated traces into two datasets.

- The **train** split provides the annotated traces used to improve the judges.
- The **test** split compares judge scores with human scores on held-out traces.

With the default ratio, 70% becomes training data and 30% becomes test data.

For example, 30 annotated traces leave only about 9 test traces. One unusual trace can then change the alignment result substantially.

A small test set may also omit important question types. The Sous demo uses about 400 responses, leaving roughly 120 test traces.

This larger test set gives a more stable comparison between the original and refined judges.

#### Annotate the responses in Argilla

Open **Details** on the **Await Data Annotation** card. Follow the annotation URL to Argilla.

![Find the Argilla annotation link](assets/demo-chatbot/await-data-annotation-readable.png)

Sign in to Argilla with your Evalm8 credentials.

![Sign in to Argilla](assets/demo-chatbot/argilla-sign-in.png)

Argilla shows one query and response at a time.

![Annotate a response in Argilla](assets/demo-chatbot/annotating-with-argilla.png)

Each record includes the judge's suggested score. Enter your score from 1 to 5 and optional reasoning.

Select **Submit** for every completed record. Draft annotations do not advance the workflow.

After you submit all annotations, Evalm8 attaches them to their traces. It then creates both the train and test datasets.

The workflow finishes after both datasets are saved.

![The completed golden-dataset workflow](assets/demo-chatbot/create-golden-dataset-completion-readable.png)

### 2h. Refine the judges against human annotations

Go to **Workflows → Refine Eval**.

Refinement rewrites the judge prompts so their scores better match human scores.

The prompt optimizer uses the train split to try different judge instructions. It favors prompts whose scores more closely match the human scores.

Evalm8 does not use the test split to rewrite the prompt. After refinement, it runs the original and refined judges on those held-out traces.

This comparison shows whether the refined prompt also improves results on examples outside the training data.

Configure these inputs:

| Input | Value |
| --- | --- |
| Eval URL | The Recipe Usefulness eval from step 2d |
| Dataset URLs | The golden train and test datasets from step 2g |
| Refinement Config → Budget | Keep `Auto` with `Light` intensity for the first run |

Start typing an eval or dataset name to use autocomplete.

The Sous demo does not require a numeric budget. Keep **Auto** with the default **Light** intensity.

In Auto mode, the optimizer chooses its work limit from the selected intensity. You do not enter an evaluation or call count.

**Full Evals** and **Metric Calls** are advanced alternatives. They let you set a fixed limit after you understand the runtime of earlier refinement runs.

Their numeric fields have no defaults. A higher limit can explore more prompt variants, but it also increases runtime and model usage.

![Configure the Refine Eval workflow](assets/demo-chatbot/start-refine-eval-readable.png)

The refinement run can take a long time. It pauses for review after comparing the original and refined judges.

![Review the refined judges](assets/demo-chatbot/review-refine-activity-readable.png)

Approve the result if the refined judge scores match human scores more closely. Reject it if they do not.

Approval replaces the eval's active judges and saves a new eval version. The previous version remains available.

Approval does not change Router behavior by itself. Part 3 registers the eval, and Part 4 trains against it.

![A completed Refine Eval workflow](assets/demo-chatbot/refine-eval-completed-readable.png)

After approval, Evalm8 saves the refined judges with the `fine_tuned` origin. The original `bespoke` judges remain available.

![The bespoke and fine-tuned judges](assets/demo-chatbot/bespoke-and-fine-tuned-judges-readable.png)

The refined prompts contain more detailed scoring instructions than the original prompts.

**Original bespoke prompt**

![The original bespoke correctness prompt](assets/demo-chatbot/bespoke-prompt-readable.png)

**Refined prompt**

![The refined correctness prompt](assets/demo-chatbot/fine-tuned-prompt-readable.png)

You can import more traces, collect more human annotations, and refine again. Each cycle can improve alignment.

<details>
<summary>Inspect eval history and lineage</summary>

Evalm8 keeps previous versions of the eval and its objects. You can inspect or restore them later.

![Eval version control](assets/demo-chatbot/eval-version-control-readable.png)

**Eval History** shows the eval's commit history.

![Eval history](assets/demo-chatbot/eval-history-readable.png)

**Eval Lineage** records the provenance of each object.

![Eval lineage](assets/demo-chatbot/eval-lineage-readable.png)

</details>

You now have an eval aligned with human judgment. It can score correctness and clarity on real traffic.

## Part 3: Connect the eval to the Router

Register the Evalm8 eval on the Router service account. This lets the Router score new traffic asynchronously.

Asynchronous scoring does not add latency to live requests.

See [Manage evals](https://github.com/Divyam-AI/divyam-cli/wiki/Manage-Evals) for related CLI operations.

### 3a. Register the eval

Sign in to Evalm8 with your Evalm8 credentials and open your project.

Use the project where you created **Recipe Usefulness Eval** in Part 2. Enter its exact name as `<EVALM8-PROJECT-NAME>`.

The `org` field uses your Divyam organization name from step 1a. Do not use the numeric organization ID.

Run the following command with those values and your Evalm8 API key:

```bash
divyam eval create \
  --name "Recipe Usefulness Eval" \
  --granularity LLM_REQUEST_RESPONSE \
  --state ACTIVE \
  --class-name "divyamlibs.evaluator.strategies.evalm8.evalm8_evaluation_criteria.Evalm8RequestResponseEvaluationCriteria" \
  --class-init-config '{
    "base_url": "https://evalm8.divyam.ai",
    "org": "<DIVYAM-ORG-NAME>",
    "project": "<EVALM8-PROJECT-NAME>",
    "eval_name": "Recipe Usefulness Eval",
    "eval_ref": "latest",
    "api_key": "<EVALM8-API-KEY>"
  }'
```

Use the Evalm8 API key here. Do not use the Divyam API token from step 2e.

The main flags control Router behavior:

| Flag | Value in this guide | Purpose |
| --- | --- | --- |
| `--name` | `Recipe Usefulness Eval` | Names the eval registration |
| `--granularity` | `LLM_REQUEST_RESPONSE` | Scores one request and response at a time |
| `--state` | `ACTIVE` | Starts scheduled scoring |
| `--class-name` | Fully qualified evaluator class shown above | Selects the Evalm8 request-response evaluator |
| `--class-init-config` | JSON object shown above | Connects the Router registration to Evalm8 |

The evaluator class shown above is the supported class for Evalm8 request-response evals. It has no short alias.

The `class-init-config` connects that registration to a specific Evalm8 eval:

| Field | Purpose |
| --- | --- |
| `base_url` | Evalm8 service endpoint |
| `org` | Divyam organization name from step 1a; do not use its numeric ID |
| `project` | Project shown in your active Evalm8 workspace; use the project containing the eval |
| `eval_name` | Exact name of the eval from Part 2 |
| `eval_ref` | `latest` or a pinned eval version |
| `api_key` | Evalm8 API key |

The eval name must match Evalm8 exactly. A mismatch can produce no scores without changing live traffic.

Use `TURN_BASED` or `SESSION_BASED` for other granularities. [Appendix E](#appendix-e-turn-based-and-session-based-evals) explains their grouping headers.

Use `INACTIVE` instead of `ACTIVE` when you want to register the eval without starting scoring.

### 3b. Save the eval ID

The command returns a table containing the new eval ID. Save it for selector training.

[See the full eval creation output in Appendix D](#eval-creation-output).

```bash
export DIVYAM_EVAL_ID=<EVAL-ID-FROM-OUTPUT>
```

You can retrieve the registered eval later with the saved ID:

```bash
divyam eval get --id "$DIVYAM_EVAL_ID"
```

You can also pass the value directly as `divyam eval get --id=<EVAL-ID>`.

### 3c. Mark the routing eval as primary

If the service account has several evals, choose which one represents routing quality:

```bash
divyam eval update --id "$DIVYAM_EVAL_ID" --is-primary true
```

`DIVYAM_EVAL_ID` contains the ID saved in step 3b. `--is-primary true` makes it the routing-quality eval for this service account.

The Router now scores sampled traffic against your rubric. Quality trends appear in the dashboards after the next evaluation cycle.

## Part 4: Train and deploy quality-based routing

A **selector** predicts which candidate model will meet your quality bar for each request.

The selector trains on Router traffic scored by the eval from Part 3. It does not serve live requests until you promote it.

Before continuing, confirm that you have:

- An active eval from Part 3
- At least two registered candidate models
- Router traffic collected in Part 1

### Understand selector states

A selector moves through these states:

```text
TRAINED ──▶ SHADOW ──▶ PROD
```

- `TRAINED` means training completed.
- `SHADOW` means validation is running without serving live traffic.
- `PROD` means the selector is eligible to receive traffic.

If training fails, the selector enters `FAILED`. Its training metadata identifies the failed stage and error.

### 4a. Confirm the candidate models

The Sous models were registered in Part 1. List them and copy their exact names:

```bash
divyam model-info ls
```

For another model, use the same registration command:

```bash
divyam model-info create --provider-name <PROVIDER-NAME> \
  --provider-base-url <PROVIDER-BASE-URL> \
  --provider-api-key <PROVIDER-API-KEY> \
  --api-type <COMPLETIONS-OR-RESPONSES> \
  --model-names <MODEL-NAME>
```

Use the model-registration flag values described in Part 1. Add `--model-pricing-yaml` when the built-in pricing card lacks the model.

### 4b. Create and train the selector

Create the selector with both models and the eval ID from Part 3:

```bash
divyam selector create --name recipe-selector \
  --candidate-models "gemini-2.5-flash,google/gemma-4-E4B-it" \
  --extractor-strategy message_history \
  --eval-id "$DIVYAM_EVAL_ID"
```

Save the selector ID returned by the command:

```bash
export DIVYAM_SELECTOR=<SELECTOR-ID-FROM-OUTPUT>
```

[See the selector creation output in Appendix D](#selector-creation-output).

Creating the selector starts a training workflow on previously logged traffic. The workflow uses scores from the eval selected by `--eval-id`.

In this guide, Part 2 refines the Evalm8 judges. Part 3 registers the eval that uses those judges. Selector training waits until that eval's scores are available. The `control` bucket remains held out.

The options have these roles:

| Option | Value in this guide | Purpose |
| --- | --- | --- |
| `--name` | `recipe-selector` | Gives the selector a recognizable name |
| `--candidate-models` | The two exact Sous model names | Lists the models the selector can choose |
| `--extractor-strategy` | `message_history` | Builds routing features from the conversation |
| `--eval-id` | Eval ID from Part 3 | Supplies the quality signal for training |

`--name` is required. You must also provide `--extractor-strategy` or a selector configuration file.

Do not omit `--eval-id` for this workflow. Without it, training has no eval-based quality signal.

Model names must match `divyam model-info ls`. A provider-qualified `provider:model` value is also accepted.

An unmatched model may be omitted from the candidate set. Confirm the trained selector includes every intended model.

### 4c. Wait for the SHADOW state

Check the selector until its state becomes `SHADOW`:

```bash
divyam selector get --id "$DIVYAM_SELECTOR"
```

`--id` is the selector ID returned by `divyam selector create`.

When training reaches `SHADOW`, the output resembles this redacted example:

| Field | Redacted example value |
| --- | --- |
| Id | `<SELECTOR-ID>` |
| Org Id | `<DIVYAM-ORG-ID>` |
| Service Account Id | `<SERVICE-ACCOUNT-ID>` |
| State | `SHADOW` |
| Created At | Deployment timestamp, such as `2026-07-19 02:08:24` |
| Endpoint | Deployment-specific selector endpoint |
| Wtp Config | `WTPConfig(lambdaCfg=LambdaConfig(highQualityLambda=1.74e-5, costEfficientLambda=1.74e-5))` |
| Training Metadata | Stage start, end, and error details for `TRAINED`, `SHADOW`, and other stages |

You can also watch the training dashboard.

In `SHADOW`, the selector is validated against your traffic but serves no live requests.

The output includes **Wtp Config** and **Training Metadata**. Training Metadata records timing and errors for each stage.

<details>
<summary>Understand Wtp Config and willingness to pay</summary>

Wtp Config records the selector's learned quality-versus-cost tradeoff. Training calculates it from your traffic and eval scores.

For each candidate, the Router compares:

```text
lambda × predicted quality − cost
```

The Router chooses the candidate with the highest result.

The configuration stores two trained presets:

| Preset | How training chooses it | Use it when |
| --- | --- | --- |
| `highQualityLambda` | Highest measured quality; lower cost breaks a near tie | Quality is the priority |
| `costEfficientLambda` | Lowest cost within a 2% relative quality drop from the high-quality result | Savings are the priority |

These are the two stored presets, not the only possible lambda values. Lambda represents willingness to pay for predicted quality. It does not multiply cost.

A higher lambda can justify a more expensive model for better predicted quality. A lower lambda makes cost differences more decisive. At zero, the formula chooses the cheapest candidate.

The exact scale depends on model prices and selector predictions. Do not replace a trained lambda with an arbitrary round number.

The 2% rule applies to the selector's evaluation data. It does not guarantee a 2% limit against the live `control` bucket.

If the values are equal, the same routing policy was both the best and cheapest on the training data.

The service account's optimization goal selects one preset. Check the current goal:

```bash
divyam sa get --id "$DIVYAM_SA_ID"
```

Select the quality-focused preset:

```bash
divyam sa update --id "$DIVYAM_SA_ID" \
  --optimization-goal HIGH_QUALITY
```

Select the cost-focused preset:

```bash
divyam sa update --id "$DIVYAM_SA_ID" \
  --optimization-goal COST_EFFICIENT
```

The CLI can also override the raw lambda values. Manual tuning requires the training trade-off curve and fresh validation. This demo does not require it.

</details>

Before promotion, compare cost, quality, and latency with the `control` bucket. Set acceptable limits for your application.

For example, suppose you see 38.5% cost savings. You also see a 4.8% quality drop and a 23.4% latency increase.

Do not promote if either regression exceeds your limits.

If the current goal is `COST_EFFICIENT`, switch to `HIGH_QUALITY` and compare again. This only changes routing when the two lambda values differ.

If `HIGH_QUALITY` still misses the quality target, improve the candidate models, eval, or training traffic. Then train a new selector.

WTP does not optimize latency. If latency is too high, inspect the candidate models' latency. Remove or replace slow candidates before retraining.

If the state becomes `FAILED`, inspect the failed stage's `error_details` before retrying.

### 4d. Promote the selector to production

Promote the selector after it reaches `SHADOW`:

```bash
divyam selector update --id "$DIVYAM_SELECTOR" --to-prod
```

The promotion flags have these values:

| Flag | Value |
| --- | --- |
| `--id` | Selector ID saved in `DIVYAM_SELECTOR` |
| `--to-prod` | Boolean switch with no value; requests the `SHADOW` to `PROD` transition |

Promotion changes the selector's state from `SHADOW` to `PROD`.

It does not send traffic to the selector. It only makes the selector eligible for a traffic allocation.

Only a `SHADOW` selector can be promoted. Selectors still training or in `FAILED` are rejected.

Confirm the new state:

```bash
divyam selector get --id "$DIVYAM_SELECTOR"
```

The state should now be `PROD`.

Once a traffic allocation references a production selector, remove that allocation before retiring the selector.

### 4e. Give the selector live traffic

Update the service account's full traffic allocation:

```bash
divyam sa update --id <SERVICE-ACCOUNT-ID> \
  --traffic-allocation-config \
  '{"'"$DIVYAM_SELECTOR"'": 80.0, "selector_disabled": 10.0, "control": 10.0}'
```

The update flags have these values:

| Flag | Value |
| --- | --- |
| `--id` | Service-account ID from `divyam sa create` or your administrator |
| `--traffic-allocation-config` | Complete JSON map containing the selector ID and all other buckets |

This command replaces the previous allocation. Always include every bucket.

The percentages must total exactly 100. A numeric bucket must identify a `PROD` selector in your organization.

The three buckets now have distinct roles:

| Bucket | Behavior |
| --- | --- |
| Selector ID | Ranks candidate models, serves the top choice, and falls back after call failures |
| `selector_disabled` | Serves the application's requested model without baseline meaning |
| `control` | Serves the requested model as the held-out comparison |

Keep a `control` bucket. Without it, you cannot measure savings and quality against the original behavior.

#### Understand sticky traffic allocation

The Router hashes the `x-user-id` header to choose a bucket. The same user remains in the same bucket.

Sticky assignment keeps each user's experience consistent. It also separates the treatment and control groups.

Traffic only spreads across buckets when requests use distinct user IDs. Low traffic can produce percentages that differ from the configuration.

This is normal hash variance. It does not indicate a routing defect.

#### Ramp traffic gradually

Start with a small selector share. For example:

```bash
divyam sa update --id <SERVICE-ACCOUNT-ID> \
  --traffic-allocation-config \
  '{"'"$DIVYAM_SELECTOR"'": 20.0, "selector_disabled": 70.0, "control": 10.0}'
```

Increase the selector share after reviewing the dashboards. Move traffic from `selector_disabled`, not from `control`.

An 80/10/10 split is a reasonable later state. It keeps a measurable baseline.

Watch these dashboard measures while ramping:

| Measure | What it tells you |
| --- | --- |
| Requested vs Routed Model | Whether the selector changes the model choice |
| Blended Savings % | Cost change compared with `control` |
| Quality Retained | Eval-score comparison with `control` |

Cost and routing panels update as logs arrive. Quality panels wait for the scheduled evaluation cycle.

## Keep Divyam improving

With the selector serving traffic, three operating loops continue.

| Loop | Cadence | Trigger |
| --- | --- | --- |
| Score new traffic | Scheduled batches | Automatic |
| Retrain the selector | Periodic | You decide |
| Re-align the judges | Occasional | You decide |

### Score new traffic automatically

The Router logs the prompt, response, model, tokens, latency, and traffic bucket.

A scheduled job scores new logs with the active eval. It writes bucket-tagged results for the A/B dashboard.

No new human annotations are required for each batch. The judges already learned from your golden dataset.

Quality results can trail cost results by one evaluation cycle.

### Retrain the selector when traffic changes

Training data ages as user behavior and models change.

Watch for falling Quality Retained, lower Blended Savings, or drift from the expected routing split.

To retrain:

1. Create a new selector against fresher traffic and the same eval.
2. Wait for `SHADOW`.
3. Promote the new selector.
4. Replace the old selector ID in the traffic allocation.
5. Retire the old selector.

After removing the old selector from every allocation, run:

```bash
divyam selector update --id <OLD-SELECTOR-ID> --retire
```

Use the ID returned when you created the old selector. `--retire` takes no value and moves it to `INACTIVE`.

The Router refuses to retire a selector still referenced by a traffic allocation.

To remove a candidate model safely, follow [Safely remove a model](https://github.com/Divyam-AI/divyam-cli/wiki/Safely-Remove-a-Model).

### Re-align judges when your quality definition changes

New traffic alone does not require a new golden dataset.

Re-align when your definition of quality changes or judges drift from human judgment.

Examples include:

- Adding or reweighting a rubric dimension
- Seeing new question types absent from the golden dataset
- Finding judge scores that domain experts disagree with

Import current traces, annotate a new golden dataset, and run Refine Eval again.

The refined judges score future batches. Retrain the selector afterward because its earlier training used the old scores.

## Troubleshooting

This section covers issues seen during early setups. We will expand it as more customers complete the workflow.

### The CLI cannot find a model's pricing

`model-info create` needs pricing for every model. Use `--model-pricing-yaml` when the built-in pricing card lacks an entry.

Check that the YAML provider and model names exactly match the registration command.

### A judge fails when it runs

Confirm that **Integrations → Model Providers** contains a valid default provider. Check its endpoint, API key, and default setting.

If the judge should not use the default, edit it with the form and select another registered provider.

### The eval dimensions show unexpected scores

Check the binding order. Binding 0 must use Correctness, and binding 1 must use Understandability.

Bindings match by position. Evalm8 does not report a name mismatch.

Also review each rubric description. Judges use those descriptions as scoring instructions.

### Evalm8 cannot connect to the Router

Confirm that the connection uses the Divyam API token, not the Evalm8 API key.

For hosted Divyam, use `https://api.divyam.ai` as the base URL.

If an in-cluster demo returns `too many requests`, try the internal Router service URL:

```text
http://router-controller-prod-svc.router-controller-prod-ns/
```

Use that URL only when Evalm8 can resolve the internal Kubernetes service.

### The raw dataset has no traces

Test the Router connection first. Then check the selected date range and flow ID.

The dataset runner uses `x-flow-id=recipe-bot-dataset` in this guide. A different filter returns no demo traces.

### The dataset runner returns 502 errors

A self-hosted model may be overloaded. Run the models separately and reduce Gemma to one concurrent request.

```bash
python3 scripts/run_dataset.py --input data/recipe-questions.csv \
  --models google/gemma-4-E4B-it \
  --flow-id recipe-bot-dataset \
  --concurrency 1
```

### The dataset runner returns 429 errors

The provider is rate limiting requests. Reduce concurrency or run each model separately.

Use `--max-retries` and `--retry-backoff` to control recovery from transient limits.

### Many evaluation scores are at the bottom of the scale

Inspect the affected traces for empty or malformed model responses. Failed model calls often produce this pattern.

Fix the model failures and run the traffic batch again. Create a new raw dataset from the clean time range.

Use the flow ID to isolate the new batch if needed. The pipeline guard scores missing LLM spans; it does not remove records.

### Refine Eval cannot start

Run **Evaluate Dataset** against the raw dataset first. Refinement expects that workflow to have completed.

Also confirm that both golden train and test datasets exist.

### The golden-dataset workflow stays at Await Data Annotation

Open the Argilla task and submit every completed record. Draft annotations do not advance the workflow.

### The registered eval produces no quality scores

Confirm that `eval_name` exactly matches the Evalm8 eval. Check `eval_ref`, project, organization, and the Evalm8 API key.

Then wait for a scheduled evaluation cycle. Quality dashboards do not update on the live request path.

### Selector creation reports a missing configuration

Provide either `--extractor-strategy` or `--config-file`. This guide uses `--extractor-strategy message_history`.

### A candidate model is missing from selector training

Compare `--candidate-models` with `divyam model-info ls`. Use the exact model strings.

An unmatched model can be omitted without a clear create-time error. Verify every candidate in the selector output.

### Selector training enters FAILED

Run:

```bash
divyam selector get --id "$DIVYAM_SELECTOR"
```

`DIVYAM_SELECTOR` contains the ID saved in step 4b. Inspect **Training Metadata** for the failed stage and its `error_details`.

### Traffic does not match the configured percentages

Confirm that requests include distinct `x-user-id` values. Sticky routing cannot split one user across buckets.

With low request counts, the observed percentages can differ from the configured values. This is normal hash variance.

### Quality panels lag behind cost panels

Cost and routing data appear as requests arrive. Quality data waits for scheduled evaluation batches.

Allow one evaluation cycle before comparing Quality Retained.

### The Router refuses to retire a selector

Remove the selector ID from every service account's traffic allocation first. Then run the retire command again.

## Appendix A: How Evalm8 calculates the score

Each judge returns an integer from 1 to 5. Evalm8 maps that score to a normalized value.

| Raw score | Normalized score | General meaning |
| --- | --- | --- |
| 1 | 0.00 | Completely incorrect or incomprehensible |
| 2 | 0.25 | Mostly incorrect or mostly unclear |
| 3 | 0.50 | Partially correct or partially clear |
| 4 | 0.75 | Mostly correct or mostly clear |
| 5 | 1.00 | Fully correct or exceptionally clear |

The aggregate is the weighted average of the normalized dimension scores.

For Sous, Correctness has weight 2 and Understandability has weight 1.

The example trace scored Correctness 1 and Understandability 5. Its aggregate was:

```text
(2 × 0.00 + 1 × 1.00) ÷ 3 = 0.33
```

That result is below the `0.7` aggregate threshold. Correctness also missed its minimum raw score of 3.

Either condition is enough to fail the trace.

A pipeline guard exit records a raw score of 1. That value also normalizes to 0.00.

Judge reasoning distinguishes the guard exit from a genuine score of 1.

## Appendix B: How the eval pipeline works

A binding with one judge can omit its pipeline. Evalm8 creates a default extract-and-call pipeline.

The heuristic extractor finds the final language-model span. It uses the user's question as `query` and the reply as `response`.

It also skips the system prompt. A handwritten path such as `llm.input_messages[0]` may select the wrong message.

The explicit Sous pipeline adds three steps:

1. **Guard:** Stop when the trace contains no language-model span.
2. **Extract:** Resolve the query and response with the built-in heuristic.
3. **Call:** Send those values to the bound judge.

No ground-truth field is required. The pipeline therefore works on unannotated production traces.

The guard returns score 1 for an unusable trace. This appears as a poor answer, not as missing data.

Keep failed requests out of training datasets whenever possible.

## Appendix C: Evalm8 API status

The rubric UI is the supported creation path for this workflow.

Evalm8 also exposes this endpoint:

```text
POST /api/v1/workspace/{org_name}/{project_name}/evals/rubrics
```

It accepts the rubric JSON from step 2a.

The OpenAPI specification is available at:

```text
https://evalm8.divyam.ai/api/v1/openapi.json
```

The API currently has no documented authentication scheme. The ingress does not expose `/docs` or `/redoc`.

Use the web interface unless your Divyam administrator provides API-specific instructions.

## Appendix D: Example CLI output

These tables show the important fields returned by eval and selector commands. Timestamps and internal endpoints vary by deployment.

### Eval creation output

The CLI prints a wide table that may wrap across several lines. This appendix reformats the same fields as name-value pairs.

The value under **Id** is the eval ID that you need for selector training.

| Field | Redacted example value |
| --- | --- |
| Id | `<EVAL-ID-FROM-OUTPUT>` |
| Org Id | `<DIVYAM-ORG-ID>` |
| Service Account Id | `<SERVICE-ACCOUNT-ID>` |
| Name | Recipe Usefulness Eval |
| Granularity | `LLM_REQUEST_RESPONSE` |
| Class Name | `divyamlibs.evaluator.strategies.evalm8.evalm8_evaluation_criteria.Evalm8RequestResponseEvaluationCriteria` |
| State | `ACTIVE` |
| Is Primary | `true` |
| Created At | Deployment timestamp, such as `2026-07-19 01:55:45` |
| Class Init Config | `org=<DIVYAM-ORG-NAME>, api_key=<EVALM8-API-KEY>, project=<EVALM8-PROJECT-NAME>, base_url=https://evalm8.divyam.ai, eval_ref=latest, eval_name=Recipe Usefulness Eval` |
| Sampling Config | `{}` |

The example redacts the identifiers, organization name, project name, and Evalm8 API key. The timestamp will differ in your environment.

### Selector creation output

| Field | Redacted example value |
| --- | --- |
| Id | `<SELECTOR-ID-FROM-OUTPUT>` |
| Org Id | `<DIVYAM-ORG-ID>` |
| Service Account Id | `<SERVICE-ACCOUNT-ID>` |
| Name | `recipe-selector` |
| State | `REQUESTED` |
| Created At | Deployment timestamp, such as `2026-07-19 02:08:24` |
| Endpoint | Deployment-specific selector endpoint |
| Wtp Config | Empty until training calculates it |
| Training Metadata | Empty until training stages begin |

Training starts after the selector enters `REQUESTED`.

## Appendix E: Turn-based and session-based evals

Use this appendix when one score must cover more than one model call.

A **turn** is the work triggered by one user message. It can contain one model call or several agentic calls.

A **session** is the complete conversation. It contains one or more turns.

The score boundary is the important difference:

| Granularity | One score covers | Header behavior |
| --- | --- | --- |
| `LLM_REQUEST_RESPONSE` | One model call | No grouping headers required |
| `TURN_BASED` | Every model call in one user turn | Reuse one `x-eval-request-id` for those calls |
| `SESSION_BASED` | Every turn in one conversation | Reuse one `x-session-id` for the complete conversation |

Consider a conversation with two user turns:

- Turn 1 asks, “Plan a dinner.” The agent makes model calls A and B.
- Turn 2 asks, “Make it vegetarian.” The agent makes model call C.

The resulting evaluation units are:

| Granularity | Evaluation units | Scores produced |
| --- | --- | --- |
| `LLM_REQUEST_RESPONSE` | A, B, and C separately | Three |
| `TURN_BASED` | A and B together; C separately | Two |
| `SESSION_BASED` | A, B, and C together | One |

### Set the grouping headers

Generate opaque identifiers in your application. UUIDs work well and avoid exposing personal information.

```python
from uuid import uuid4

# Create this once when the conversation starts.
session_id = f"session-{uuid4()}"

# Create this once when the user starts a new turn.
turn_id = f"turn-{uuid4()}"

tracking_headers = {
    "x-session-id": session_id,
    "x-eval-request-id": turn_id,
}

response = client.chat.completions.create(
    model="gemini-2.5-flash",
    messages=[...],
    extra_headers=tracking_headers,
)
```

For `TURN_BASED`, send both headers for reliable grouping. Reuse both values for every model call in the current turn.

For the next user message, keep the session ID and create a new eval-request ID.

For `SESSION_BASED`, `x-session-id` defines the scored conversation. Turn IDs are optional, but they preserve the session's internal turn boundaries.

## Appendix F: Placeholder value reference

Use this reference when a command or JSON example contains an angle-bracket value.

Remove the brackets when you insert the real value.

### Divyam account and CLI values

| Placeholder | Where the value comes from |
| --- | --- |
| `<ORG-NAME>` | A recognizable organization name that you choose |
| `<ORG-ID-FROM-OUTPUT>` | Organization ID returned by `divyam org create` |
| `<SERVICE-ACCOUNT-NAME>` | An application or environment name that you choose, such as `recipe-prod` |
| `<SERVICE-ACCOUNT-ID-FROM-OUTPUT>` | Service-account ID returned by `divyam sa create` |
| `<API-TOKEN-FROM-OUTPUT>` | Divyam API token returned once by `divyam sa create` |
| `<ORG-ID>` | Organization ID shown in CLI output or supplied by your on-premises administrator |
| `<SERVICE-ACCOUNT-ID>` | Service-account ID returned by `divyam sa create` or supplied by your administrator |
| `<API-TOKEN>` | Divyam API token supplied by your on-premises Divyam administrator |
| `<CONFIG-NAME>` | A local CLI profile name that you choose, such as `recipe-app-config` |
| `<DIVYAM-ENDPOINT>` | `https://api.divyam.ai` for hosted Divyam, or the endpoint supplied by your administrator |
| `<DIVYAM-ORG-ID>` | Organization ID returned by `divyam org create` or supplied by your administrator |
| `<DIVYAM-API-TOKEN>` | Divyam API token returned by `divyam sa create` or supplied by your administrator |

### Model and application values

| Placeholder | Where the value comes from |
| --- | --- |
| `<PROVIDER-NAME>` | A short provider name that you choose, such as `google` or `vllm` |
| `<PROVIDER-BASE-URL>` | The model provider's documentation or your provider administrator |
| `<PROVIDER-API-KEY>` | The model provider account or your provider administrator |
| `<COMPLETIONS-OR-RESPONSES>` | The interface supported by the provider endpoint; this guide uses `COMPLETIONS` |
| `<MODEL-NAME-1,MODEL-NAME-2>` | Exact model identifiers from the provider, separated by commas |
| `<PRICING-YAML>` | Path to a pricing file that you create, such as `pricing.yaml` from Part 1 |
| `<YOUR-GOOGLE-API-KEY>` | The API key issued for your Google model-provider account |
| `<YOUR-VLLM-BASE-URL>` | Base URL supplied by the operator of your vLLM deployment |
| `<YOUR-VLLM-API-KEY>` | API key supplied by the vLLM operator, or a non-empty value when validation is disabled |
| `<MODEL-NAME>` | An exact provider model identifier; after registration, confirm it with `divyam model-info ls` |
| `<YOUR-OPAQUE-USER-ID>` | A stable, non-personal identifier generated or stored by your application |

### Dataset runner values

| Placeholder | Where the value comes from |
| --- | --- |
| `<PATH>` | An input or output file path that you choose |
| `<MODEL-1,MODEL-2>` | Exact registered model names shown by `divyam model-info ls` |
| `<VALUE>` | A flow identifier that you choose for the traffic batch |
| `<COLUMN=VALUE>` | A column name and matching value from your input dataset |
| `<COUNT>` | A request, concurrency, or retry limit that you choose |
| `<SECONDS>` | The retry delay that you choose, in seconds |

### Eval and selector values

| Placeholder | Where the value comes from |
| --- | --- |
| `<DIVYAM-ORG-NAME>` | Divyam organization name chosen in step 1a or supplied by your administrator |
| `<EVALM8-PROJECT-NAME>` | Active Evalm8 project containing **Recipe Usefulness Eval** |
| `<EVALM8-API-KEY>` | Evalm8 API key supplied by Divyam or your administrator |
| `<EVAL-ID-FROM-OUTPUT>` | Eval ID returned by `divyam eval create` |
| `<EVAL-ID>` | Eval ID shown in the output of `divyam eval create` |
| `<SELECTOR-ID-FROM-OUTPUT>` | Selector ID returned by `divyam selector create` |
| `<OLD-SELECTOR-ID>` | ID returned when you created the selector that you now want to retire |
| `<SELECTOR-ID>` | Selector ID shown in the output of `divyam selector create` |

---

For complete CLI reference material, see the [Divyam CLI wiki](https://github.com/Divyam-AI/divyam-cli/wiki).
