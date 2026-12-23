# How Are Agent Skills Licensed? Prevalence, Consistency, Evolution, and Conflicts

- arXiv ID: `2612.36540v1`
- Authors: Wenbo Guo, Kaixuan Li, Yang Liu
- Published: 2026-12-22
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.36540v1) | [pdf](https://arxiv.org/pdf/2612.36540v1)

## Abstract

Large language model agents gain new capabilities from agent skills, which are directories of instructions, scripts, and reference files loaded at runtime. Public marketplaces now distribute more than a million skills. Package ecosystems support licensing with validated metadata, packaged license files, and compatibility checks, but skills have none of these, and to our knowledge no prior work has measured how skills are licensed. We present the first large-scale measurement of skill licensing. We collected 1.18 million unique skills from the ClawHub registry, the SkillsMP aggregator, and 23 vendors over nine months, and analyzed about 942,000 of them. We built LicLocator to read the six locations where a skill can state its license, and it detects licensed skills with 99.75% accuracy on 2,000 manually labeled skills. We find that 85.7% of skills state no license, and 22% of the licensed skills state it only outside the field that installers read. ClawHub applies an MIT-0 label under a platform policy, which contradicts 87.7% of the authors who declare a license. Two in five unlicensed SkillsMP skills should have inherited a license from their repository. One in 17 skills with multiple versions changes its licensing. Among the 1,000 most-installed licensed skills, 7.3% of pairs cannot be used together in a closed commercial service. We provide recommendations for authors, marketplaces, agent runtimes, and specification maintainers. After our report, SkillsMP changed its indexing pipeline to show the repository license when a skill declares none.
