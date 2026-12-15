# Krea 2 Image Generation

**T2I - Krea 2**: a text-to-image workflow for ComfyUI, built with the **[T0xTools](https://github.com/ToxicLizard99/ComfyUI-T0xTools)** nodes.

Text to image with **Krea 2 Turbo**: Prompt Stack → LoRA Loader → Krea 2 → Save Image, sized by the Resolution Picker. It opens with a worked example prompt, so the first run shows what it can do.

Download **[T2I - Krea 2.json](T2I%20-%20Krea%202.json)** and drag it onto ComfyUI, or open it from the workflow menu.

▶️ **[See it in action on YouTube](https://www.youtube.com/watch?v=prCiI1VtRw0&t=226s)**: the workflow chapter of the T0xTools intro.

## Requirements

- **ComfyUI**, recent enough to run Krea 2.
- **[T0xTools](https://github.com/ToxicLizard99/ComfyUI-T0xTools)**: install it from ComfyUI Manager (search for **T0xTools**), or clone it into `ComfyUI/custom_nodes`. The workflow uses its Prompt Stack, LoRA Loader, Resolution Picker and Save Image nodes.

## Models

From [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2) on Hugging Face:

| File | Folder | Size |
|---|---|---|
| [krea2_turbo_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_int8_convrot.safetensors) | `models/diffusion_models` | 12.6 GB |
| [qwen3vl_4b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/text_encoders/qwen3vl_4b_int8_convrot.safetensors) | `models/text_encoders` | 4.9 GB |
| [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/vae/qwen_image_vae.safetensors) | `models/vae` | 242 MB |

## LoRAs

The LoRA Loader lists the stack I use, **all switched off**, so the workflow runs even if you have none of them. Download the ones you want into `models/loras/Krea2` and tick them.

| LoRA | Strength | Link |
|---|---|---|
| Head Size Slider | -1.00 | [Civitai](https://civitai.com/models/2785479?modelVersionId=3138325) |
| THE age slider | -1.00 | [Civitai](https://civitai.com/models/2533032?modelVersionId=3067659) |
| Breast Size Slider | 3.10 | [Civitai](https://civitai.com/models/2540187?modelVersionId=3131773) |
| Real / Fake Breast Slider | -2.50 | [Civitai](https://civitai.com/models/2554586?modelVersionId=3192618) |
| Areola Size Slider | -3.45 | [Civitai](https://civitai.com/models/2554618?modelVersionId=3120387) |
| BodyMod - Multiple Body Types (slimthick) | 3.50 | [Civitai](https://civitai.com/models/2941932?modelVersionId=3330897) |
| Skin Tone Slider | -1.05 | [Civitai](https://civitai.com/models/2540631?modelVersionId=3187970) |
| Beauty Enhancer + Realistic eyes | 1.00 | [Civitai](https://civitai.com/models/1397935?modelVersionId=3275295) |
| Hair Volume Slider | 1.00 | [Civitai](https://civitai.com/models/2541071?modelVersionId=3152350) |
| BloomGirls Ultrarealism v1.0 | 0.50 | [Civitai](https://civitai.com/models/2735553?modelVersionId=3191538) |
| Detail Slider | 1.50 | [Civitai](https://civitai.com/models/2772451?modelVersionId=3121642) |

## Settings

8 steps, CFG 1, sampler **er_sde**, scheduler **beta**. Krea 2 Turbo is distilled: keep CFG at 1. Pictures look best at **1080p** in the Resolution Picker; above about 2 megapixels skin can start to look speckled, so generate at 1080p and upscale after.

## Writing prompts

Open **Krea 2 Prompting Guide.md** (in this repository, next to the workflow). Paste everything below its line into Claude, ChatGPT or any AI assistant, add a sentence about the picture you want, and paste each of the nine lines it answers into the Prompt Stack row with the same title.

## Gallery

Made with the T2I - Krea 2 workflow, straight out of Save Image.

<table>
<tr><td width="33%"><img src="images/gallery/01-mountain-breakfast.jpg" alt="mountain breakfast"></td><td width="33%"><img src="images/gallery/02-rainy-night-cyclist.jpg" alt="rainy night cyclist"></td><td width="33%"><img src="images/gallery/03-potter.jpg" alt="potter"></td></tr>
<tr><td width="33%"><img src="images/gallery/04-fox-in-the-snow.jpg" alt="fox in the snow"></td><td width="33%"><img src="images/gallery/05-skateboarder.jpg" alt="skateboarder"></td><td width="33%"><img src="images/gallery/06-desert-fuel-stop.jpg" alt="desert fuel stop"></td></tr>
<tr><td width="33%"><img src="images/gallery/07-storm-sea-cliffs.jpg" alt="storm sea cliffs"></td><td width="33%"><img src="images/gallery/08-baker.jpg" alt="baker"></td><td width="33%"><img src="images/gallery/09-jazz-trumpet.jpg" alt="jazz trumpet"></td></tr>
</table>

## Licences

- **Krea 2 Image Generation** (the workflow): [MIT](LICENSE). Free to use, copy, change and share, as long as the copyright notice stays with it. The **T0xTools name, the 🦎 lizard mark and the T0xTools identity are not covered by the MIT licence**: a changed or forked copy may not be presented as T0xTools or as made by me.
- **Krea 2** is released by Krea under the **Krea 2 Community License**. Read it before using the model or its pictures commercially: [LICENSE.pdf](https://huggingface.co/krea/Krea-2-Turbo/blob/main/LICENSE.pdf).
- Each LoRA has its own licence and terms on its Civitai page.

## Support

If this workflow saves you time, you can support the work on [Ko-fi](https://ko-fi.com/toxiclizard).
