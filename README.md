<p align="center">
  <img src="images/horus-design.png" width="100%" alt="Hórus Design Beta · Android image editor for photography, painting and vector art">
</p>

<p align="center"><strong>Edit a photo, paint over it and add type on a curve. Save the layers together in one project.</strong></p>

<p align="center">
  <a href="https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.202/Horus-Design-1.0.7-beta.202.apk"><img src="images/download.svg" width="310" alt="Download Hórus Design for Android · Beta APK"></a>
</p>
<p align="center">Public beta · Build 202 · Android 10 or later · 5.34 MB</p>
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

1. [Download **Horus-Design-1.0.7-beta.202.apk**](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.202/Horus-Design-1.0.7-beta.202.apk) on your device.
2. Open the APK from **Downloads**. If prompted, allow the app you used to open the file to install apps. You can revoke that permission afterward.
3. On first launch, follow the [welcome tour](images/welcome.png) to choose your interface style and layout. Select **Open file** to start with an image or **New project** for a blank canvas.

**Before updating**, back up important projects as `.horus` files. If you have build 198, 199, 200 or 201 from GitHub, open the APK and choose **Update**. Uninstalling can erase local projects.

The built-in file browser may request broad file access to browse folders on your device.

<details>
<summary><strong>Build details and download verification</strong></summary>

| Item | Details |
| --- | --- |
| GitHub release | 1.0.7-beta.202 · build 202 |
| System | Android 10 or later |
| Architectures | ARM 32-bit, ARM 64-bit, x86 and x86_64 |
| Android package | `studio.lume.editor` |
| File size | 5,338,758 bytes |
| Languages | English, Spanish, Portuguese, Simplified Chinese, Japanese, German and French |

[APK SHA-256](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.202/Horus-Design-1.0.7-beta.202.apk.sha256)

```text
59564e03095f16e11c4fac71d91403b6d3d969be150c590b527b69cfafb7157f
```

</details>

<a id="new"></a>

## What’s new

### Build 202 · Shape each corner on the canvas

Pick a shape on the artwork or in **Layers**. New independent shapes have their own layer next to your photos and text. The controls for fill, stroke, corners and points follow your selection.

<p align="center">
  <a href="images/build202-curves-phone.png"><img src="images/build202-curves-phone.png" width="23%" alt="Phone with the G3 profile selected and all four corner handles visible"></a>
  <a href="images/build202-single-tablet.png"><img src="images/build202-single-tablet.png" width="68%" alt="Tablet with a 42.5 px bevel on one corner and curved edges on the others"></a>
</p>

**Try it on a square.** Open **Corners**, drag an inner handle and choose **Curve**. Switch between **G1**, **G2**, **G3** and **G4** at the same radius. To cut just one corner, switch to **Single**, select the corner and choose **Bevel**. Tap the radius to type an exact value.

<details>
<summary><strong>See the Desktop layout and combine two shapes</strong></summary>

<a href="images/build202-select-desktop.png"><img src="images/build202-select-desktop.png" width="100%" alt="Desktop selection controls below the menus, with the Square layer highlighted"></a>

Select the base, choose **Multi** and pick the second shape. Use **Construct → Subtract** to cut a hole. You can still edit the source contours with **Points**.

</details>

