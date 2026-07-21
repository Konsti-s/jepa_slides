## Closing the arc: back to LLMs

The vision story works. So the obvious question:

> Can we bolt a JEPA-style objective onto an LLM — to train the world model *directly*, alongside next-token prediction?

The recipe won't be "replace tokens." It'll be: **keep the token loss, add a prediction-in-latent-space term.**


---

## LLM-JEPA — two views of the same idea

*LLM-JEPA: LLMs Meet JEPA (Huang, LeCun, Balestriero, 2025)*

Many datasets give you **the same knowledge in two forms** — e.g. a description and its code:

```
  Text:  "match a digit followed by one or more letters"
  Code:  \d[a-zA-Z]+
```

Add a term that says: *the predicted embedding of the **Text** should match the embedding of the **Code**.*

```
  Loss  =  next-token loss        +   λ · distance( Pred(Enc(Text)), Enc(Code) )
           └── generate as usual ──┘   └──── new: predict meaning in latent space ────┘
```

> Regex accuracy 57% → 71%. And it resists overfitting. Cost: ~2× training compute.



---

## STP — how simple the extra loss can be

*Semantic Tube Prediction: Beating LLM Data Efficiency with JEPA (Huang, LeCun, Balestriero, 2026)*

No paired data. Just look at the trajectory of hidden states as the model reads a sequence, and **keep it locally straight**:

```
  pick three positions   s  <  r  <  t
  L_STP  =  1 − cos(  h_t − h_r ,  h_r − h_s  )
            └── are two consecutive "steps" pointing the same way? ──┘

  Total loss  =  next-token loss  +  λ · L_STP
```

* One extra line. One hyperparameter. **Zero inference cost** (training-only).
* The JEPA predictor here collapses to the **identity** — you're just regularizing the *geometry* of thought.

> Make the path of hidden states go in a straight-ish line. That's the whole objective.

--

## STP - efficient?

As training proceeds:

* the **next-token loss plateaus** …
* … while the **geometry loss keeps falling.**

Two different signals. Cross-entropy is done learning; there's still structure to capture.

> Headline: matches full-data accuracy with up to **16× less data** — on one (synthetic) task.

**Aside — diffusion LLMs make it cheaper.** *DLLM-JEPA (2026)* ports the same latent-prediction loss onto masked-**diffusion** language models. Since they're already masked denoisers, the two "views" fall out of the noise schedule for free — no paired data, and only ~⅓ extra compute.

--

## The finding

They trained a plain LLM and *watched* the JEPA term without optimizing it:

* Minimizing next-token loss does **not** minimize the JEPA term.
* Two models with near-identical token-loss curves — but very different accuracy.

> "A good next-token predictor is **not** a good JEPA."

Translation: the token objective leaves real structure **unlearned**. There's signal it simply doesn't capture. The accuracy gap comes from the added term, *not* from better token prediction — proof that cross-entropy alone leaves world-model structure on the table.


--

## The anti-finding

> A careful audit (JPMorgan, 2026) bolted **22** such latent-prediction losses onto LLM fine-tuning. They reliably reshaped the geometry — but **none reliably moved task accuracy.**

The catch: a better internal representation only helps if the change **reaches the output** (the final token choice). For planning/robotics it enters directly; for autoregressive text it only sneaks in through the last softmax.

> Verdict for LLMs: promising direction, **not proven at scale.** 
