# English  · [Français](README.fr.md)

<h1 align="center">
  <p align="center">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)"
        srcset="assets/brand/stackingforge-horizontal-dark.svg">
      <source media="(prefers-reduced-motion: reduce)"
        srcset="assets/brand/stackingforge-horizontal-light.svg">
      <source media="(prefers-color-scheme: dark)"
        srcset="assets/brand/StackingForge-Animation-dark.gif">
      <img
        src="assets/brand/StackingForge-Animation-light.gif"
        alt="StackingForge"
        width="600">
    </picture>
  </p>
</h1>

**Free focus stacking software for Windows.**

StackingForge is an application designed to combine multiple photographs taken at different focus distances to produce an image with an extended depth of field.

It is intended for macro photography, product photography and landscape photography, as well as any other situation where focus stacking may be useful.

---

## About the project

StackingForge originally started as a personal project, developed to meet my own focus stacking needs.

As the project evolved, I decided to share it free of charge with other photographers who might find it useful.

It is an independent project, developed by a single person in their spare time. It is neither a commercial product nor a professional software development project.

I share StackingForge in the hope that other photographers will enjoy using it and may find it useful in their own photographic work.

There is no company or development team behind this project. Development, maintenance and support depend entirely on the time I have available and my personal circumstances.

Feedback, suggestions and bug reports are welcome. However, please understand that:

- I cannot guarantee that I will be able to respond to every question or request.
- Not all suggestions or feature requests can necessarily be implemented.
- Not all reported issues can necessarily be resolved.
- Compatibility with all cameras, lenses, computers or hardware configurations cannot be guaranteed.
- There is no guaranteed development schedule or commitment to release updates.

The project will evolve depending on available time, circumstances and the feedback received.

## Features

StackingForge currently offers the following features:

### Focus stacking

Four blending methods are available, each based on a different approach:

- **Hybrid** – combines detail preservation with smoother rendering in low-texture areas.
- **Depth Map** – uses focus information to determine the contribution of each source image.
- **Multi-scale Pyramid** – aims to preserve fine details and textures.
- **Weighted Average** – produces smooth transitions between images.

### Image alignment and retouching

- Automatic image alignment, including correction of minor shifts, rotations, exposure differences and lens breathing effects.
- Retouching using any aligned source image.
- Selection of the sharpest source image using a selection tool.
- Comparison between blending methods and aligned source images.
- Undo support for retouching operations.

### Processing

- Fast preview at reduced resolution.
- Alignment reuse across multiple renders.
- Streaming processing of large stacks, with automatic disk caching.

### Supported image formats

- TIFF and PNG (8-bit and 16-bit).
- JPEG and WebP.
- RAW file support via LibRaw, with conversion to TIFF/PNG (16-bit) or JPEG.

### Camera control and shooting

- USB tethering for Canon EOS cameras.
- Experimental Nikon support.
- Planning of the number of photographs required for a series, particularly for macro, product and landscape photography.

### Additional features

- French and English user interface.
- Support for accented characters in file paths.
- JSON-based presets.
- Command-line processing for batch operations.

Features and camera compatibility may vary depending on the version and hardware being used.

## Versions and downloads

This public repository provides access to different versions of StackingForge, including both stable and beta releases.

Stable releases are intended for regular use. Beta releases allow users to try improvements, new features or fixes before they may be included in a stable release.

Beta releases may contain bugs, incomplete features or unexpected behaviour.

Downloads are available through [GitHub Releases](../../releases).

Please read the release notes before installing a new version to learn about changes, fixes and any known limitations.

## [Installation guide](./INSTALLATION.md)

## Feedback and discussions

User feedback helps improve StackingForge over time.

Whether you want to report an issue, suggest an improvement, request a feature or simply share your experience, your input is welcome.

You can use:

- [GitHub Issues](../../issues) to report bugs or technical problems.
- [GitHub Discussions](../../discussions) to exchange ideas, share experiences or suggest improvements.

The main goal is to gradually improve the software, fix identified issues and, whenever possible, introduce new features.

When reporting an issue, the following information may be helpful:

- StackingForge version.
- Windows version.
- Camera and lens, if relevant.
- Number and format of source images.
- Steps required to reproduce the issue.
- Expected result and actual result.
- Screenshots or error messages, if available.

Please avoid publishing private photographs or RAW files unless they are genuinely necessary and you are comfortable sharing them.

Feedback and support are provided on a voluntary basis. A response, a fix or the implementation of a suggestion cannot be guaranteed.

## Languages

The application is available in French and English.

## Project repository

This public repository is dedicated to distributing stable and beta releases of StackingForge, providing user information and facilitating discussions with the community.

It does not contain the private development source code.

---

**StackingForge – A personal project shared with the photography community.**


