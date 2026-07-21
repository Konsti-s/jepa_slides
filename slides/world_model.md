## V-JEPA 2 — the embedding *plans*

*V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning (Meta, 2025)*

* Pretrain on **1M+ hours** of internet video (~1B-param encoder).
* Then freeze it and train a small **action-conditioned** predictor on just **62 hours** of robot video:

```
   state_t  +  action_t   ──▶ [ predictor ] ──▶  predicted state_(t+1)   (all in latent space)
```

* **Planning = search for actions** whose predicted future embedding lands closest to a **goal image's** embedding.

> Give it a photo of the goal. It imagines futures in embedding space and picks the actions that get there.

---

## V-JEPA 2 — zero-shot on real robots

* Same weights, **two different labs**, real Franka arms, plain single-camera RGB — no per-environment tuning.
* Pick-and-place a cup: **~80% success**, vs a 7B pixel-generating world model (Cosmos) at **0%**.
* Plans in **~16 seconds** per action vs Cosmos' ~4 minutes.

> You don't need to *render* the future to plan through it. Predicting the *representation* is enough — and far cheaper.


---

## Collapse, solved properly (the LeJEPA turn)

For years, not-collapsing meant a **bag of tricks**: EMA teachers, stop-gradients, momentum & temperature schedules, output whitening. Fragile, poorly understood.

**LeJEPA (Balestriero & LeCun, 2025)** asks: what *should* the embedding distribution be?

* Answer (with a proof): an **isotropic Gaussian** — spread evenly in every direction, no wasted dimensions.
* Just **regularize toward that shape** (one term, ~50 lines, one knob). Collapse becomes impossible *by construction* — no teacher/student tricks.

> Before: 5+ interacting hacks nobody fully understood. After: one principled objective.

And it extends to world models: *LeWorldModel (2026)* trains one end-to-end from raw pixels with just **two loss terms**.
