# What Passing Tests Fail to Reveal About Automated C-to-Rust Translation

- arXiv ID: `2612.35176v1`
- Authors: Sadegh AlMahdi Kazemi Zarkouei, Ali Shokri
- Published: 2026-12-21
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.35176v1) | [pdf](https://arxiv.org/pdf/2612.35176v1)

## Abstract

Migrating legacy C code to Rust aims to improve software safety while preserving program behavior. This poses challenges for program comprehension, as transpilers need to correctly interpret source-program semantics and account for differences in memory management, pointer semantics, and error handling. However, it remains unclear whether the safety-oriented transformations of existing transpilers achieve their intended safety improvements without introducing new defects. In this paper, we study 261 automated translations from eight transpilers and seven human-written implementations of 64 C programs across five benchmarks. Our evaluation combines coverage-guided fuzzing, runtime defect detection, differential execution, and root cause analysis. Despite passing existing tests, automated translations retain existing defects and introduce 56 defect causes with runtime reports, including 16 memory safety violations. C2SaferRust and PR2, despite their safety objectives, account for 19 of the 20 introduced memory safety and memory management defect causes. We further find that runtime defects can remain undetected by behavioral comparison, while behavioral deviations can occur without runtime reports. Our root cause analysis explains why these safety-oriented transformations can introduce defects, through recurring translation decisions involving pointer handling, ownership conversions, interface mismatches, input interpretation, and error handling. These findings highlight the need for both behavioral comparison and runtime defect detection when validating C-to-Rust translations.
