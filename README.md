<p align="center">
  <img src="images/horus-design.png" width="100%" alt="Hórus Design Beta · Android image editor for photography, painting and vector art">
</p>

<p align="center"><strong>Edit a photo, paint over it and add type on a curve. Save the layers together in one project.</strong></p>

<p align="center">
  <a href="https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.201/Horus-Design-1.0.7-beta.201.apk"><img src="images/download.svg" width="310" alt="Download Hórus Design for Android · Beta APK"></a>
</p>
<p align="center">Public beta · Build 201 · Android 10 or later · 5.30 MB</p>
<p align="center"><a href="#gallery">Gallery</a> · <a href="#tools">Tools</a> · <a href="#addons">Addons</a> · <a href="#formats">File formats</a> · <a href="#install">Install</a> · <a href="#new">What’s new</a> · <a href="#feedback">Feedback</a></p>

<a id="gallery"></a>

## Inside Hórus Design

Turn a photo into a poster, paint a landscape or draw a logo with Bézier curves. **Hórus Design** keeps photos, brushwork, vector shapes and text on separate layers. Change the sky behind a mountain or recolor a planet while keeping its rings and lettering intact.

[![Fuji at sunrise, with the mountain, lake and sailboat on separate layers in the Desktop layout](images/fuji.png)](images/fuji.png)

**Fuji · Desktop** &nbsp; The mountain has its own layer. Select it and open [Filters](images/filters.png) to change the light on the peak while the reflection stays untouched. The top menus show shortcuts for working with a keyboard and mouse.

### Garden · Painting on a tablet

| [![Bright flowers and green leaves in the Garden project](images/garden.png)](images/garden.png) | [![Floating painting tools in the Tablet layout](images/tools.png)](images/tools.png) |
| :---: | :---: |
| Select **Leaves** to work behind the flowers. | Open **All** to switch between the brush, pencil and gradient tools. |

Keep the petals on a separate layer and paint the foliage underneath. Use the floating tools to switch brushes, sample a color from the canvas or add a gradient behind the flowers.

### Orbit · Designing a poster on a phone

<p align="center">
  <a href="images/orbit.png"><img src="images/orbit.png" width="32%" alt="Orbit music festival poster in the phone layout"></a>
  <a href="images/layers.png"><img src="images/layers.png" width="32%" alt="Five floating layer thumbnails with Saturn selected"></a>
  <a href="images/effects.png"><img src="images/effects.png" width="32%" alt="Color and light adjustments in the Filters panel"></a>
</p>

Build the poster from a planet, its rings and a few lines of type. Select **Saturn** in the layer stack, then use [RGB curves](images/curves.png) to brighten its highlights. The text stays editable for the next show.

<sub>Fuji, Garden and Orbit were made for this gallery. These screenshots show the first public beta on an Android emulator. Some controls have moved since then. The artwork is not included in the APK.</sub>

<a id="tools"></a>

## Working with the editor

**Choose a workspace.** Phone, Tablet and Desktop are layouts within the Android app. Switch layouts to fit your screen, choose Liquid Glass or Minimalist, and put up to eight favorite tools in the radial menu.

[![Selecting the parrot on its own layer in the Tablet layout](images/beta83-tablet.png)](images/beta83-tablet.png)

**Combine photos and illustrations.** Select the subject, refine the edge with a mask and paint on a layer behind it. Use the Bézier pen to trace an outline or place text on a curve. When a pixel tool needs a raster layer, you can rasterize a copy and keep the original path editable.

**Experiment with color.** Adjust a gradient directly on the canvas. Use Smart FX to change the order of effects or copy the same combination to another layer.

### Retouch, reshape and straighten

<p align="center">
  <a href="images/build198-mesh.png"><img src="images/build198-mesh.png" width="31%" alt="Mesh warp grid on an illustrated robot, with curve handle options"></a>
  <a href="images/build198-move.png"><img src="images/build198-move.png" width="31%" alt="Content-aware move with the sun selected over a mountain landscape"></a>
  <a href="images/build198-crop.png"><img src="images/build198-crop.png" width="31%" alt="Perspective crop grid over a tilted postcard of a sailboat"></a>
</p>

- **Reshape a drawing.** Bend a whole row in Mesh warp or [pin part of a figure in place](images/build198-pins.png) before rotating a joint.
- **Move a subject.** Drag the sun across a landscape and preview how the sky fills in behind it. [Protect parts of the image](images/build198-fill.png) to keep them out of the sample.
- **Correct a photo.** Mark the four corners of a tilted postcard, or [draw a reference line](images/build198-straighten.png) along a horizon to straighten it.

