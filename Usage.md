# Usage

## One video, PyTorch

```bash
venv/bin/python -I colorize.py ddcolor-src "old film.mp4" work/raw.mp4
./smooth.sh "old film.mp4" work/raw.mp4 "old film (Colorized).mp4"
```

An optional fourth argument picks the model: `ddcolor_modelscope` (default, used for every result here), `ddcolor_paper`, `ddcolor_artistic` or `ddcolor_paper_tiny`.

## One video, Core ML

```bash
# once: convert (writes a .mlpackage; fp16 is the default, fp32 is optional)
HF_HUB_CACHE=/path/to/hf-cache venv-coreml/bin/python -I coreml/convert.py ddcolor-src coreml/DDColor.mlpackage

# then
venv-coreml/bin/python -I colorize-coreml.py coreml/DDColor.mlpackage "old film.mp4" work/raw.mp4 CPU_AND_GPU
./smooth.sh "old film.mp4" work/raw.mp4 "old film (Colorized).mp4"
```

The last argument picks the hardware: `CPU_AND_GPU` (default, recommended), `ALL` (allows the Neural Engine: faster, but colors fade, see below), `CPU_AND_NE` or `CPU_ONLY`.

## A whole list

```bash
# list.txt: one path per line, relative to LIBRARY
LIBRARY="/Volumes/Videos" DDCOLOR_SRC="$PWD/ddcolor-src" ./batch.sh list.txt
ENGINE=coreml LIBRARY="/Volumes/Videos" ./batch.sh list.txt            # Core ML instead
```

Each result is written as `<name> (Colorized).mp4` beside its original. **Resumable:** a title that already has its `(Colorized)` copy is skipped, so re-running after a stop picks up where it left off. **To stop after the current title**, empty `list.txt`; the loop reads it line by line. Run it with `nohup` (or in `tmux`) for long batches, and see the `PATH` note under Troubleshooting.

## Measure your own machine

```bash
HF_HUB_CACHE=/path/to/hf-cache venv-coreml/bin/python -I coreml/bench.py ddcolor-src clip.mp4 100 coreml/DDColor.mlpackage
```

This prints frames per second for PyTorch and for each Core ML setting, the mean and worst per-pixel difference from PyTorch, and writes side-by-side sample frames to `coreml/`.
