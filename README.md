<p align="center">
  <img src="images/horus-design.png" width="100%" alt="Hórus Design Beta · Android image editor for photography, painting and vector art">
</p>

**Hórus Design Beta** is a layer-based image editor for Android. Cut out a subject with a mask, paint behind it, then add vector shapes and type. Keep everything in one editable project and switch between phone, tablet and desktop layouts.

<p align="center">
  <a href="https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.teste.198/Horus-Design-1.0.7-beta.teste.198.apk"><img src="images/download.svg" width="310" alt="Download Hórus Design Beta APK · Build 198"></a>
</p>
<p align="center">Android 10 or later · 5.15 MB · Build 198 · 1.0.7-beta.teste.198</p>
<p align="center"><a href="#new">What’s new</a> · <a href="#install">Installation</a> · <a href="#gallery">Gallery</a> · <a href="#formats">File formats</a> · <a href="https://github.com/LuanCF4/Horus-Design-Android/releases">Releases</a></p>

> **Before you try the beta**, back up important projects as `.horus` files. Features and file compatibility may change between builds.

<a id="new"></a>
## Build 198 · Warp, retouch and size your project

<p align="center">
  <a href="images/build198-mesh.png"><img src="images/build198-mesh.png" width="31%" alt="Mesh warp grid on an illustrated robot, with curve handle options"></a>
  <a href="images/build198-move.png"><img src="images/build198-move.png" width="31%" alt="Content-aware move with the sun selected over a mountain landscape"></a>
  <a href="images/build198-crop.png"><img src="images/build198-crop.png" width="31%" alt="Perspective crop grid over a tilted postcard of a sailboat"></a>
</p>

**Reshape a drawing.** Drag a curve or an entire row in **Mesh warp**. For a jointed subject, open [Puppet warp](images/build198-pins.png), lock one point and move another.

**Move a subject.** Select the sun and drag it to a new position with **Content-aware move**. Check the old position in the preview, then adjust the blend before applying. For a removal, [protect areas you want to exclude](images/build198-fill.png) from the fill sample.

**Straighten a photo.** Mark the corners of a tilted page in **Perspective crop** or [draw a reference line](images/build198-straighten.png) along the horizon.

**Choose a size.** Open [New project](images/build198-reference.png) and select **A4** under **Reference**. Paper sizes and screen presets share one list. Set the margin, bleed and resolution in the same form. In [Size and print](images/build198-size.png), turn on **Resample image** only when you want the pixel count to change.

<sub>English build 198 interface previews from Android UI tests with native graphics.</sub>

