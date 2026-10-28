# Research notes: Apple M5 and PyTorch

Gathered 2026-10-27 while deciding whether new hardware would speed this up. What each source reported, as reported:

- **Apple** says each M5 GPU core has a "Neural Accelerator", with over four times the peak GPU compute for AI compared with M4 and up to 30% faster graphics on the base chip, as summarized by [MacRumors' M4 vs. M5 guide](https://www.macrumors.com/guide/m4-vs-m5-chip/) and [Creative Strategies](https://creativestrategies.com/research/m5-apple-silicon-its-all-about-the-cache-and-tensors/).
- **The accelerators must be programmed for.** They are reached through Metal 4's tensor APIs, not automatically ([BaseRT paper, arXiv](https://arxiv.org/pdf/2607.19438); Apple's [WWDC 2026 session 330](https://developer.apple.com/videos/play/wwdc2026/330/) on Metal tensors).
- **When used, they help.** An MLX test reported a 3.65× faster prompt phase for a language model ([Hacker News discussion](https://news.ycombinator.com/item?id=49441396)). An [LM Studio bug report](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2040) shows llama.cpp losing 2–3× when the tensor path is off on M5.
- **PyTorch:** no confirmation found that its MPS backend uses them. The nearest issue ([pytorch/pytorch #157660](https://github.com/pytorch/pytorch/issues/157660)) asked whether Metal 4 would help and was closed.
- **Without the accelerators,** one Core ML image test went from about 7 s on M4 to 4.5 s on M5 ([tech-insider.org](https://tech-insider.org/apple-m5-chip-benchmarks-a-new-standard-for-personal-computing/)).

**Conclusion (Claude's inference from the above):** run unchanged through PyTorch, an M5 should give a normal generational gain, not the headline 4×. The Core ML path here is the one placed to benefit, if and when Core ML runs this model on the new accelerators. That has not been measured. If you have an M5, `coreml/bench.py` will show it in two minutes, and a pull request with the numbers is welcome.
