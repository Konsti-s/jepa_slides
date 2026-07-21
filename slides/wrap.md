## What to take home

* **Predict in representation space** — not pixels, not tokens.
* The encoder is free to **drop what it can't predict** → less pressure to hallucinate detail.
* The **thin predictor** forces the encoder to learn structure worth predicting from.
* Predictive embeddings encode **dynamics** — enough to *plan*, not just retrieve.

> JEPA trains the world model **directly**, in latent space.

---

## Honest scorecard

<div style="display: flex; margin-top: 30px;">
<div style="flex: 1; margin-right: 20px;">

**Strong & real**
* Vision representations
* Video → world models
* Zero-shot robot planning
* Principled training (LeJEPA)

</div>
<div style="flex: 1;">

**Promising but early**
* JEPA objectives for LLMs
* Beating token prediction on text
* Scaling the LLM results up

</div>
</div>

> Not a moonshot claim — a **direction**. The vision half already delivers; the LLM half is a live experiment worth watching.

---

## Thanks — questions?

> "The world model is the point. The tokens are just how it talks."