### Learn a tool on a sample

Tap the information icon next to a tool and choose [Practice](images/beta83-practice.png). Try a gesture on the sample, then choose **Return to tool** to pick up where you left off.

| [![Magic wand practice with two red flowers](images/beta83-flowers.png)](images/beta83-flowers.png) | [![Perspective practice with a frog photo and four corner handles](images/beta83-perspective.png)](images/beta83-perspective.png) |
| :---: | :---: |
| **Magic wand** · Tap one flower to select just the connected area. | **Transform** · Drag a corner to change the perspective. |

<details>
<summary><strong>See brush, selection and transform controls on a phone</strong></summary>

<p align="center">
  <a href="images/beta83-brush.png"><img src="images/beta83-brush.png" width="32%" alt="Brush help and size and opacity sliders"></a>
  <a href="images/beta83-wand.png"><img src="images/beta83-wand.png" width="32%" alt="Magic wand help for the Parrot layer"></a>
  <a href="images/beta83-transform.png"><img src="images/beta83-transform.png" width="32%" alt="Transform handles, nudge arrows and the Apply button"></a>
</p>

Adjust brush size and opacity at the edge of the screen. Hold a layer thumbnail to reorder it. In **Transform**, tap an arrow to move the layer by one document pixel or hold it to keep moving.

</details>

<sub>Tool previews come from Android UI tests using native graphics in Beta 8.3 and build 198. Parrot artwork by <a href="https://purepng.com/photo/29583/animals-flying-parrot">hadiaaltaf</a> (CC0).</sub>

### From canvas to print

Choose a screen preset or paper size in [New project](images/build198-reference.png). For print, set the resolution, margins and bleed. In [Size and print](images/build198-size.png), leave **Resample image** off to change the physical size while keeping the same pixels.

[![Exporting the Garden illustration from Hórus Design](images/export.png)](images/export.png)

<a id="formats"></a>

## File formats

| What you want to do | Format |
| --- | --- |
| Keep editing or transfer the project | **.horus** preserves pages, layers and the fonts you choose to include. |
| Work with another layer-based editor | **PSD** · Check the compatibility report when opening or exporting a file. |
| Use vector artwork | **SVG** |
| Develop a raw photograph | **DNG** with supported Bayer data |
| Share a finished image | **PNG** for transparency, **JPEG** for photos or **WebP** for smaller files. **TIFF** and **BMP** are also available. |

Some PSD effects, fonts and objects may change or be rasterized. Keep an editable `.horus` copy before exporting.

<a id="install"></a>

## Install on Android

1. [Download **Horus-Design-1.0.7-beta.201.apk**](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.201/Horus-Design-1.0.7-beta.201.apk) on your device.
2. Open the APK from **Downloads**. If prompted, allow the app you used to open the file to install apps. You can revoke that permission afterward.
3. On first launch, follow the [welcome tour](images/welcome.png) to choose your interface style and layout. Select **Open file** to start with an image or **New project** for a blank canvas.

**Before updating**, back up important projects as `.horus` files. If you have build 198, 199 or 200 from GitHub, open the APK and choose **Update**. Uninstalling can erase local projects.

The built-in file browser may request broad file access to browse folders on your device.

<details>
<summary><strong>Build details and download verification</strong></summary>

| Item | Details |
| --- | --- |
| GitHub release | 1.0.7-beta.201 · build 201 |
| System | Android 10 or later |
| Architectures | ARM 32-bit, ARM 64-bit, x86 and x86_64 |
| Android package | `studio.lume.editor` |
| File size | 5,298,732 bytes |
| Languages | English, Spanish, Portuguese, Simplified Chinese, Japanese, German and French |

[APK SHA-256](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.201/Horus-Design-1.0.7-beta.201.apk.sha256)

```text
56ceb7a25c7f07202a780f064319457065a76d4984b318be610b33af835ea5f9
```

</details>

<a id="new"></a>

## What’s new

### Build 201 · Displacement maps

Turn a photo into a grayscale map on its own layer, then use it to bend another image. Build 201 adds the displacement operation used by **Dobra**, including horizontal and vertical controls, texture tiling and the high-contrast Melt effect.

