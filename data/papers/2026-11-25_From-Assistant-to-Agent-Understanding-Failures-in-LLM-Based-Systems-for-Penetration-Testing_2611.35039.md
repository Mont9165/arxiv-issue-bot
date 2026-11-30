# From Assistant to Agent: Understanding Failures in LLM-Based Systems for Penetration Testing

- arXiv ID: `2611.35039v1`
- Authors: Zhuocheng Yu, Junqiang Li, Yangyang Mei, Weihong Han, Guandong Xu, Yanchun Zhang, Jiawei Zhang
- Published: 2026-11-25
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2611.35039v1) | [pdf](https://arxiv.org/pdf/2611.35039v1)

## Abstract

Large language models (LLMs) have enabled a new generation of systems for penetration testing, yet their practical capability boundaries remain poorly understood. Existing evaluations often emphasize successful end-to-end cases or aggregate completion rates, leaving intermediate exploit progress, failure processes, and the validity of reported successes insufficiently examined. We construct a controlled benchmark of 20 known-CVE exploitation tasks, each with explicit objectives, reference exploit milestones, and evidence-based success criteria. We evaluate three representative systems across two backbone models, manually auditing 360 complete execution trajectories to verify outcomes and measure intermediate progress.
  The systems report 132 successes, while only 69 satisfy the criteria. Even the best configuration solves just 50\% of tasks within three attempts. To explain these outcomes, we trace where exploitation attempts stall and develop a taxonomy of four failure modes and nine root causes through open coding. Multi-label analysis captures recurring and co-occurring causes within individual trajectories, revealing limitations in exploit construction, path control, environment modeling, and verification. Failure profiles vary across systems, and backbone upgrades yield uneven improvements. Our findings motivate explicit exploit state, reliable execution interfaces, actionable memory, and independent evidence-based verification.
