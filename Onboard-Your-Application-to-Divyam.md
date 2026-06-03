# Onboard Your Application to Divyam

## Table of Contents

- [Prerequisite](#prerequisite)
- [Add Your Models](#add-your-models)
- [Add Your Evals](#add-your-evals)
- [Add Divyam Request Headers (optional)](#add-divyam-request-headers-optional)
- [Integrate Your App with Divyam](#integrate-your-app-with-divyam)

---

## Prerequisite

Before proceeding, export your connection details as environment variables:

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
> divyam config use <config-name>
> ```
> See [Manage CLI Configuration](Config) for details. Once activated, the CLI picks up all stored values automatically.

If you do not have these values, complete [Setup Your Account](Setup-Your-Account) first.

---

## Add Your Models

Register every model your application will call with Divyam. Divyam uses these registrations to route and proxy requests to the correct provider.

Before the running the below command, you should have file containing model pricing details such as [mock-model-pricing.yaml](utils/mock-model-pricing.yaml). Add the pricing details of your model and provide the file during model-info creation

```bash
divyam model-info create \
  --provider-name openai \
  --provider-base-url <provider url> \
  --provider-api-key <provider key> \
  --model-names gpt-4.1,gpt-4.1-mini,gpt-4.1-nano,o4-mini \
  --model-pricing-yaml <path-to-model-pricing-yaml-file>
```

> The `--provider-api-key` flag can be omitted to be prompted interactively.

> **Fine-tuned models:** Use `<fine-tuned-name>:<base-model-name>` in `--model-names` to associate a fine-tuned model with its base model (model names must not contain colons).
> Example: `--model-names <fine-tuned-model-name>:<base-model-name>`
> You can also set or change the base model later: `divyam model-info update --id <model-info-id> --base-model-name <base-model-name>`

> **Google Gemini:** See [Gemini model info (`model-info create`)](https://github.com/Divyam-AI/divyam-cli/blob/main/docs/gemini-model-info.md) for AI Studio, Vertex SA key, Vertex ADC, and impersonation (WIF) examples.

> See [Manage your LLM Models](Manage-your-LLM-models) for disable/enable and full reference.

---

## Add Your Evals

Evaluations define custom scoring logic that measures the quality of LLM responses. Divyam uses these scores to improve model routing decisions.

Each evaluation is scoped to a granularity level that determines which LLM calls are grouped and passed to your evaluator together:

| Granularity | When to Use | Required Header on LLM Calls |
|---|---|---|
| `LLM_REQUEST_RESPONSE` | Each LLM request-response pair is scored individually. Recommended for best quality signals. | _(none)_ |
| `SESSION_BASED` | All LLM requests within a session (e.g. a chat conversation) are scored together at session end. | `x-session-id` |
| `TURN_BASED` | All LLM requests triggered by a single agent input are scored together. For agentic flows where one user action causes multiple LLM calls. | `x-eval-request-id` |

**Request-response level**:

```bash
divyam eval create \
  --name "response-quality" \
  --granularity LLM_REQUEST_RESPONSE \
  --class-name "com.mycompany.ResponseQualityEvaluator" \
  --state ACTIVE
  --is-primary true
  --class-init-config '{"judge_model_provider_id":<model-provider-id>}'
```

**Session level** (requires `x-session-id` on LLM calls):

```bash
divyam eval create \
  --name "session-quality" \
  --granularity SESSION_BASED \
  --class-name "com.mycompany.SessionQualityEvaluator" \
  --state ACTIVE
  --is-primary true
  --class-init-config '{"judge_model_provider_id":<model-provider-id>}'
```

**Turn level** (requires `x-eval-request-id` on LLM calls):

```bash
divyam eval create \
  --name "agent-turn-quality" \
  --granularity TURN_BASED \
  --class-name "com.mycompany.AgentTurnEvaluator" \
  --state ACTIVE
  --is-primary true
  --class-init-config '{"judge_model_provider_id":<model-provider-id>}'
```

> At least one evaluation must be designated as primary. See [Manage Evals](Manage-Evals) for how to set an eval as primary and for full management.

---

## Add Divyam Request Headers (optional)

Adding these headers to your LLM requests enables sticky traffic allocation, quality evaluation grouping, and analytics.

> **Note:** If you created a `SESSION_BASED` eval, you **must** pass `x-session-id` on every LLM call in that session. If you created a `TURN_BASED` eval, you **must** pass `x-eval-request-id` on every LLM call in that turn. `LLM_REQUEST_RESPONSE` evals require no additional headers.

### Header Reference

| Header | Purpose |
|--------|---------|
| `x-user-id` | A non-PII value that uniquely identifies the end user (e.g. SHA256 hash of your internal user ID). Ensures a user consistently lands in the same traffic bucket across requests. |
| `x-session-id` | A unique ID for the user's session (e.g. a chat conversation). All requests sharing the same session ID land in the same bucket. Required for `SESSION_BASED` evals. |
| `x-eval-request-id` | A unique ID for a logical turn or agent invocation — all LLM requests triggered by a single user action. All requests sharing this ID are evaluated together. Required for `TURN_BASED` evals. |
| `x-divyam-traffic-allocation-override` | Force a specific routing bucket. Pass `"control"` (proxy to requested model, no training data), `"selector_disabled"` (proxy, no model selection), or `"{selector_id}"` (e.g. `"7"`) to route through a specific selector. |
| `x-flow-id` | A human-readable tag for the logical flow (e.g. `"intent"`, `"recommendations"`). Used for analytics and reporting. |
| `traceparent` | W3C [Trace Context](https://www.w3.org/TR/trace-context/#traceparent-header) header. Links Divyam request logs to your tracing system. |

### Code Examples

**Python — `openai` SDK**

```python
extra_headers = {
    "x-user-id": user_id,           # e.g. hashlib.sha256(b"user-123").hexdigest()
    "x-session-id": session_id,     # e.g. "sess-abc-456"
    "x-eval-request-id": turn_id,   # e.g. "turn-789" (for agentic flows)
}

response = client.chat.completions.create(
    model=model_name,
    messages=messages,
    extra_headers=extra_headers,
)
```

**curl**

```bash
curl https://api.divyam.ai/v1/chat/completions \
  -H "Authorization: Bearer $DIVYAM_API_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-user-id: $USER_ID" \
  -H "x-session-id: $SESSION_ID" \
  -H "x-eval-request-id: $EVAL_REQUEST_ID" \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Hello"}]}'
```

---

## Integrate Your App with Divyam

Divyam is OpenAI-compatible — only two things change in your application:

| What | Before | After |
|------|--------|-------|
| API base URL | Your LLM provider's endpoint | `https://api.divyam.ai/v1` |
| API key / token | Your provider key (`sk-...`, etc.) | `DIVYAM_API_TOKEN` (service account token) |
| Model names | Unchanged | Unchanged |
| Request / response format | OpenAI-compatible JSON | Identical |

Find where your application sets the LLM base URL and API key — typically an environment variable, config file, or SDK initializer — and replace both with the Divyam equivalents.

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.divyam.ai/v1",
    api_key="divyam-v1-*****"
)
```


### Traffic Allocation (Optional)

Divyam applies a default traffic allocation automatically — 10% to `control` and 90% to `selector_disabled`. This routes traffic through Divyam (enabling observability) without activating model selection, giving you a safe rollout window.

Each bucket has distinct behaviour:

| Bucket | Behaviour | Training data collected? | Selector active? |
|---|---|---|---|
| `control` | Proxied to requested model as-is | No | No |
| `selector_disabled` | Proxied to requested model; evals run | Yes | No |
| `{selector_id}` | Selector picks the model | No | Yes |

No action is needed. To customize the allocation:

```bash
divyam sa update \
  --traffic-allocation-config '{"control": 10.0, "selector_disabled": 90.0}'
```

### Verify

```bash
curl https://api.divyam.ai/v1/chat/completions \
  -H "Authorization: Bearer $DIVYAM_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello, Divyam!"}]
  }'
```

> Replace `gpt-4o` with a model name you registered via `divyam model-info create`.

A successful response confirms your application is connected to Divyam.