[Read the build 198 notes and testing status](https://github.com/LuanCF4/Horus-Design-Android/releases/tag/v1.0.7-beta.teste.198)

<details>
<summary><strong>Earlier changes in Beta 8.3</strong></summary>


**Try a tool without changing your project.** Open the information icon beside the active tool and choose **Practice**. Use the sample to paint a mask, adjust a selection or move a corner. Choose **Return to tool** to pick up where you left off.

- **Painting and gestures.** Put up to eight tools on the radial menu. Switch between your last two tools, sample a color temporarily and keep separate size and opacity settings for each brush tool.
- **Layers and selections.** Check whether you’re painting the image or its mask. Hold a layer thumbnail to reorder it, restore your last selection or refine its edge.
- **Vectors and transforms.** Find shapes in one place and use a shared properties panel for paths and nodes. Choose a transform mode directly, move the pivot and use guides to align objects.
- **Color and effects.** Adjust gradients on the canvas, star filters and compare changes. Identify Smart FX by their icons, reorder effects and copy a stack to another layer.
- **Workspaces.** Choose a tool profile for illustration, compositing, graphic design or photography, or customize your own. Your saved shortcuts stay available.
- **Files and language.** See a preview while a local `.horus` file opens and confirm which bundled fonts to install. New installations follow a supported device language. Updates keep your selection.

</details>

<a id="gallery"></a>
## Learn a gesture, then use it in your project

| [![Magic wand practice with two red flowers](images/beta83-flowers.png)](images/beta83-flowers.png) | [![Perspective practice with a frog photo and four corner handles](images/beta83-perspective.png)](images/beta83-perspective.png) |
| :---: | :---: |
| **Magic wand** · Tap one flower to select just the connected area. | **Transform** · Drag a corner to change the perspective. |

### On a phone

<p align="center">
  <a href="images/beta83-brush.png"><img src="images/beta83-brush.png" width="32%" alt="Brush help and size and opacity sliders"></a>
  <a href="images/beta83-wand.png"><img src="images/beta83-wand.png" width="32%" alt="Magic wand help for the Parrot layer"></a>
  <a href="images/beta83-transform.png"><img src="images/beta83-transform.png" width="32%" alt="Transform handles, nudge arrows and the Apply button"></a>
</p>

Tap the information icon to see which layer the tool will change. In **Transform**, tap an arrow to move the layer by one document pixel. Hold it to keep moving and tap **Apply** to finish.

### On a tablet

[![Magic wand open beside a two-layer macaw project on a tablet](images/beta83-tablet.png)](images/beta83-tablet.png)

Select the **Parrot** layer and tap **Practice** to [open the sample](images/beta83-practice.png). When you return to the editor, the bird and sky are still separate layers.

<sub>English previews rendered from the Beta 8.3 Android views in UI tests with native graphics. Sample artwork includes <a href="https://purepng.com/photo/29583/animals-flying-parrot">Flying Parrot by hadiaaltaf</a> (CC0).</sub>

<details>
<summary><strong>Explore three sample projects from the original gallery</strong></summary>

These English screenshots show the first public beta running on an Android 10 ARM64 emulator. Controls have changed since then. Fuji, Garden and Orbit were created for this gallery and are not bundled with the app.

[![Mount Fuji at sunrise with six layers in the Desktop layout](images/fuji.png)](images/fuji.png)

### Desktop · Build an illustration in layers

In **Fuji**, the mountain, lake and sailboat each have their own layer. Select **Mountain** in the right panel and open **Filters** to adjust the mountain without changing the water. The menu shows keyboard shortcuts next to the commands.

[![The Filters menu with Mountain selected](images/filters.png)](images/filters.png)

### Tablet · Paint behind the flowers

| [![Bright flowers and green leaves in the Garden project](images/garden.png)](images/garden.png) | [![Floating painting tools in the Tablet layout](images/tools.png)](images/tools.png) |
| :---: | :---: |
| Select **Leaves** to work behind the flowers. | Open **All** to switch between the brush, pencil and gradient tools. |

### Phone · Design a poster

<p align="center">
  <a href="images/orbit.png"><img src="images/orbit.png" width="32%" alt="Orbit music festival poster in the phone layout"></a>
  <a href="images/layers.png"><img src="images/layers.png" width="32%" alt="Five floating layer thumbnails with Saturn selected"></a>
  <a href="images/effects.png"><img src="images/effects.png" width="32%" alt="Color and light adjustments in the Filters panel"></a>
</p>

Tap the layers icon at the top of the screen and select **Saturn**. Open **Filters → Color & Light** to adjust the planet. The rings, background and lettering keep their original colors.

[See the RGB curves panel and the planet’s histogram](images/curves.png)

### Save your work or share a finished image

Choose **.horus** to keep editing on another device. To share a finished image, export a PNG, JPEG or WebP file.

[![Export options for the Garden project](images/export.png)](images/export.png)

</details>

### Feedback

Use **Feedback** in the app to review a report before sharing it. You can also [open an issue](https://github.com/LuanCF4/Horus-Design-Android/issues). Include the app version, device, Android version and steps to reproduce the issue. Please leave personal files and private details out of public reports.

[Read the release notes for build 198](https://github.com/LuanCF4/Horus-Design-Android/releases/tag/v1.0.7-beta.teste.198)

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

1. [Download **Horus-Design-1.0.7-beta.teste.198.apk**](https://github.com/LuanCF4/Horus-Design-Android/releases/download/v1.0.7-beta.teste.198/Horus-Design-1.0.7-beta.teste.198.apk) on your device.
2. Open the APK from **Downloads**. If prompted, allow the app you used to open the file to install apps. You can revoke that permission afterward.
3. On first launch, follow the welcome tour to choose your interface style and layout. Select **Open file** to start with an image or **New project** for a blank canvas.

**Updating from GitHub Beta 8.3?** Back up important projects as `.horus` files, open the new APK and select **Update**. Both versions use the same Android package and signing certificate. Uninstalling can erase local projects.

The built-in file browser may request broad file access to browse folders on your device.

<details>
<summary><strong>Build details and download verification</strong></summary>

| Item | Details |
| --- | --- |
| Version | 1.0.7-beta.teste.198 · build 198 |
| System | Android 10 or later |
| Architectures | ARM 32-bit, ARM 64-bit, x86 and x86_64 |
| Android package | `studio.lume.editor` |
| File size | 5,151,498 bytes |
| Languages | English, Spanish, Portuguese, Simplified Chinese, Japanese, German and French |

APK SHA-256

```text
f45c81cbdd747bfadb53c43d0de417f9d1bdf193ef820a3df2c67ad1e4fdce5f
```

</details>

---

**Hórus Design** · Created by Luan Cruz Fernandes · [Beta release notes](https://github.com/LuanCF4/Horus-Design-Android/releases/tag/v1.0.7-beta.teste.198)
