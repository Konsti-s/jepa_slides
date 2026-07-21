## Out of the lab: medical imaging

*NeuroVFM / Vol-JEPA — "Health system learning achieves generalist neuroimaging models" (Nature Medicine, 2026)*

* Extend JEPA to **3D scans** (Vol-JEPA): predict masked *volume* regions in latent space.
* Trained on **5.24M uncurated clinical MRI/CT volumes** — no labels, no radiology reports, straight from the hospital archive.
* Latent prediction abstracts away scanner/acquisition noise instead of memorizing it.

> *Reportedly* beats GPT-5 on critical-findings triage (≈93% vs 71% balanced accuracy) — at a fraction of the cost & carbon.


---

## Same recipe, many modalities

The pattern — *encode, mask, predict in latent space, don't collapse* — travels:

* 🖼️ **Images** — I-JEPA
* 🎬 **Video / world models** — V-JEPA, V-JEPA 2
* 🤖 **Robotics** — action-conditioned planning
* 🩻 **Medical 3D** — Vol-JEPA
* 🗣️ **Audio, time-series, point clouds** — a growing zoo of "*-JEPA" papers

> One idea, retargeted. That's usually the sign of a real idea.
