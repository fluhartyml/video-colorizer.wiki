# How it works

## What it does

```
black-and-white video
   │
   ├─► colorize.py (PyTorch)  or  colorize-coreml.py (Core ML)
   │      each frame: keep its lightness (L of Lab) at full size;
   │      the model predicts the two color channels (a, b) at 512 × 512;
   │      those are scaled back up and joined to the original lightness
   │      → raw colorized video (H.264, CRF 18, audio re-encoded to AAC)
   │
   └─► smooth.sh
          brightness from the ORIGINAL video, color averaged over 7 frames
          → finished "<name> (Colorized).mp4"
```

`batch.sh` runs both steps over a list of files and puts each result next to its original. It never touches the originals.

- **Color space.** Each frame is converted to Lab (L = lightness, a and b = color). Only L goes into the model, as a gray RGB image at 512 × 512. The model returns a and b at 512 × 512. These are enlarged to the frame's size with nearest-neighbour scaling, exactly as DDColor's own `ColorizationPipeline` does (`F.interpolate`'s default mode), and joined to the frame's **full-resolution** L. The picture's detail and brightness are always the original's. Only the color comes from the model.
- **Why 512.** It is the input size DDColor's pipeline uses, and the Core ML model is traced at that fixed size (1 × 3 × 512 × 512).
- **Encoding.** OpenCV reads frames. Colorized frames are piped as raw BGR into FFmpeg (`libx264`, CRF 18, `yuv420p`). The input's audio is mapped in, and the input's **display aspect ratio** is carried over with `-aspect`, so anamorphic standard-definition video keeps its shape.
- **Smoothing (`smooth.sh`).** A per-frame colorizer flickers, because each frame is guessed alone. The filter graph takes **Y (brightness) from the original** black-and-white video and **U and V (color) from the colorized video averaged over 7 frames** (`tmix=frames=7`), then merges them (`mergeplanes`). Brightness stays sharp and true to the original, and color settles down.
- **Device choice (`colorize.py`).** NVIDIA CUDA if present, else Apple MPS, else CPU.
- **Conversion (`coreml/convert.py`).** `torch.jit.trace` on the Hugging Face model, then `coremltools.convert` to an ML Program (`.mlpackage`), minimum target macOS 14, FP16 by default. The tracer warns about `if x.shape[1] == 3:` in DDColor's `model.py`. That branch only checks the input has 3 channels, which is always true here, so baking it in as a constant is correct.

## Design decisions, and why

| Decision | Why |
|---|---|
| DDColor | Open source (Apache-2.0), strong published results on photos (ICCV 2023), small enough to run on a laptop-class GPU, weights on Hugging Face. |
| Frame by frame, then temporal smoothing | DDColor is an image model. Averaging only the color over 7 frames removes most flicker without blurring the picture, because brightness is never averaged. |
| Original L at full size | Keeps every bit of the original's detail. The model works at 512 × 512, and only its color is enlarged. |
| `ddcolor_modelscope` weights | The weights the DDColor authors' ModelScope release uses. Every result here was made with them. |
| Core ML on `CPU_AND_GPU` as the default | 1.5× faster than PyTorch on the same Mac with no visible change. The faster Neural Engine setting fades colors. |
| A separate `venv-coreml` | coremltools 9.0 supports Python up to 3.13 and was tested up to torch 2.7.0. The PyTorch path runs on newer versions, so the two are kept apart. |
| Originals never modified; resumable batches | Long jobs get interrupted. Skipping finished titles makes a restart safe and cheap. |

## Repository layout

```
colorize.py           PyTorch: one video → raw colorized video
colorize-coreml.py    Core ML: one video → raw colorized video (Mac)
smooth.sh             original brightness + 7-frame color average → finished video
batch.sh              a list of videos, resumable, results beside the originals
coreml/convert.py     DDColor (PyTorch) → Core ML .mlpackage
coreml/bench.py       speed and picture difference, PyTorch vs Core ML, on real frames
requirements.txt      PyTorch path (tested on Python 3.14.9)
requirements-coreml.txt  Core ML path (Python 3.9–3.13)
```
