# Setup

## Requirements

| | PyTorch path (`colorize.py`) | Core ML path (`colorize-coreml.py`, `coreml/`) |
|---|---|---|
| Computer | Mac with Apple silicon (MPS), PC with an NVIDIA GPU (CUDA), or any CPU | Mac only |
| Python | 3.14.9 tested | **3.9 to 3.13 only**. coremltools 9.0 ships no wheel for 3.14. Tested on 3.9.6, the Mac's built-in `/usr/bin/python3`. |
| Packages | `requirements.txt` | `requirements-coreml.txt` |
| Also needed | FFmpeg and ffprobe on `PATH` (tested with FFmpeg 9.0.2 from Homebrew), and a clone of DDColor | FFmpeg and ffprobe; DDColor clone only to convert |

Disk: about 1 GB for the weights and packages. The raw colorized file is written to `work/` before smoothing, so allow room for one extra copy of the largest video.

## Install

```bash
git clone https://github.com/fluhartyml/video-colorizer.git
cd video-colorizer

# DDColor itself (Apache-2.0). This repo was tested against commit 2adb63f.
git clone https://github.com/piddnad/DDColor.git ddcolor-src

# PyTorch path
python3 -m venv venv
venv/bin/python -m pip install -r requirements.txt

# Core ML path (optional, Mac only). Use a Python from 3.9 to 3.13.
/usr/bin/python3 -m venv venv-coreml
venv-coreml/bin/python -m pip install -r requirements-coreml.txt
```

The first run downloads the model weights (`piddnad/ddcolor_modelscope`, about 0.9 GB) from Hugging Face into its cache. To keep them in a folder of your choosing and run offline afterwards:

```bash
export HF_HUB_CACHE=/path/to/hf-cache     # where the weights live
export HF_HUB_OFFLINE=1                   # after the first download: never touch the network
```
