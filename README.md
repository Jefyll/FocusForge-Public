🇬🇧 English - [🇫🇷 Français](README.fr.md)
# FocusForge-Beta

**Free focus stacking software for Windows.**

FocusForge is an application designed to combine multiple photographs taken at different focus distances into a single image with an extended depth of field.

It is intended for macro, product and landscape photography, as well as other situations where focus stacking can be useful.

---

## About this project

FocusForge started as a personal project, developed to meet my own needs in focus stacking photography.

As the application evolved, I decided to share it freely with other photographers who might find it useful.

This is an independent project, developed by one person in their spare time. It is not a commercial product or a professional software development project.

I share FocusForge in the hope that other photographers will enjoy using it and perhaps find it useful in their own work.

There is no company or development team behind this project. Development, maintenance and support depend entirely on my available time and personal capabilities.

Feedback, suggestions and bug reports are welcome, but please understand that:

- I cannot guarantee a response to every question or request.
- Not every suggestion or feature request can be implemented.
- Not every reported problem can necessarily be fixed.
- Compatibility with every camera, lens, computer or hardware configuration cannot be guaranteed.
- There is no guaranteed development schedule or commitment to release updates.

The project will evolve as time and circumstances allow.

## Features

FocusForge currently includes the following features:

### Focus stacking

Four blending methods are available, each using a different approach:

- **Hybrid** – combines detail preservation with smoother results in less textured areas.
- **Depth Map** – uses focus information to determine which source image contributes to each area.
- **Multi-scale Pyramid** – aims to preserve fine details and textures.
- **Weighted Average** – produces smooth transitions between images.

### Image alignment and retouching

- Automatic image alignment, including correction of small shifts, rotations, exposure differences and lens breathing.
- Retouching using any of the aligned source images.
- Selection of the sharpest source image with a sampling tool.
- Comparison between blending methods and aligned source images.
- Undo support for retouching operations.

### Processing

- Quick preview at reduced resolution.
- Reuse of image alignment between different renderings.
- Processing of large image stacks using streaming and automatic disk caching.

### Supported image formats

- TIFF and PNG (8-bit and 16-bit).
- JPEG and WebP.
- RAW file support through LibRaw, with conversion to TIFF/PNG (16-bit) or JPEG.

### Camera and capture features

- Camera control over USB for Canon EOS cameras.
- Nikon support is experimental.
- Capture planning to estimate the number of photographs needed for a series, including macro, product and landscape photography.

### Other features

- French and English interface.
- Support for accented characters in file paths.
- JSON presets.
- Command-line processing for batch operations.

Features and camera compatibility may vary depending on the version and the equipment used.

## Public beta testing

This repository is intended for sharing public beta versions of FocusForge and collecting feedback from photographers.

The purpose of testing is to identify problems, check compatibility with different equipment and gather suggestions for possible improvements.

Beta versions may contain bugs, incomplete features or unexpected behaviour. They are provided for testing purposes and should not be considered fully stable releases.

Beta downloads will be made available through [GitHub Releases](../../releases).

Please read the release notes before installing a version.

## Feedback and discussions

If you try FocusForge, your feedback is welcome.

You can use:

- [GitHub Issues](../../issues) to report bugs or technical problems.
- [GitHub Discussions](../../discussions) to ask questions, share experiences or suggest improvements.

When reporting a problem, useful information includes:

- FocusForge version.
- Windows version.
- Camera and lens, if relevant.
- Number and format of source images.
- Steps to reproduce the problem.
- Expected result and actual result.
- Screenshots or error messages, if available.

Please avoid uploading private photographs or RAW files unless they are genuinely necessary and you are comfortable sharing them.

Please also understand that feedback and support are handled on a voluntary basis and that a response cannot be guaranteed.

## Languages

The application is available in French and English.

## Project repository

This public repository is dedicated to beta releases, user information and community feedback.

It does not contain the private development source code.

---

**FocusForge – A personal project shared with the photography community.**
