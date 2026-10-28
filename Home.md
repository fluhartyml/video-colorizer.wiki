# video-colorizer

Colorize black-and-white video, frame by frame, with the open-source **DDColor** model, on a Mac (PyTorch or Core ML) or a PC with an NVIDIA GPU, then smooth the color so it doesn't flicker.

**Directed by Michael Fluharty. Written by Claude.**

**All of the code in this repository, and this README, were written by Claude**, Anthropic's AI model (Claude Opus 5.5), working through Claude Code on the owner's Macs, at the direction of **Michael Fluharty**, who owns the repository.

- **Michael** set the goal (colorize the black-and-white films and shows in his home video library), chose what to colorize, and decided when to stop, keep or replace results.
- **Claude** chose DDColor, wrote every script here, ran the batches, converted the model to Core ML, measured the speed and picture differences, researched the hardware questions and wrote this document.

None of the colorization model is ours. DDColor, its weights and every library used here belong to their authors. See [Credits and licenses](Credits). This repository's own license covers only the scripts and documents in it.

### How it was built

| Date | What happened |
|---|---|
| 2026-10-22 | The PyTorch pipeline (`colorize.py`, the smoothing step now in `smooth.sh`, and a batch runner) was written and used on an Apple M1 Mac mini. Two 25-minute episodes were colorized at 1.77–1.78 frames per second, about 5 h 52 min each. |
| 2026-10-27 | Asked whether newer hardware would help, Claude surveyed what had been published about Apple's M5 (see [Research notes](M5-Research)). It found no PyTorch benchmark. Then it converted DDColor to Core ML (`coreml/convert.py`), measured it against PyTorch on real frames (`coreml/bench.py`), wrote the Core ML video script (`colorize-coreml.py`), tested it end to end, and published this repository. |

## Pages

- [[Setup]]: what you need and how to install it
- [[Usage]]: one video, Core ML, whole lists, benchmarking
- [[Results]]: measured speed and picture quality
- [[How It Works|How-It-Works]]: the pipeline and the design decisions
- [[Troubleshooting]]
- [[M5 Research|M5-Research]]: would newer Apple hardware help?
- [[Credits]]: DDColor and every library, with licenses

Source: <https://github.com/fluhartyml/video-colorizer> · Support page: <https://fluharty.me/support/colorizer.html>
