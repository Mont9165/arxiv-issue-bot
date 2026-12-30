# Meaningful Probabilistic Data Deletion Under Dependencies

- arXiv ID: `2612.46011v1`
- Authors: Vishal Chakraborty, Youri Kaminsky, Sharad Mehrotra, Felix Naumann, Sarvesh Pandey, Arnav Abhijit Dhariya
- Published: 2026-12-29
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.46011v1) | [pdf](https://arxiv.org/pdf/2612.46011v1)

## Abstract

Deleting a sensitive value does not prevent its re-inference from retained data through dependencies. Blocking this leakage often requires additional deletions. Recent work formalizes a guarantee we call Semantic Erasure Against Leakage (Seal): the adversary's belief in the deleted value must not exceed its prior based on background knowledge alone. Enforcing Seal can cause substantial over-deletion, suppressing data that raises belief only slightly above the prior. We study Differential Seal (Diff-Seal), a relaxation that bounds this increase by a user-chosen multiplicative factor. The adversary observes both the retained data and the deletion pattern, i.e., which cells were deleted. The bound holds for any adversary whose inferences rely on background knowledge and known dependencies. We model exact and approximate dependencies as weighted rules and bound the inferences they support from retained data. We separately control leakage from the deletion pattern through masking privacy, a guarantee in the style of differential privacy. We prove how these bounds compose, develop two mechanisms satisfying Diff-Seal, and establish limits on how much any mechanism satisfying masking privacy can adapt its mask to the deleted value. On seven datasets, capping belief at 1.25 times the baseline prior avoids 33% to 65% of the auxiliary deletions made by a minimal Seal mask.
