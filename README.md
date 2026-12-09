# BG Remover

**Batch background removal, entirely offline.**

[![GitHub Release](https://img.shields.io/github/v/release/longweekendlabs/bg-remover?style=flat-square)](https://github.com/longweekendlabs/bg-remover/releases/latest)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg?style=flat-square)](LICENSE)
[![Platforms](https://img.shields.io/badge/platform-Windows%20x64%20%7C%20Linux%20x64-lightgrey?style=flat-square)](https://github.com/longweekendlabs/bg-remover/releases/latest)

Drag in a folder of character sprites and get clean transparent PNGs back. BG Remover was built for visual novel developers cutting out hundreds of sprites at a time, and it does that work on your own machine: no cloud API, no account, no per-image cost, no watermark.

### [Download for Windows and Linux](https://github.com/longweekendlabs/bg-remover/releases/latest)

![BG Remover processing a queue of character sprites with transparent results appearing beside pending files](docs/screenshots/hero.png)

## Feed it a folder, not one file at a time

Drag in individual images or whole folder trees. The queue takes hundreds of files and works through them while you do something else. Input is PNG, JPG, JPEG, or WEBP; output is always transparent PNG.

Test on one image first if you want. Single-file preview runs a model against one picture so you can judge the cutout before committing the batch.

![A finished portrait cutout shown at full size against BG Remover's transparency checkerboard](docs/screenshots/cutout-detail.png)

## Six models, and switching between them is free

BiRefNet Portrait and BiRefNet General for the best quality, ISNet when the edges are fussy, U2Net Human and U2Net when you want speed, and Silueta for simple subjects on the fastest setting.

Results are cached per model. Once an image has been through BiRefNet, flipping the preview to ISNet and back costs nothing, so you can compare cutouts side by side against a checkerboard instead of guessing which model suits a sprite.

![BG Remover's six model choices including BiRefNet, ISNet, U2Net and Silueta](docs/screenshots/model-picker.png)

## Nothing leaves your machine

Each model downloads once, between 43 MB and 176 MB depending on which one, and is cached in `~/.u2net/`. Point `U2NET_HOME` somewhere else if you would rather it lived on another disk. After that the app never touches the network. Your artwork is never uploaded anywhere, because there is nowhere for it to go.

## The rest

Before and after preview with a checkerboard transparency view. A dark interface that does not glare at you through a long cutting session. Originals are never modified.

## Download

Windows and Linux x64 builds are on the [releases page](https://github.com/longweekendlabs/bg-remover/releases/latest): a Windows installer and portable zip, and an AppImage, RPM, DEB, and tar.gz for Linux.

## Feedback

[Open an issue](https://github.com/longweekendlabs/bg-remover/issues) for a bug or a request.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE). Free and open source: no licence key, no trial, no subscription. BG Remover is built on PyQt6, which is GPL-licensed, so the app is GPL too.

© 2026 Long Weekend Labs

---

Made with ♥ by **[Long Weekend Labs](https://github.com/longweekendlabs)**
