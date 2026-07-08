![Divyam Logo](images/divyam-logo.svg)

Divyam is an intelligent LLM routing platform. It sits between your application and your AI providers, dynamically selecting the best model per request based on quality scores, cost, and latency, with no code changes needed beyond swapping your API endpoint. This wiki covers the Divyam CLI, used to configure and manage every aspect of the platform from your terminal.

## Terminology
```
Organization
  └── Service Account ──► Model Info  (connect your AI providers)
                      ──► Selector    (intelligent model routing)
                      ──► Evaluations (custom scoring)
```
| Term | Definition |
|---|---|
| **Organization** | Top-level container for all Divyam entities, service accounts, model providers, selectors, and evaluations. |
| **Service Account** | Operational identity your app uses to access Divyam. Holds model info, selectors, and its own API key. |
| **Model Info** | Configuration that registers an AI provider (e.g., OpenAI, Anthropic) and its models under a service account. |
| **Selector** | Intelligent routing rule that automatically picks the best-performing model based on evaluation signals. |
| **Evaluation** | Custom scoring logic that measures LLM response quality, which drives selector routing decisions. |
| **API Key** | Credential (prefixed `divyam-v1-`) used to authenticate requests to the Divyam API. |
| **WTP Lambda** | Willingness to Pay Lambda that controls the cost vs. quality tradeoff when the selector picks a model. Higher value → quality-focused, lower value → cost-focused. |
| **Optimization Goal** | Desired outcome for model selection: `HIGH_QUALITY` (maximize response quality) or `COST_EFFICIENT` (minimize cost). Determines which WTP lambda is applied at inference. |


## Getting Divyam Services

Divyam is available in two deployment models:

- **Self-managed deployment**: you or your team can host and operate the Divyam infrastructure on-premise or in a private cloud using the [official deployment guide](https://github.com/Divyam-AI/divyam-deployment/tree/main). After a successful deployment, you can start with [Set Up Your Account](Setup-Your-Account).
- **Fully managed cloud deployment**: Divyam is hosted and managed for you. Contact [hello@divyam.ai](mailto:hello@divyam.ai) to get access. 

Once onboarded, you can start directly from [CLI Installation](Installation).

## Guides

Understand the platform, then walk through it end to end.

- [How Router and Evalm8 Work Together](How-Router-and-Evalm8-Work-Together): the closed loop, in one diagram.
- [Router + Evalm8 Integration](Router-and-Evalm8-Integration): onboard, build an eval in Evalm8, register it on the router, and route on quality.

## Quickstarts
- [Set Up Your Account](Setup-Your-Account)
- [Divyam CLI Installation](Installation)
- [Onboard Your Application to Divyam](Onboard-Your-Application-to-Divyam)
- [Setup Model Routing](Setup-Model-Routing)
- [Safely Remove A Model](Safely-Remove-a-Model)
- [Access your Dashboards](Access-your-Dashboards)

## Quicklinks

#### Setting Up
- [Create Your Org](Setup-Your-Account#create-your-org)
- [Create a Service Account](Setup-Your-Account#create-a-service-account)

#### Models & Evals
- [Manage your LLM Models](Manage-your-LLM-Models)
- [Manage Evals](Manage-Evals)

#### CLI Configuration
- [Manage CLI Configs](Config)

#### Resources
- [Test with Chat Completions](manage-your-llm-models#verify-chat-completions)
- [Contributing to CLI](Contributing-to-CLI)


