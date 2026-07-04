# ACE-Step 1.5 XL SFT — Native Song Extension Workflow

A modified ComfyUI workflow for extending audio generations natively within the **ACE-Step 1.5 XL SFT** ecosystem — no need to drop back to the legacy ACE-Step v1 3.5b checkpoint just to extend a track.

Built on top of [RyanOnTheInside's ACE-Step custom nodes](https://github.com/ryanontheinside) and the extend-workflow tutorial here: https://www.youtube.com/watch?v=r_4XOZv_3Ys

## The Problem

In the original baseline workflow, extending a song requires loading the legacy **ACE-Step v1 3.5b** checkpoint. If you generated your base audio with the 1.5 XL model, that means downloading and swapping in a separate, lower-tier set of safetensors just to lengthen a track you already made.

Trying to force the 1.5 XL checkpoint into that baseline workflow as-is causes:
- A `VAE is invalid: None` crash, or
- Pure unstructured static noise, because the 1.0 Extend Guider misreads the 1.5 XL latent format.

## The Fix

This workflow keeps everything in the 1.5 XL space so you can reuse the exact files from your original generation:

1. **Explicit VAE loading** — added a standalone `Load VAE` node (`ace_1.5_vae.safetensors`) feeding both `VAE Encode Audio` and `VAE Decode Audio`, since the 1.5 XL SFT diffusion checkpoint doesn't ship a VAE.
2. **Native 1.5 guider** — replaced `ACEStep 1.0 Extend Guider BETA` with `ACE-Step 1.5 Edit Guider (Extend/Repaint)`, which correctly handles the updated latent shape/format.
3. **Instrumental-safe defaults** — `lyrics_strength` set to `0.0` on `TextEncodeAceStepAudio` when running prompt-less/instrumental continuations, to avoid phantom vocal artifacts from negative guidance.

## Parameter Reference for Pure Extensions

| Parameter | Value | Why |
|---|---|---|
| `repaint_start_seconds` / `repaint_end_seconds` | `-1.0` | Hard bypass. Setting `0.0` instead gives a literal timecode and overwrites your track from the start. |
| `extend_left_seconds` | `0.0` | "Off" for the intro — you can't add negative time, so this isn't `-1.0`. |
| `extend_right_seconds` | e.g. `20.0`–`25.0` | Duration of new audio to generate onto the end. |
| `lyrics_strength` | `0.0` | Turns off attention to the (empty) lyrics box for instrumental generations. |

## Hardware Used for Testing

| Component | Spec |
|---|---|
| CPU | Intel Core i9-14900KF (24 cores) |
| GPU | ASUS TUF RTX 4080 Super (16GB VRAM) |
| RAM | 64GB XPG Lancer DDR5 @ 6000MHz |
| Storage | Samsung 980 Pro NVMe (7,000 MB/s) |
| PSU | ASUS TUF Gold 1200W |
| Motherboard | ROG Strix Z790-F |

Staying entirely within the 1.5 XL model family means no extra checkpoint-swap overhead between generation and extension.

## Credits

- Custom nodes & original workflow: [RyanOnTheInside](https://github.com/ryanontheinside)
- Tutorial walkthrough: [YouTube video](https://www.youtube.com/watch?v=r_4XOZv_3Ys)

This is a personal modification shared for others hitting the same 1.5 XL compatibility issue — all credit for the underlying nodes and workflow design goes to the original author.