[Build 201 release notes](https://github.com/LuanCF4/Horus-Design-Android/releases/tag/v1.0.7-beta.201) · [Android APK](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.201/Horus-Design-1.0.7-beta.201.apk)

<a id="addons"></a>

## Addons

Download an addon below. In Hórus, choose **Settings → Addons → Install addon**, select the `.horusaddon` file and review the requested access. Each project has its own releases, installation guide and offline preset comparison.

| Project | Where to open it | Download |
| --- | --- | --- |
| [**Dobra**](https://github.com/LuanCF4/Horus-Dobra) · 12 presets · build 201+ | Filters → Distort → Dobra | [Dobra.horusaddon](https://github.com/LuanCF4/Horus-Dobra/releases/download/v1.0.0/Dobra.horusaddon) |
| [**Retícula**](https://github.com/LuanCF4/Horus-Reticula) · 16 presets · build 200+ | Filters → Artistic → Dither Screen | [Reticula.horusaddon](https://github.com/LuanCF4/Horus-Reticula/releases/download/v1.1/Reticula.horusaddon) |

### Dobra · Warp an image

Choose **Satin** for soft folds or **Lava** for a fluid distortion. Pinch to inspect details. Use **Map output** to keep the grayscale map on a separate layer. [Compare all 12 presets](https://github.com/LuanCF4/Horus-Dobra/releases/download/v1.0.0/Dobra-Preview.html).

| [![Satin warp](images/build201-satin.png)](images/build201-satin.png) | [![Lava warp](images/build201-lava.png)](images/build201-lava.png) | [![Melted effect](images/build201-melted.png)](images/build201-melted.png) |
| :---: | :---: | :---: |
| **Satin** | **Lava** | **Melted** |

### Live previews from build 200

Zoom in on a filter, compare it with the original and zoom back out to judge the result alongside the other layers. Try the same workflow with selections, masks and layer styles. Vector tools now group controls around the shape, nodes or path you’re editing.

### Retícula · Dithering and halftones

[Download Retícula](https://github.com/LuanCF4/Horus-Reticula/releases/download/v1.1/Reticula.horusaddon) and open **Settings → Addons → Install addon**. Select the file and review its permissions. In an open project, choose **Filters → Artistic → Dither Screen**. Pick a preset, change the ink colors and pinch to inspect the dots before applying.

| [![Frog rendered with the Cobalt preset](images/build200-cobalt.png)](images/build200-cobalt.png) | [![Frog rendered with the Mango preset](images/build200-mango.png)](images/build200-mango.png) | [![Frog rendered with the Neon preset](images/build200-neon.png)](images/build200-neon.png) |
| :---: | :---: | :---: |
| **Cobalt** | **Mango** | **Neon** |

<sub>Three of the 16 presets rendered by Hórus on the same practice image. Select any image to see the pattern up close.</sub>

Addons are optional. The APK includes no preinstalled packs. Enable or disable individual tools in Settings. Install only files from sources you trust.

### Build your own addon

Create a filter collection with custom thumbnails, share brushes and palettes, or design an interactive tool. Start with **Negative** for a filter with a slider, **Orbit** for an editable curve or **Segment** for a tool that draws as you drag.

The kit includes seven installable examples, the SDK and both editions of the guide. Extract the ZIP and install individual `.horusaddon` files. Programmable tools require a compatible Android WebView.

[English PDF](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.200/Horus-Addons-EN.pdf) · [Português PDF](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.200/Horus-Addons-PT-BR.pdf) · [Offline HTML](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.200/Horus-Addons.html) · [Developer kit](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.200/Horus-Addons-Kit.zip)

[Build 200 release notes](https://github.com/LuanCF4/Horus-Design-Android/releases/tag/v1.0.7-beta.200) · [Report a problem](https://github.com/LuanCF4/Horus-Design-Android/issues)

### Build 199 · Edit text on the canvas

Tap the artwork with **Text** and start typing. Double-tap a word to style it. Use the gear next to the checkmark to open the formatting panel, then tap the keyboard icon to keep writing. Drag the side handles to adjust line breaks.

<p align="center">
  <a href="images/build199-phone.png"><img src="images/build199-phone.png" width="19%" alt="Phone layout with the text cursor in a landscape poster and font, size and color controls below"></a>
  <a href="images/build199-desktop.png"><img src="images/build199-desktop.png" width="72%" alt="Desktop layout with one word selected in a landscape poster and the text formatting panel open"></a>
</p>

[See the Tablet layout](images/build199-tablet.png) · [Release notes](https://github.com/LuanCF4/Horus-Design-Android/releases/tag/v1.0.7-beta.199) · [All releases](https://github.com/LuanCF4/Horus-Design-Android/releases)

<a id="feedback"></a>

## Help shape the beta

If a tool behaves unexpectedly, use **Feedback** in Hórus to review a report before sharing it, or [open an issue](https://github.com/LuanCF4/Horus-Design-Android/issues). Include your device, Android version, app build and the steps that led to the problem. Leave private files and personal details out of public reports.

---

**Hórus Design** · Created by Luan Cruz Fernandes
