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

## The villain: representation collapse

There's a trivially "perfect" cheat:

```
   Encoder(everything) = [7, 7, 7, ..., 7]   → prediction is always right → loss 0 → useless
```

**The fix (I-JEPA / V-JEPA):** break the symmetry.
* Target encoder = a slow **moving average (EMA)** of the online encoder
* **Stop-gradient** on the target side — the teacher isn't allowed to chase the student
* No contrastive negatives needed

> Much of the *art* of designing a V-JEPA is just: **stop it from collapsing.**


---

## V-JEPA — add time

*Revisiting Feature Prediction for Learning Visual Representations from Video (Meta, 2024)*

* Mask big **spatio-temporal tubes** — whole regions across *all* frames (~90% masked).
* You can't cheat by copying a neighbouring frame → the encoder is forced to model **motion and change over time**.
* Predict features, not pixels → ~2× cheaper to train.

**Payoff:** on fine-grained motion tasks, V-JEPA beats billion-parameter *image* models by **+21 points** — because static image features simply don't encode "what happens next."

> Images → *what is this?*  Video → *what happens next?* That's dynamics.

