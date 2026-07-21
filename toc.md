# JEPA — Talk TOC

A talk about JEPA for an internal Mayflower dev audience (relaxed, ~15–45 min).
Arc: **vision-first (the honest, chronological primer) → close the arc to LLMs.**
Split ≈ 60/40 vision-to-LLM by minutes.

---

## 0. Hook (2 min)
- Open on the pain the audience knows: LLMs hallucinate, "look coherent" but fail hard logic, trained on text stochastics where world-knowledge is a *side effect* of predicting tokens.
- Frame the question: *what if we trained the world model directly, instead of as a byproduct of next-token prediction?* That's JEPA.

## 1. The core idea, intuitively (4–5 min)
- Embeddings you know (contrastive / RAG): a *static* "how close is A to B" snapshot.
- Predictive embeddings: trained so a *thin transition function (the predictor)* can move you from one state's vector to another. Encodes **dynamics**, not just proximity.
- The one-sentence mechanism: *predict in representation space, not pixel/token space* → the encoder is free to throw away what it can't predict (no forced hallucinated detail).
- LeCun's framing as the anchor (foundation paper), kept to one slide.

## 2. Vision primer — make it concrete (6–8 min)  *(strong ground)*
- **I-JEPA**: predict embeddings of masked image blocks. Thin predictor → smart encoder.
- **The collapse aside** (1–2 sentences, intuitive): the whole art is stopping the model cheating by outputting a constant — solved with EMA teacher + stop-gradient. *"Much of designing a V-JEPA is fighting collapse."*
- **V-JEPA**: add time. Whole-tube masking forces motion/causality → big win on "what happens next" tasks static image models can't do.

## 3. Payoff — from representation to world model (5–6 min)
- **V-JEPA 2**: the embedding becomes a *world model you can plan in* — specify a goal as an image embedding, plan actions to reach it, zero-shot on real robots. The "it actually plans" moment.
- **Collapse, solved properly (LeJEPA beat, compressed — 1 slide)**: bag-of-tricks → one principled idea (force embeddings into a known shape). Mention LeWorldModel in a half-sentence: "this even trains world models end-to-end from pixels."

## 4. Closing the arc → LLMs (7–9 min)  *(the part they came for; strong ground)*
- The thesis restated: next-token loss only *indirectly* trains logic; can we add a JEPA-style objective that trains the world model directly?
- **LLM-JEPA**: keep next-token loss, *add* a latent-prediction term (Text↔Code views). Punchline: *"a good next-token predictor is NOT a good JEPA"* — the token loss leaves structure unlearned.
- **STP (Semantic Tube Prediction)**: show how *simple* the added loss is (one line: make the hidden-state path locally straight; `1 − cos` of consecutive steps). Money graph: token loss plateaus while the geometry loss keeps falling.
- **Skeptic sidenote (1–2 sentences on a slide)**: a JPMorgan audit found these aux losses reshape geometry but don't reliably move task accuracy unless the change reaches the output — honest "still early / unproven at scale."

## 5. Where it's going / applications (3–4 min)
- **Health**: NeuroVFM / Vol-JEPA — JEPA on millions of uncurated clinical MRI/CT scans, *reportedly* competitive with / beating GPT-5 on triage. The "outside the lab" beat.
- Breadth one-liner: robotics, video, audio, time-series — same recipe.

## 6. Wrap (2 min)
- JEPA = train the world model directly, in latent space, and refuse to hallucinate detail you can't predict.
- Honest close: vision results are strong and real; the LLM transfer is promising but early. Not a moonshot — a direction.

---

## Time knobs
- **→ 15 min:** cut §3's world-model depth to one slide, drop the health slide, compress §4 to just STP.
- **→ 45 min:** expand §2 (walk the I-JEPA masking diagram), expand §3 (the planning loop + LeJEPA collapse detail), let §4 breathe with the STP ablations and Q&A.

## Sources
All paper summaries live in `./claude_research/`. Core sources by section:
- §1: `foundational_BZ5a1r` (LeCun, *A Path Towards Autonomous Machine Intelligence*)
- §2: `2301.08243` (I-JEPA), `vjepa_WFYbBOEOtv` (V-JEPA)
- §3: `2506.09985` (V-JEPA 2), `2511.08544` (LeJEPA), `2603.19312` (LeWorldModel)
- §4: `2509.14252` (LLM-JEPA), `2602.22617` (STP), `2605.15394` (skeptic / JEPA audit)
- §5: `neurovfm_voljepa` (NeuroVFM / Vol-JEPA)
