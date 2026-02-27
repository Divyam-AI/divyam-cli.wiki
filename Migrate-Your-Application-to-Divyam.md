# Migrate Your Application to Divyam

## Table of Contents

- [Phase 0 — Service Account Setup](#phase-0-service-account-setup)
- [Phase 1 — Point Your App at Divyam](#phase-1--point-your-app-at-divyam)
- [Phase 2 — Add Divyam Request Headers](#phase-2--add-divyam-request-headers)

---

Divyam is a transparent middleware proxy between your application and any LLM provider. It speaks the same OpenAI-compatible format (`/v1/chat/completions`, `/v1/responses`), so your existing application code keeps working — you only change where it sends requests and what token it presents.

Migration has three phases:
- **Phase 0 (required):** Set up your service account, register models, and configure traffic allocation.
- **Phase 1 (required):** Swap the base URL and API token. Your app works through Divyam immediately.
- **Phase 2 (recommended):** Add Divyam-specific request headers to enable sticky traffic allocation, quality evaluation, and analytics.

---

## Prerequisite
--> point to setup your account

## Add your models

## Add your evals

## add divyam request headers

## Point your app


You will need:
- `DIVYAM_TOKEN` — your service account token
- `DIVYAM_ENDPOINT` — `https://api.divyam.ai` (default; override via `-e` if self-hosted)
- Register every model your application will call using `divyam model-info create`. See [Manage Model Info](Manage-Model-Info) for the full command.
- Set the traffic-allocation config to route traffic safely during rollout — **10% to control** and **90% to selector_disabled** (Divyam proxies requests but collects no training data):
  ```bash
  divyam sa update \
    --id $DIVYAM_SA_ID \
    --traffic-allocation-config '{"control": 10.0, "selector_disabled": 90.0}' \
    -t $DIVYAM_SA_API_KEY
  ```

If Divyam is self-hosted in your organisation, contact your admin. If you are using Divyam as SaaS, email at hello@divyam.ai.

---

## Phase 1 — Point Your App at Divyam

### The Two Changes

| What | Before | After |
|------|--------|-------|
| API base URL | Your LLM provider's endpoint | `https://api.divyam.ai/v1` |
| API key / token | Your provider key (`sk-...`, etc.) | `DIVYAM_TOKEN` (service account token) |
| Model names | Unchanged | Unchanged |
| Request / response format | OpenAI-compatible JSON | Identical |

### How to Apply

Find where your application sets the LLM base URL and API key — this is typically an environment variable, a config file entry, or an SDK initializer argument. Replace both values with the Divyam equivalents. No other code changes are required.

### Verify with curl

Run this to confirm your app can reach Divyam and your token is valid:

```bash
curl https://api.divyam.ai/v1/chat/completions \
  -H "Authorization: Bearer $DIVYAM_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello, Divyam!"}]
  }'
```

> Replace `gpt-4o` with a model name you registered via `divyam model-info create`.

A successful response confirms Phase 1 is complete.

---

## Phase 2 — Add Divyam Request Headers

Adding these headers to your LLM requests unlocks Divyam's traffic allocation and analytics features.

### Header Reference

| Header | Purpose |
|--------|---------|
| `x-user-id` | A non-PII value that uniquely identifies the end user (e.g. SHA256 hash of your internal user ID). Ensures a user is consistently placed in the same traffic bucket (control or selector) across requests. |
| `x-session-id` | A unique ID for the user's session (e.g. a chat conversation). All requests sharing the same session ID land in the same bucket. Enables session-level quality evaluation by grouping all interactions in the session together. |
| `x-eval-request-id` | A unique ID for a logical turn or agent invocation — i.e. a set of LLM requests triggered by a single user action. All requests sharing this ID land in the same bucket and are passed together to the evaluator. |
| `x-divyam-traffic-allocation-override` | Force a specific routing bucket for this request. Pass `"control"` (proxy to the requested model, no training data collected), `"selector_disabled"` (proxy to the requested model, no model selection), or `"{selector_id}"` (e.g. `"7"`) to route through a specific selector. |
| `x-flow-id` | A human-readable tag for the logical flow making the request (e.g. `"intent"`, `"recommendations"`). Used for analytics and reporting — segment performance by flow. |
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

**Haystack — `OpenAIChatGenerator`**

Headers can be set at component initialization time (applied to every call) or per pipeline run:

```python
import os
from haystack.utils import Secret
from haystack.components.generators.chat import OpenAIChatGenerator

conv_id = "C1234"
eval_turn_id = "T1234"
user_id = "U1234"

# Option A — headers fixed at initialization
llm = OpenAIChatGenerator(
    api_key=Secret.from_env_var("DIVYAM_API_KEY"),
    api_base_url=os.environ.get("DIVYAM_OPENAI_BASE_URL"),
    model="gpt-4o-mini",
    http_client_kwargs={
        "headers": {
            "x-user-id": user_id,
            "x-session-id": conv_id,
            "x-eval-request-id": eval_turn_id,
        }
    },
)

# Option B — headers passed per pipeline run
extra_headers = {
    "x-user-id": user_id,
    "x-session-id": conv_id,
    "x-eval-request-id": eval_turn_id,
}

results = pipeline.run(
    {
        "retriever": {"query": question},
        "prompt_builder": {"question": question},
        "llm": {"generation_kwargs": {"extra_headers": extra_headers}},
    }
)
```

Set the required environment variables before running:

```bash
export DIVYAM_API_KEY="$DIVYAM_TOKEN"
export DIVYAM_OPENAI_BASE_URL="https://api.divyam.ai/v1"
```

**curl with Divyam headers**

```bash
curl https://api.divyam.ai/v1/chat/completions \
  -H "Authorization: Bearer $DIVYAM_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-user-id: $USER_ID" \
  -H "x-session-id: $SESSION_ID" \
  -H "x-eval-request-id: $EVAL_REQUEST_ID" \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Hello"}]}'
```

---
