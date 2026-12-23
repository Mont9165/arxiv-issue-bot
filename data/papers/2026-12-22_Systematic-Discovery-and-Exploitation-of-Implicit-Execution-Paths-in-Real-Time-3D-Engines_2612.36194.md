# Systematic Discovery and Exploitation of Implicit Execution Paths in Real-Time 3D Engines

- arXiv ID: `2612.36194v1`
- Authors: Argha Dhar, Sudipa Roy, Peicong Wu, Scott Mountjoy, Muslum Ozgur Ozmen
- Published: 2026-12-22
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.36194v1) | [pdf](https://arxiv.org/pdf/2612.36194v1)

## Abstract

Real-Time 3D Engines (RT3DES), such as Unity and Un- real Engine (UE), support interactive software across gaming, simulation, and AR/VR applications. They increasingly rely on third-party pre-built packages, which RT3DES process during import and build workflows. This processing can invoke package-controlled logic in the development environment, exposing execution paths through which third-party code can run during routine development operations.
  In this paper, we systematically analyze RT3DE import and build workflows to understand where third-party package code can enter engine-controlled processing. We recover engine-invoked callbacks and construct an Import-Build Pipeline Model (IBM). This analysis reveals a recurring class of callbacks that are (1) automatically invoked during import or build, (2) overridable by third-party packages, and (3) executed in a privileged editor context. We define such callbacks as Implicit Overridable Callbacks (IMPS). Building on them, we develop Automated Malicious Package Generation (AMG), which identifies specific IMPS and constructs packages to execute malicious logic.
  We apply our IMP identification and AMG pipeline to Unity, UE, and Godot. Our IMP identification recovers 85/88 ground-truth IMPS with 100% precision and 96.59% recall. We evaluate the malicious packages against four classes of detection tools and find that they do not detect IMP-based execution semantics. Lastly, we propose IMPGUARD, which reports security-sensitive capabilities reachable through IMP overrides. Applied to 2,906 open-source packages, IMPGUARD identifies such capabilities in 60 packages, including two find- ings confirmed through maintainer disclosures.
