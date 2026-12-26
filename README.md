<!-- SECOURSES:START -->
<div align="center">

# ComfyUI-GGUF: Run Quantized FLUX and Wan Models

**Load GGUF versions of FLUX, Wan and text encoders in ComfyUI to save VRAM. This fork carries SECourses fixes for current ComfyUI versions.**

<a href="https://www.patreon.com/posts/105023709"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="ComfyUI Auto Installer: 1-Click Windows, Linux &amp; Cloud With Presets"></a>
<a href="https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=XDzspWgnzxI"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://www.patreon.com/posts/105023709)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [city96/ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF)

ComfyUI-GGUF by city96 lets ComfyUI load models in the GGUF format, which stores the weights in fewer bits so that they fit on smaller cards.

SECourses fixed three things in this fork: GGUF models load again on recent ComfyUI versions, the FLUX 2 Mistral text encoder gets the right token count, and text encoders leave VRAM fully when space is needed. On a 32 GB GPU the last fix cut the FLUX 2 Low RAM preset from 200 to 309 seconds per step down to 1.75.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=XDzspWgnzxI"><img src="https://img.youtube.com/vi/XDzspWgnzxI/maxresdefault.jpg" width="100%" alt="Which FLUX Dev Model Format Is Fastest? GGUF, FP8 Scaled, NVFP4 and BF16 Tested in ComfyUI"></a><br><a href="https://www.youtube.com/watch?v=XDzspWgnzxI"><b>Which FLUX Dev Model Format Is Fastest? GGUF, FP8 Scaled, NVFP4 and BF16 Tested in ComfyUI</b></a><br><a href="https://furkangozukara.com/videos/stop-using-gguf-for-flux-dev-fp8-scaled-and-nvfp4-run-up-to-2x-faster/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=nxsCBTcCVp4"><img src="https://img.youtube.com/vi/nxsCBTcCVp4/maxresdefault.jpg" width="100%" alt="Open a Preset, Press Run: Your First FLUX 3 Klein Image in ComfyUI on Windows"></a><br><a href="https://www.youtube.com/watch?v=nxsCBTcCVp4"><b>Open a Preset, Press Run: Your First FLUX 3 Klein Image in ComfyUI on Windows</b></a><br><a href="https://furkangozukara.com/videos/comfyui-for-beginners-install-it-then-create-and-edit-ai-images-with/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/): ComfyUI auto installer that sets up Sage Attention, Triton, xFormers and Flash Attention in one click, with ready presets for image, video and lip sync models.
- [CUDA Out of Memory in ComfyUI: Fixes by Error Text and Stage](https://furkangozukara.com/guides/fix-cuda-out-of-memory-comfyui-swarmui/): CUDA out of memory in ComfyUI or SwarmUI? Match the error and failing node to its fix, see why --lowvram stopped helping, and what lower VRAM cost in 3 tests.
- [Local Generative AI Hardware, VRAM Compatibility & Cloud GPU Architecture Matrix (2026)](https://furkangozukara.com/research/local-generative-ai-hardware-vram-compatibility-matrix-technical-note/): Technical note · 2026 · Technical note.
- [ComfyUI: 1-Click Installer, Presets and Tutorials](https://furkangozukara.com/topics/comfyui/): Our maintained ComfyUI auto installer (Windows, Linux, RunPod, Massed Compute, SimplePod) with Sage Attention, Triton and ready presets, plus every ComfyUI tutorial, update log and preset release.

## 🧩 Related SECourses apps and posts

- **[BF16 vs GGUF Q8 vs FP8 Scaled vs NVFP4: Quality and Speed Comparison](https://www.patreon.com/posts/148472710)**: BF16, GGUF Q8, FP8 Scaled and NVFP4 precisions compared for speed and quality in ComfyUI with CUDA 13; NVFP4 ran 87% faster than GGUF Q8 on Z Image Turbo. ([guide](https://furkangozukara.com/apps/bf16-vs-gguf-q8-vs-fp8-scaled-vs-nvfp4-quality-and-speed-comparison/))
- **[ComfyUI Latest Updates: New Models, Presets and Improvements](https://www.patreon.com/posts/173170104)**: ComfyUI update log with the latest four releases; V144 adds ten presets for Fibo 2.0, MOSS Image Edit and FastH3 Omni, for 106 ready presets in total. ([guide](https://furkangozukara.com/apps/comfyui-latest-updates-new-models-presets-and-improvements/))
- **[SwarmUI Auto Installer & Ultimate Image and Video Model Downloader](https://www.patreon.com/posts/114517862)**: SwarmUI auto installer with extensions plus a unified AI models downloader for SwarmUI, ComfyUI, Automatic1111 and Forge, with 105 ready SwarmUI presets. ([guide](https://furkangozukara.com/apps/swarmui-auto-installer-ultimate-image-and-video-model-downloader/))

## ❓ Questions and answers

**Why do GGUF models fail with "unexpected keyword argument input_act"?**

Newer ComfyUI versions pass extra arguments to the model layers. This fork accepts them, and the [SECourses ComfyUI installer](https://www.patreon.com/posts/105023709) uses it.

**Is GGUF the fastest format?**

No. In the SECourses test, NVFP4 ran 87% faster than GGUF Q8 on Z Image Turbo. GGUF is mainly useful when VRAM is short.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# ComfyUI-GGUF
GGUF Quantization support for native ComfyUI models

This is currently very much WIP. These custom nodes provide support for model files stored in the GGUF format popularized by [llama.cpp](https://github.com/ggerganov/llama.cpp).

While quantization wasn't feasible for regular UNET models (conv2d), transformer/DiT models such as flux seem less affected by quantization. This allows running it in much lower bits per weight variable bitrate quants on low-end GPUs. For further VRAM savings, a node to load a quantized version of the T5 text encoder is also included.

![Comfy_Flux1_dev_Q4_0_GGUF_1024](https://github.com/user-attachments/assets/70d16d97-c522-4ef4-9435-633f128644c8)

Note: The "Force/Set CLIP Device" is **NOT** part of this node pack. Do not install it if you only have one GPU. Do not set it to cuda:0 then complain about OOM errors if you do not undestand what it is for. There is not need to copy the workflow above, just use your own workflow and replace the stock "Load Diffusion Model" with the "Unet Loader (GGUF)" node.

## Installation

> [!IMPORTANT]  
> Make sure your ComfyUI is on a recent-enough version to support custom ops when loading the UNET-only.

To install the custom node normally, git clone this repository into your custom nodes folder (`ComfyUI/custom_nodes`) and install the only dependency for inference (`pip install --upgrade gguf`)

```
git clone https://github.com/city96/ComfyUI-GGUF
```

To install the custom node on a standalone ComfyUI release, open a CMD inside the "ComfyUI_windows_portable" folder (where your `run_nvidia_gpu.bat` file is) and use the following commands:

```
git clone https://github.com/city96/ComfyUI-GGUF ComfyUI/custom_nodes/ComfyUI-GGUF
.\python_embeded\python.exe -s -m pip install -r .\ComfyUI\custom_nodes\ComfyUI-GGUF\requirements.txt
```

On MacOS sequoia, torch 2.4.1 seems to be required, as 2.6.X nightly versions cause a "M1 buffer is not large enough" error. See [this issue](https://github.com/city96/ComfyUI-GGUF/issues/107) for more information/workarounds.

## Usage

Simply use the GGUF Unet loader found under the `bootleg` category. Place the .gguf model files in your `ComfyUI/models/unet` folder.

LoRA loading is experimental but it should work with just the built-in LoRA loader node(s).

Pre-quantized models:

- [flux1-dev GGUF](https://huggingface.co/city96/FLUX.1-dev-gguf)
- [flux1-schnell GGUF](https://huggingface.co/city96/FLUX.1-schnell-gguf)
- [stable-diffusion-3.5-large GGUF](https://huggingface.co/city96/stable-diffusion-3.5-large-gguf)
- [stable-diffusion-3.5-large-turbo GGUF](https://huggingface.co/city96/stable-diffusion-3.5-large-turbo-gguf)

Initial support for quantizing T5 has also been added recently, these can be used using the various `*CLIPLoader (gguf)` nodes which can be used inplace of the regular ones. For the CLIP model, use whatever model you were using before for CLIP. The loader can handle both types of files - `gguf` and regular `safetensors`/`bin`.

- [t5_v1.1-xxl GGUF](https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf)

See the instructions in the [tools](https://github.com/city96/ComfyUI-GGUF/tree/main/tools) folder for how to create your own quants.
