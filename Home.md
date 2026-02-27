![Divyam Logo](images/divyam-logo.svg)

Divyam is an intelligent LLM routing platform. It sits between your application and your AI providers, dynamically selecting the best model per request based on quality scores, cost, and latency — no code changes needed beyond swapping your API endpoint. This wiki covers the Divyam CLI, used to configure and manage every aspect of the platform from your terminal.

## Concept Map
```
Organization
  └── Service Account ──► Model Info  (connect your AI providers)
                      ──► Selector    (intelligent model routing)
                      ──► Evaluations (custom scoring)
```
## Quickstarts
- [Divyam CLI Installation](Installation)
- [Set Up Your Account](Setup-Your-Account)
- [Onboard Your Application to Divyam](Onboard-Your-Application-to-Divyam)
- [Setup Model Routing](Setup-Model-Routing)
- [Safely Remove A Model](Safely-Remove-a-Model)

## Quicklinks

### Setting Up
- [Create Your Org](Setup-Your-Account#create-your-org)
- [Create a Service Account](Setup-Your-Account#create-a-service-account)

### Models & Routing
- [Manage Model Info](Manage-Model-Info)
- [Verify Model with Chat Completions](manage-model-info#verify-chat-completions)
- [Manage Evals](Manage-Evals)

### Resources
- [References](References)
- [Contribute](Contributing)

## Glossary

| Term | Definition |
|---|---|
| **Organization** | Top-level container for all Divyam entities — service accounts, model providers, selectors, and evaluations. |
| **Service Account** | Operational identity your app uses to access Divyam. Holds model info, selectors, and its own API key. |
| **Model Info** | Configuration that registers an AI provider (e.g., OpenAI, Anthropic) and its models under a service account. |
| **Selector** | Intelligent routing rule that automatically picks the best-performing model based on evaluation signals. |
| **Evaluation** | Custom scoring logic that measures LLM response quality; drives selector routing decisions. |
| **API Key** | Credential (prefixed `divyam-v1-`) used to authenticate requests to the Divyam API. |
| **WTP Lambda** | Willingness to Pay Lambda — controls the cost vs. quality tradeoff when the selector picks a model. Higher value → quality-focused; lower value → cost-focused. |
| **Optimization Goal** | Desired outcome for model selection: `HIGH_QUALITY` (maximize response quality) or `COST_EFFICIENT` (minimize cost). Determines which WTP lambda is applied at inference. |