[Build 202 release notes](https://github.com/LuanCF4/Horus-Design-Android/releases/tag/v1.0.7-beta.202) · [Download the APK](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.202/Horus-Design-1.0.7-beta.202.apk)

### Build 201 · Displacement maps

Turn a photo into a grayscale map on its own layer, then use it to bend another image. Build 201 adds the displacement operation used by **Dobra**, including horizontal and vertical controls, texture tiling and the high-contrast Melt effect.

[Build 201 release notes](https://github.com/LuanCF4/Horus-Design-Android/releases/tag/v1.0.7-beta.201) · [Android APK](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.201/Horus-Design-1.0.7-beta.201.apk)

<a id="addons"></a>

## Addons

Compare a preset on a photograph and an illustrated poster, or see how metal catches the light on type and icons. The four galleries contain **186 results rendered by Hórus**. Open a thumbnail for a closer look.

**Install** · Download a pack and open **Settings → Addons → Install addon**. Choose the file and review its requested access. The packs are optional and can be disabled individually in Settings. Only install files from sources you trust.

| Addon | Find it in Filters | Gallery | Download |
| --- | --- | --- | --- |
| [**Cromo**](https://github.com/LuanCF4/Horus-Cromo) | Cromo | [30 examples](https://github.com/LuanCF4/Horus-Cromo/blob/main/GALLERY.md) | [Cromo.horusaddon](https://github.com/LuanCF4/Horus-Cromo/releases/download/v1.0.0/Cromo.horusaddon) |
| [**Dobra**](https://github.com/LuanCF4/Horus-Dobra) | Distort → Dobra | [24 examples](https://github.com/LuanCF4/Horus-Dobra/blob/main/GALLERY.md) | [Dobra.horusaddon](https://github.com/LuanCF4/Horus-Dobra/releases/download/v1.0.0/Dobra.horusaddon) |
| [**Retícula**](https://github.com/LuanCF4/Horus-Reticula) | Artistic → Dither Screen | [32 examples](https://github.com/LuanCF4/Horus-Reticula/blob/main/GALLERY.md) | [Reticula.horusaddon](https://github.com/LuanCF4/Horus-Reticula/releases/download/v1.1/Reticula.horusaddon) |
| [**Fósforo CRT**](https://github.com/LuanCF4/Horus-Fosforo-CRT) | Fósforo CRT | [100 examples](https://github.com/LuanCF4/Horus-Fosforo-CRT/blob/main/GALLERY.md) | [Fosforo-CRT.horusaddon](https://github.com/LuanCF4/Horus-Fosforo-CRT/releases/download/v1.0.0/Fosforo-CRT.horusaddon) |

Download an **offline preview** and open the HTML file in a browser to move the divider between the original and the effect. Each pack has a separate release history.

### Cromo · Chrome lettering and reflections

Two filters share ten finishes. Try **3D Chrome** on a transparent layer with bold lettering or an icon. Use **Liquid metal** for reflections that follow the light and shadow in a photograph.

| [![Cromo · Plasma · type](images/addons/cromo-type-07.png)](images/addons/cromo-type-07.png) | [![Cromo · Gold · icon](images/addons/cromo-icon-02.png)](images/addons/cromo-icon-02.png) | [![Cromo · Emerald · photo](images/addons/cromo-photo-10.png)](images/addons/cromo-photo-10.png) |
| :---: | :---: | :---: |
| **Plasma** | **Gold** | **Emerald** |

[Compare all 30 results](https://github.com/LuanCF4/Horus-Cromo/blob/main/GALLERY.md) · [Offline preview](https://github.com/LuanCF4/Horus-Cromo/releases/download/v1.0.0/Cromo-Preview.html) · [Installation and settings](https://github.com/LuanCF4/Horus-Cromo#install)

### Dobra · Bend an image with a map

Try **Satin** for soft folds or **Lava** for fluid distortion. **Map output** keeps the grayscale map on its own layer. Compare the sun and lettering in Crystal with the undistorted poster.

| [![Dobra · Satin · photo](images/addons/dobra-photo-02.png)](images/addons/dobra-photo-02.png) | [![Dobra · Lava · photo](images/addons/dobra-photo-06.png)](images/addons/dobra-photo-06.png) | [![Dobra · Melted · photo](images/addons/dobra-photo-11.png)](images/addons/dobra-photo-11.png) |
| :---: | :---: | :---: |
| **Satin** | **Lava** | **Melted** |

| [![Dobra · Original · poster](images/addons/dobra-poster-00.png)](images/addons/dobra-poster-00.png) | [![Dobra · Crystal · poster](images/addons/dobra-poster-04.png)](images/addons/dobra-poster-04.png) | [![Dobra · Fabric · poster](images/addons/dobra-poster-07.png)](images/addons/dobra-poster-07.png) |
| :---: | :---: | :---: |
| **Original** | **Crystal** | **Fabric** |

[Compare all 24 results](https://github.com/LuanCF4/Horus-Dobra/blob/main/GALLERY.md) · [Offline preview](https://github.com/LuanCF4/Horus-Dobra/releases/download/v1.0.0/Dobra-Preview.html) · [Installation and settings](https://github.com/LuanCF4/Horus-Dobra#install)

### Retícula · Print with dots and ink

Change the ink and paper colors, then pinch to inspect the dots before applying. **Local diffusion** in **Tools → Retouch** lets you work on a small area with a brush.

| [![Retícula · Cobalt · photo](images/addons/reticula-photo-01.png)](images/addons/reticula-photo-01.png) | [![Retícula · Mango · photo](images/addons/reticula-photo-02.png)](images/addons/reticula-photo-02.png) | [![Retícula · Neon · photo](images/addons/reticula-photo-08.png)](images/addons/reticula-photo-08.png) |
| :---: | :---: | :---: |
| **Cobalt** | **Mango** | **Neon** |

| [![Retícula · Berry · poster](images/addons/reticula-poster-06.png)](images/addons/reticula-poster-06.png) | [![Retícula · Newsprint · poster](images/addons/reticula-poster-07.png)](images/addons/reticula-poster-07.png) | [![Retícula · Poster · poster](images/addons/reticula-poster-14.png)](images/addons/reticula-poster-14.png) |
| :---: | :---: | :---: |
| **Berry** | **Newsprint** | **Poster** |

[Compare all 32 results](https://github.com/LuanCF4/Horus-Reticula/blob/main/GALLERY.md) · [Offline preview](https://github.com/LuanCF4/Horus-Reticula/releases/download/v1.1/Reticula-Preview.html) · [Installation and settings](https://github.com/LuanCF4/Horus-Reticula#install)

### Fósforo CRT · Recreate screens and signals

Choose from five filters. Try the scanlines of **CRT tube**, the tracking errors of **Analog signal** or the outlines in **Contours**. Compare **Halftone** and **LCD** on the same sky.

| [![Fósforo CRT · Tracking · photo](images/addons/fosforo-crt-photo-12.png)](images/addons/fosforo-crt-photo-12.png) | [![Fósforo CRT · CMY · photo](images/addons/fosforo-crt-photo-35.png)](images/addons/fosforo-crt-photo-35.png) | [![Fósforo CRT · TFT 16 · photo](images/addons/fosforo-crt-photo-46.png)](images/addons/fosforo-crt-photo-46.png) |
| :---: | :---: | :---: |
| **Tracking** | **CMY** | **TFT 16** |

| [![Fósforo CRT · Arcade 90 · poster](images/addons/fosforo-crt-poster-01.png)](images/addons/fosforo-crt-poster-01.png) | [![Fósforo CRT · Sonar · poster](images/addons/fosforo-crt-poster-21.png)](images/addons/fosforo-crt-poster-21.png) | [![Fósforo CRT · Pocket 89 · poster](images/addons/fosforo-crt-poster-41.png)](images/addons/fosforo-crt-poster-41.png) |
| :---: | :---: | :---: |
| **Arcade 90** | **Sonar** | **Pocket 89** |

[Compare all 100 results](https://github.com/LuanCF4/Horus-Fosforo-CRT/blob/main/GALLERY.md) · [Offline preview](https://github.com/LuanCF4/Horus-Fosforo-CRT/releases/download/v1.0.0/Fosforo-CRT-Preview.html) · [Installation and settings](https://github.com/LuanCF4/Horus-Fosforo-CRT#install)

### Live previews from build 200

Zoom in on a filter, compare it with the original and zoom back out to judge the result alongside the other layers. Try the same workflow with selections, masks and layer styles. Vector tools now group controls around the shape, nodes or path you’re editing.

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
