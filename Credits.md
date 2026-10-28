# Credits and licenses

This repository's scripts and documents: **MIT**, see [`LICENSE`](https://github.com/fluhartyml/video-colorizer/blob/main/LICENSE). **Michael Fluharty's copyright claims none of the work below.** Each item belongs to its authors under its own license. Nothing below is copied into this repository; it is downloaded by you at setup.

| Work | Authors / owner | License | Used for |
|---|---|---|---|
| [DDColor](https://github.com/piddnad/DDColor) (code) | Xiaoyang Kang, Tao Yang, Wenqi Ouyang, Peiran Ren, Lingzhi Li, Xuansong Xie | Apache-2.0 | The colorization model and its pipeline, which our pre- and post-processing reproduce |
| [`piddnad/ddcolor_modelscope`](https://huggingface.co/piddnad/ddcolor_modelscope) (weights) | DDColor authors; originally released on ModelScope as [`damo/cv_ddcolor_image-colorization`](https://www.modelscope.cn/models/damo/cv_ddcolor_image-colorization/summary) (Alibaba DAMO Academy) | Apache-2.0 | The trained model |
| [PyTorch](https://pytorch.org) and torchvision | PyTorch Foundation and contributors | BSD-3-Clause | Running the model; tracing it for conversion |
| [coremltools](https://github.com/apple/coremltools) | Apple Inc. | BSD-3-Clause | Converting to Core ML; running Core ML from Python |
| [timm](https://github.com/huggingface/pytorch-image-models) | Ross Wightman and contributors | Apache-2.0 | Network building blocks DDColor uses |
| [huggingface_hub](https://github.com/huggingface/huggingface_hub), [safetensors](https://github.com/huggingface/safetensors) | Hugging Face | Apache-2.0 | Downloading and loading the weights |
| [OpenCV](https://opencv.org) (`opencv-python-headless`) | OpenCV team and contributors | Apache-2.0 | Reading frames; color-space conversion; resizing |
| [NumPy](https://numpy.org) | NumPy developers | BSD-3-Clause | Arrays |
| [FFmpeg](https://ffmpeg.org) with [x264](https://www.videolan.org/developers/x264.html) | FFmpeg developers; VideoLAN | LGPL/GPL (x264: GPL) | Encoding, audio, smoothing filter. Installed separately, not distributed here. |

If you publish work made with DDColor, cite its authors:

```bibtex
@inproceedings{kang2023ddcolor,
  title={DDColor: Towards Photo-Realistic Image Colorization via Dual Decoders},
  author={Kang, Xiaoyang and Yang, Tao and Ouyang, Wenqi and Ren, Peiran and Li, Lingzhi and Xie, Xuansong},
  booktitle={Proceedings of the IEEE/CVF International Conference on Computer Vision},
  pages={328--338},
  year={2023}
}
```

**A note on what you colorize:** check that you have the right to make and share a colorized copy of a film or show. Many older works are in the public domain, but not all, and some public-domain works have later restorations that are not.
