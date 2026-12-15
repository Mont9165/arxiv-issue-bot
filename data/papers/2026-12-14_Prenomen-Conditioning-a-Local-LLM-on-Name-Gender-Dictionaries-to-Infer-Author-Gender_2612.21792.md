# Prenomen: Conditioning a Local LLM on Name-Gender Dictionaries to Infer Author Gender

- arXiv ID: `2612.21792v1`
- Authors: Olivier Philippe, Andrés Felipe Castro Torres, Claudia Rosas Mendoza
- Published: 2026-12-14
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.21792v1) | [pdf](https://arxiv.org/pdf/2612.21792v1)

## Abstract

Prenomen is an open-source pipeline that infers author gender from names by conditioning a locally served large language model (LLM) on the frequency evidence of name-gender dictionaries, and that bypasses the model when that evidence reaches a threshold. Prior work has compared LLMs with dictionaries and commercial services as alternatives; here the sources are combined and the contribution of each is measured on five gold sets. On the public gold data of three earlier tool comparisons, Prenomen matches Genderize and Gender API on identical names, at 94.0-97.9% accuracy on answered names, and on full names it stands between the most recently published Gender API figure and GPT-4o. On the Wikidata set of Herrero-Solana et al. (2026), every model run inside Prenomen, from 8B to 27B parameters, reaches a macro-$F_1$ of 0.941-0.954, at or above the best of the 25 local LLMs evaluated there. An individual-level gold set of 666,176 authors, built by joining OpenAlex to the "sex or gender" property of Wikidata through ORCID, yields 98.2% accuracy; withholding the last name for a sample of 47,060 authors leaves accuracy on answered names unchanged. The effect of the dictionaries depends on the model. For models that abstain, they raise coverage with little change in accuracy: for Qwen3.6-27B on the name-country pairs of Herrero-Solana et al. (2026), coverage rises from 93.0% to 96.5%. For models that answer nearly every name, they raise accuracy instead. The dictionaries also answer 64% of the gold set without a model call, and models of 8-9B parameters keep parity with the commercial services. Prenomen is released as open-source software for anyone to deploy.
