## JEPA

### Joint Embedding Predictive Architecture

> Can we train a model's **world model** directly — instead of hoping it falls out of next-token prediction?

---

## The itch we all feel

LLMs are trained to predict the **next token**. World knowledge and "reasoning" are *emergent side effects* — not the training objective.

* They must always emit a concrete token → a built-in pressure to **hallucinate** something plausible.
* Output looks coherent, but often doesn't survive hard logical dissection — especially where training data is thin.
* Most of the training signal is spent on **surface detail** that doesn't matter for meaning.

> The world model is a byproduct. What if it were the *target*?
