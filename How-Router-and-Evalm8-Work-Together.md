# How Router and Evalm8 Work Together

Divyam is a closed loop between two products. The **Router** serves every request and logs the traffic. **Evalm8** turns that traffic into measurable quality and feeds the scores back, so the Router sends each request to the model that clears your quality bar at the best price. The loop tightens over time: quality improves, cost falls.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Inter, system-ui, sans-serif","fontSize":"14px","lineColor":"#8a8a9c"}}}%%
flowchart LR
    app["Your application"]
    models["Model providers<br/>OpenAI, Gemini, Claude, ..."]
    dash["Dashboards<br/>quality, cost, routing"]

    subgraph router["Divyam Router"]
        direction TB
        sel["Selector<br/>trained routing policy"]
        gw["OpenAI-compatible gateway"]
        sel -->|"decides the route"| gw
    end

    subgraph evalm8["Evalm8"]
        direction TB
        rub["Rubric + LLM judges"]
        scr["Score traffic"]
        gold["Golden dataset<br/>human annotation"]
        ref["Refine judges"]
        rub -->|"judges"| scr
        scr --> gold --> ref
        ref -.->|"improves"| rub
    end

    app -->|"request"| gw
    gw -->|"best model, best price"| models
    models -->|"response"| app

    gw ==>|"production traces"| scr
    scr ==>|"quality scores"| sel

    gw --> dash
    scr --> dash

    classDef rtr fill:#4f1587,stroke:#2a0b49,color:#ffffff;
    classDef evl fill:#7c3aed,stroke:#4f1587,color:#ffffff;
    classDef ext fill:#ffffff,stroke:#cdb4ee,color:#1a1a2e;
    class gw,sel rtr;
    class rub,scr,gold,ref evl;
    class app,models,dash ext;
    style router fill:#f3eefb,stroke:#cdb4ee,color:#2a0b49;
    style evalm8 fill:#f3eefb,stroke:#cdb4ee,color:#2a0b49;
```

**The loop, in two arrows:**

- **Router to Evalm8** (`production traces`): every request and response the Router handles becomes real production data that Evalm8 can score and learn from.
- **Evalm8 to Router** (`quality scores`): Evalm8's rubric and judges score that traffic, and the scores train the Router's selector to pick the best model per request.

Human annotation (the golden dataset) and judge refinement keep sharpening the quality signal, so routing decisions get better the longer the loop runs.

Ready to set it up? Follow the [Router + Evalm8 Integration](Router-and-Evalm8-Integration) walkthrough.
