# Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `ERROR: No matching distribution found for coremltools` | Your Python is 3.14 or newer. Make `venv-coreml` with Python 3.9–3.13 (macOS's `/usr/bin/python3` works). |
| `Torch version 2.x has not been tested with coremltools` | A warning, not an error. Use `torch==2.7.0` (in `requirements-coreml.txt`) to match what coremltools 9.0 was tested with. |
| `TracerWarning: Converting a tensor to a Python boolean…` during conversion | Expected. See "Conversion" above. |
| `max difference vs PyTorch on a random input` looks huge (tens to ~190) | Random noise is not a picture and exaggerates it. Judge with `coreml/bench.py` on real frames. |
| Colors look washed out or gray with Core ML | You ran with `ALL` or `CPU_AND_NE` (Neural Engine) and the FP16 model. Use `CPU_AND_GPU`. |
| `ffmpeg: command not found` inside a `nohup`, `launchd` or `cron` job, though it works in Terminal | Background jobs don't load your shell's `PATH`. Add `export PATH=/opt/homebrew/bin:$PATH` (Homebrew on Apple silicon) at the top of the job, or use full paths. This bit the original batch once. |
| Hugging Face download errors, or a request for a token | Set `HF_HUB_CACHE` to a folder you can write. The warning about unauthenticated requests is harmless. After the weights are down, set `HF_HUB_OFFLINE=1`. |
| `ModuleNotFoundError: ddcolor` | The first argument must be the DDColor clone's folder (the one containing the `ddcolor/` package). |
| Output is a little shorter than the input (a few frames) | `smooth.sh` uses FFmpeg's `-shortest` with the copied audio. The last few frames, about 0.1 s, can be lost. Remove `-shortest` from `smooth.sh` if that matters. |
| Output has no sound | The input has no audio stream. `-map 1:a?` makes audio optional. |
| Squeezed or stretched picture | The input's display aspect ratio is copied with `-aspect`. If ffprobe reports none, `4:3` is used. Change the fallback in the scripts for widescreen sources. |
| Very slow (well under 1 fps) | You are on the CPU. Check that `torch.backends.mps.is_available()` (Mac) or `torch.cuda.is_available()` (NVIDIA) is `True`. |
| Out of memory on a small GPU | Close other GPU apps. The model runs one 512 × 512 frame at a time, so memory use does not grow with video length. |
| A batch title shows `FAILED colorize` | Run `colorize.py` on that file alone to see the full error. `batch.sh` only prints lines containing "error". |
| Interlaced sources (some DVD and TV captures) show combing | Deinterlace first, e.g. `ffmpeg -i in.mkv -vf bwdif -c:a copy out.mkv`, then colorize. |
