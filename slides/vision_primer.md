## I-JEPA — the idea on images

*Self-Supervised Learning from Images with a JEPA (Meta AI, 2023)*

```
   ┌─────────────────────────────┐
   │  █████        ??? ← target  │   1. Take ONE image
   │  █████                      │   2. Encode a big CONTEXT block (█)
   │        ???  ← target        │   3. Predict the *representations*
   │                     ???     │      of masked TARGET blocks (???)
   └─────────────────────────────┘   4. Loss lives in embedding space
```

* Predict **embeddings** of masked blocks — never pixels.
* Predictor is told *where* to predict (position of each target).
* More semantic & far cheaper than reconstructing pixels (MAE): ViT-H/14, ImageNet linear-probe ~79%, trained in **&lt;72h on 16 GPUs**.

> "Predict the missing *meaning*, not the missing *pixels*."


---

## V-JEPA — add time

*Revisiting Feature Prediction for Learning Visual Representations from Video (Meta, 2024)*

<img src="images/V-JEPA.png" style="width: 30%; height: auto; margin: 12px auto; display: block;">

* Mask big **spatio-temporal tubes** — whole regions across *all* frames (~90% masked).
* You can't cheat by copying a neighbouring frame → the encoder is forced to model **motion and change over time**.
* Predict features, not pixels → ~2× cheaper to train.

**Payoff:** on fine-grained motion tasks, V-JEPA beats billion-parameter *image* models by **+21 points** — because static image features simply don't encode "what happens next."

> Images → *what is this?*  Video → *what happens next?* That's dynamics.

