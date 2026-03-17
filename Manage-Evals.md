# Manage Evals

## Table of Contents

- [Prerequisites](#prerequisites)
- [How Evaluations Work](#how-evaluations-work)
- [Create an Evaluation](#create-an-evaluation)
- [View Your Evaluations](#view-your-evaluations)
- [Update an Evaluation](#update-an-evaluation)

---

## Prerequisites

Complete the onboarding steps before managing evaluations. Follow [Onboard Your Application to Divyam](Onboard-Your-Application-to-Divyam).

Before proceeding, export your connection details:

```bash
export DIVYAM_SA_ID=<your service account id>
export DIVYAM_API_TOKEN=<your service account api token>
```

Once these are set, the corresponding flags can be omitted from all CLI commands below.

> **Tip:** Instead of exporting these values each session, you can save them as a named config:
> ```bash
> divyam config set -c <config-name> -s $DIVYAM_SA_ID -t $DIVYAM_API_TOKEN
> divyam config use <config-name>
> ```
> See [Manage CLI Configuration](Config) for details. Once activated, the CLI picks up all stored values automatically.

---

## How Evaluations Work

Evaluations define custom scoring logic that measures the quality of LLM responses. Divyam uses these scores to improve model selector routing decisions.

Each evaluation is scoped to a granularity level that controls which LLM calls are grouped and passed to your evaluator together:

| Granularity | When to Use | Required Header on LLM Calls |
|---|---|---|
| `LLM_REQUEST_RESPONSE` | Each LLM request-response pair is scored individually. Recommended for best quality signals. | _(none)_ |
| `SESSION_BASED` | All LLM requests within a session (e.g. a chat conversation) are scored together at session end. | `x-session-id` |
| `TURN_BASED` | All LLM requests triggered by a single agent input are scored together. For agentic flows where one user action causes multiple LLM calls. | `x-eval-request-id` |

> **Note:** At least one evaluation must be designated as primary. Divyam uses the primary evaluator as the main signal for routing decisions.

> See [Onboard Your Application to Divyam](Onboard-Your-Application-to-Divyam) for how to pass `x-session-id` and `x-eval-request-id` from your application code.

---

## Create an Evaluation

**Request-response level** — scores each LLM call individually (recommended):

```bash
divyam eval create \
  --name "response-quality" \
  --granularity LLM_REQUEST_RESPONSE \
  --class-name "com.mycompany.ResponseQualityEvaluator" \
  --state ACTIVE
```

**Session level** — scores the full conversation at session end (requires `x-session-id` on LLM calls):

```bash
divyam eval create \
  --name "session-quality" \
  --granularity SESSION_BASED \
  --class-name "com.mycompany.SessionQualityEvaluator" \
  --state ACTIVE
```

**Turn level** — scores all LLM calls from a single agent input together (requires `x-eval-request-id` on LLM calls):

```bash
divyam eval create \
  --name "agent-turn-quality" \
  --granularity TURN_BASED \
  --class-name "com.mycompany.AgentTurnEvaluator" \
  --class-init-config '{"threshold": 0.8, "metric": "accuracy"}' \
  --state ACTIVE
```

---

## View Your Evaluations

List all evaluations for a service account:

```bash
divyam eval ls
```

Get details of a specific evaluation:

```bash
divyam eval get --id <eval-id>
```

---

## Update an Evaluation

**Set as primary** — designate this eval as the primary evaluator:

```bash
divyam eval update --id <eval-id> --is-primary true
```

**Deactivate:**

```bash
divyam eval update --id <eval-id> --state INACTIVE
```

**Reactivate:**

```bash
divyam eval update --id <eval-id> --state ACTIVE
```
