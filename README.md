<div align="center">

# Phocus 3 RAW Workflow Studio for Windows 🎨

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://nimongwe.github.io/hasselblad-phocus-3/)

[![pwsh](https://img.shields.io/badge/pwsh-7%2B-e11d48?style=social&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/stage-active-2ea44f?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/setup-184k-f43f5e?style=social&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/runs--on-windows_10_%2F_11-be123c?style=social&labelColor=0d1117)]()

</div>

---

Hasselblad Phocus 3 turns a Windows 10/11 workstation into a precise RAW darkroom, pulling 3FR and FFF files straight from Hasselblad bodies and shaping them with lens corrections and HNCS color before they ever reach a print queue. The workflow moves in a clean visual arc: import, refine, apply profiles, and export finished TIFF or JPEG deliverables without leaving the app. Photographers tethering an X2D or H6D in studio will find the capture-to-export rhythm especially fluid, while retouchers get non-destructive adjustment stacks that preserve the master file. Everything stays openly accessible, with no gated tiers between your camera and the final image. This README maps the paths, shortcuts, and helper options that keep that rhythm intact.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Tethered Live View** — pipe the sensor feed straight from an H6D, X1D II, or X2D into a full-screen canvas, so focus and framing decisions happen on a big display instead of a 3-inch rear panel.

- **Lens Profile Intelligence** — every attached XCD or HCD lens announces itself, and Phocus 3 quietly pulls the matching distortion, vignetting, and lateral CA corrections into the render stack.

- **HNCS Color Rendering** — decode RAW through Hasselblad Natural Colour Solution and switch reproduction modes (Repro, Portrait, Landscape, Product) to reshape the whole palette without touching a single slider.

- **Non-Destructive Layer Stack** — curves, levels, clarity, and HSL adjustments live as stacked layers per frame or per batch, so the original capture stays untouched while variants branch off cleanly.

- **Batch Export Queue** — line up dozens of selected variants and render them to 8-bit or 16-bit TIFF, JPEG, or PNG with scaling and output sharpening baked into each recipe.

- **Focus Peaking & Clipping Overlays** — edge highlights and per-channel clipping warnings paint directly over the viewer during tethered focus pulls, catching blown highlights before the shutter fires.

- **Session Templates** — capture folders, naming tokens, and output presets fold into reusable `.phsession` files, letting a digital tech rebuild an entire studio setup in one click.

- **Variant Comparison View** — place two renders side by side with delta readouts for exposure and white balance, making the final pick a visual gut-check rather than a guess.

## How it works

Phocus 3 treats a shoot as a pipeline, not a pile of files. Every frame travels the same four-stage path: light enters the sensor, lands as a 3FR container, gets shaped by the development stack, and leaves as a finished deliverable. Understanding that path is the difference between guessing at sliders and steering the render.

**Stage 1 — Capture or Import.** Frames arrive either live over USB from a tethered body or in bulk from a card offload. Phocus 3 reads the native 3FR/FFF wrapper, pulls the embedded metadata, and builds a session folder with previews generated in the background so you can start culling before the last file finishes copying.

**Stage 2 — Decode and Correct.** The RAW decoder unpacks the sensor data and hands it to the Hasselblad Natural Colour Solution pipeline. Simultaneously, the lens correction database looks up the attached XCD or HCD profile and quietly neutralizes distortion, vignetting, and lateral chromatic aberration. You see a clean, color-true starting point rather than a flat negative.

**Stage 3 — Shape the Look.** Adjustments live as a non-destructive layer stack — curves, levels, clarity, HSL — applied per image or across a whole batch. Nothing is baked until you commit to an export, so a grade can be cloned, compared side-by-side in the version view, and revised without ever touching the original capture.

**Stage 4 — Render and Deliver.** The export queue takes your selected variants and renders them through the active adjustment stack to 8-bit or 16-bit TIFF, JPEG, or PNG at whatever scaling and output sharpening the recipe calls for. Presets turn a one-off grade into a repeatable recipe; the headless helper turns the same recipe into a scripted batch job.

Think of it as a darkroom with the lights on: capture feeds the tray, corrections clean the negative, the layer stack is your enlarger, and export is the print — each stage visible, reversible, and reusable across an entire session.

## Workflow

Start with a tethered session template: name the shoot, pick a capture folder, and let Phocus 3 handle the rest. The capture panel locks in your naming tokens, destination, and output recipe before the first frame lands, so every 3FR file arrives already organized.

Shoot with the viewer as your reference monitor. Live sensor preview, focus peaking, and the per-channel clipping overlay run side by side while frames write straight to the session folder. Pull focus on the histogram, confirm edge sharpness with peaking, and trigger the shutter without ever leaving the window.

Grade on layers, not on pixels. Curve, levels, clarity, and HSL adjustments stack non-destructively per image or across a whole batch. Clone a variant when you want to explore a different reproduction mode, then flip into the comparison view to weigh exposure and white balance deltas side by side.

Let lens correction and HNCS color do their quiet work underneath. Distortion, vignetting, and lateral CA resolve from the attached lens profile automatically, while the Natural Colour Solution pipeline renders each frame through the reproduction mode that matches the job, whether that is repro, portrait, landscape, or product.

Queue the keepers and walk away. The batch export queue renders selected variants to 8-bit or 16-bit TIFF, JPEG, or PNG at your chosen scaling and sharpening, then drops finished deliverables into the output folder you defined at session start. For scripted runs, hand the same session file to the CLI helper and let it walk subfolders, apply a saved preset, and render the whole set unattended.

Save the session as a template when the workflow clicks, and the next shoot starts one step ahead: folders named, tokens set, recipes loaded, viewer ready.

## FAQ

### Why does Phocus 3 take so long to render my first 100MP TIFF?

The first render of a session builds the lens correction and HNCS color caches from scratch, so the pipeline is doing double duty. Warm the cache by previewing a few frames at fit-to-screen before you queue a batch, then point scratch storage at your NVMe drive. Subsequent exports in the same session drop to a steady rhythm.

### Can I keep shooting while a batch is still rendering?

Yes, the capture engine and the export queue run on separate threads. Start your batch, then return to the capture panel and keep the session rolling; Phocus 3 will append new frames to the queue as they land. For the smoothest experience, close any variant comparison views first so the viewer isn't competing with the renderer for GPU time.

### Why do my exports look flatter than the preview on the camera back?

The camera display applies its own contrast curve and brightness boost for on-set review, while the exported file honors your chosen HNCS reproduction mode and output color space. Match the reproduction mode on export to the one set in-camera, confirm the destination profile (sRGB or Adobe RGB), and preview through a calibrated display profile before judging the render.

### How do I move a live session to another workstation mid-shoot?

Close the capture panel so the session file is written cleanly, then copy the entire session folder, including the `Presets` subfolder and the lens profile version stamp. On the second machine, open the session from its new path and re-point the scratch cache under Preferences; Phocus 3 will re-link thumbnails automatically and pick up where the previous workstation left off.

### What's the leanest way to hand off graded files to a retoucher?

Export 16-bit TIFF at full resolution with sharpening off, keep the 3FR masters alongside in the session folder, and include a short note naming the HNCS mode and adjustment preset used. The retoucher gets maximum latitude without re-deriving your look, and you keep the master files intact for any future re-grade.

### Does the viewer stutter on high-refresh monitors?

Phocus 3 syncs the viewer to the display's refresh rate, so a 144Hz panel can actually make panning feel choppier if GPU acceleration is fighting the compositor. Cap the viewer refresh in Preferences, or drop to a 60Hz profile for tethered work; the capture stream stays smooth and focus peaking responds more predictably.

### Why does a lens profile show as "generic" after a firmware update?

Camera firmware updates occasionally bump the lens metadata schema, and Phocus 3 falls back to a generic profile until the shared database refreshes. Rebuild the lens correction cache from Preferences, then reattach the lens so the body re-reports its identifier. If the profile still reads generic, the attached lens predates the current database and will render with the closest matching correction.

## License

This project is released under the MIT License, an open and permissive agreement that keeps the workflow transparent from capture to final render. You are welcome to use, study, modify, and redistribute the tool in personal or commercial pipelines, provided the original copyright notice travels with every copy. In practice, that means you can fold the export helper into a studio script, adapt the lens-correction presets to your own glass, or build an internal batch runner on top of it, as long as attribution stays intact and the license text ships alongside.

The license is offered as-is, with no warranty of any kind. The authors are not liable for lost captures, corrupted RAW files, or missed client deadlines, so always keep your 3FR masters backed up and test new recipes on a scratch session before committing a full shoot. If you redistribute a modified build, keep the same license and make it clear which parts you changed, so the next photographer can trace the pipeline.