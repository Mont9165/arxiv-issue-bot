# LLM Memory After Source Revocation: Claim Persistence and Targeted Invalidation in RAG

- arXiv ID: `2612.12564v1`
- Authors: Chuhong Xu, Bo Su, Ziyao Chen, Ruiyang Xu, Shimeng Dai, Xinyu Qiu
- Published: 2026-12-08
- Primary category: `cs.CL`
- Categories: `cs.CL`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.12564v1) | [pdf](https://arxiv.org/pdf/2612.12564v1)

## Abstract

In retrieval-augmented generation, cached answers and model-written notes can serve queries after source withdrawal. Large language model (LLM) memory writing changes which retrieved claims survive this withdrawal and what recovery must remove. We compare memory transformations and writer models on fixed input answers. On public question-answering inputs, two human annotators find that Claude Haiku rewriting leaves fewer planted claims than deterministic extraction while discarding more initially correct content. Paired input-to-memory comparisons reveal losses concealed by final correctness totals, as gains on other inputs offset some discarded answers. On a fixed subset, replacing Claude Haiku with GPT-5.6 Sol under the same correction-capable prompt increased target retention from 10/43 to 36/43 under the primary annotator. The second annotator confirmed the increase. On 200 newly assigned facts, the same Haiku prompt omits the supplied value from most outputs for both valid and invalid inputs. Human later-answer labels associate retained claims with subsequent adoption after withdrawal. A prototype records generation-time dependencies to compare recovery policies over the same stored state. In offline replay of fixed queries, full cascade invalidates all recorded descendants of revoked sources, including useful notes. Screening those descendants with a content detector preserves more useful notes but can leave planted claims. Regeneration restores memory availability and raises the correct-only memory count while losing some previously correct content. The LLM writer's semantic choices shape post-revocation content and what recovery must remove.
