## Two kinds of embedding

<div style="display: flex; margin-top: 30px;">
<div style="flex: 1; margin-right: 20px;">

**Static embedding**
*(contrastive / the RAG kind)*
* Answers: *"how close is A to B?"*
* A **snapshot** — a geometry of similarity
* Trained to pull similar things together, push dissimilar apart
* Nothing about *dynamics* or *cause → effect*

</div>
<div style="flex: 1;">

**Predictive embedding**
*(the JEPA kind)*
* A **thin predictor** must map one state's vector → another state's vector
* So the space has to encode *"what follows what"*
* Encodes **dynamics**, not just proximity
* A close cousin — but a completely different space

</div>
</div>

> Same word — "embedding" — but a static map vs. a space you can *move through*.


---

## The one trick: predict in representation space

```
   x  ──▶ [ Encoder ] ──▶  s_x ──▶ [ Predictor ] ──▶  ŝ_y
                                       (thin)            │
                                                         │  loss =
   y  ──▶ [ Encoder ] ──▶  s_y ────────────────────▶  distance(s_y, ŝ_y)
```

* Don't predict pixels. Don't predict tokens. Predict the **encoded representation** of the missing / future part.
* The target encoder is free to **throw away whatever it can't predict** (noise, exact texture).
* So there's nothing forcing the model to hallucinate detail it doesn't actually know.

> Generative models must reconstruct *everything* → they hedge and blur. JEPA is allowed to say "that part is unpredictable" and move on.

---

## Why the predictor is kept *thin*

The predictor is deliberately small — much smaller than the encoder.

* If the predictor can't do the heavy lifting, the **encoder** is forced to produce vectors that are already easy to predict from.
* "Make prediction easy for a dumb transition function" → pressures the encoder into genuinely useful, abstract structure.

> The thin predictor isn't a detail — it's the *forcing function* that makes the encoder smart.

