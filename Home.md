![Divyam Logo](images/divyam-logo.svg)

Divyam CLI is the command line tool to manage and configure Divyam and verify Divyam installations. This CLI lets you configure everything: organizations, users, service accounts, model providers, intelligent model selectors, evaluations, and chat directly from your terminal.

**Concept map:**
```
Organization
  └── Service Account ──► Model Info  (connect your AI providers)
                      ──► Selector    (intelligent model routing)
                      ──► Evaluations (custom scoring)
```
**Quicklinks**
- [Installation](Installation)
- [References](References)
- [Contribute](Contributing)

**Quickstarts**
- [Create an Organization](Create-Org)
- [Create a Service Account](Create-Service-Account)
- [Manage Model Info](Manage-Model-Info)
- [Manage model selectors](Manage-Model-Selector)
- [Verify chat completions](Getting-Started)

**User Flows**
- [Onboard to Divyam](Onboard-to-Divyam)
- [Monitor Agent Performance](Monitor-Agent-Performance)

## Glossary

| Term | Definition |
|---|---|
| **Organization** | Top-level container for all Divyam entities — service accounts, model providers, selectors, and evaluations. |
| **Service Account** | Operational identity your app uses to access Divyam. Holds model info, selectors, and its own API key. |
| **Model Info** | Configuration that registers an AI provider (e.g., OpenAI, Anthropic) and its models under a service account. |
| **Selector** | Intelligent routing rule that automatically picks the best-performing model based on evaluation signals. |
| **Evaluation** | Custom scoring logic that measures LLM response quality; drives selector routing decisions. |
| **API Key** | Credential (prefixed `divyam-v1-`) used to authenticate requests to the Divyam API. |