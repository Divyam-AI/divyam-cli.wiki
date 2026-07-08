# How Router and Evalm8 Work Together

Divyam is a closed loop between two products. The **Router** serves every request and logs the traffic. **Evalm8** turns that traffic into measurable quality and feeds the scores back, so the Router sends each request to the model that clears your quality bar at the best price. The loop tightens over time: quality improves, cost falls.

![Divyam Router and Evalm8 closed loop. The Router routes each request to the best model at the best price and logs the traffic. Evalm8 scores that traffic into measurable quality and feeds the scores back to train the Router's selector.](images/router-evalm8-loop.svg)

**The loop, in two arrows:**

- **Router to Evalm8** (`production traces`): every request and response the Router handles becomes real production data that Evalm8 can score and learn from.
- **Evalm8 to Router** (`quality scores`): Evalm8's rubric and judges score that traffic, and the scores train the Router's selector to pick the best model per request.

Human annotation (the golden dataset) and judge refinement keep sharpening the quality signal, so routing decisions get better the longer the loop runs.

Ready to set it up? Follow the [Router + Evalm8 Integration](Router-and-Evalm8-Integration) walkthrough.
