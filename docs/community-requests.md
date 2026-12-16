# Community requests

Ideas and requests from people who use RePixel, collected from Reddit, GitHub issues and elsewhere, so that none is
lost and each can be picked up later. A request keeps its number for good. When work starts, its branch or pull
request is linked here; when it ships, the version is noted.

To suggest something, [open an issue](https://github.com/juansebsol/re-pixel/issues/new).

**Status:** New → Planned → In progress → Shipped (in a version), or Not planned (with the reason).

## Overview

| # | Request | Area | Asked | Status |
|---|---|---|---|---|
| [1](#1-choose-which-graphics-card-runs-the-models) | Choose which graphics card runs the models | Graphics cards | 2026-12-11, Reddit | New |
| [2](#2-heavier-models-for-cards-with-a-lot-of-memory) | Heavier models for cards with a lot of memory | Models | 2026-12-11, Reddit | New |
| [3](#3-a-background-mode-that-leaves-room-for-other-programs) | A background mode that leaves room for other programs | Graphics cards | 2026-12-11, Reddit | New |
| [4](#4-a-flatpak-for-linux) | A Flatpak for Linux | Linux | 2026-12-11 | Planned |
| [5](#5-choose-where-models-are-installed) | Choose where models are installed | Models | by many people | In progress |
| [6](#6-remove-dust-and-scratches-from-film-scans) | Remove dust and scratches from film scans | Restoration | 2026-12-12, [GitHub #13](https://github.com/juansebsol/re-pixel/issues/13) | New |
| [7](#7-keep-the-original-files-date) | Keep the original file's date | Export | 2026-12-14, [GitHub #19](https://github.com/juansebsol/re-pixel/issues/19) | New |

## 1. Choose which graphics card runs the models

- **Asked:** 2026-12-11 on Reddit, by someone with two cards: an RTX 3080 that drives their screen and an RTX 3090
  (24 GB) they want to use only for processing.
- **What they want:** a setting to choose the card that runs the models.
- **Today:** RePixel uses whichever card the graphics library picks by default (`Device::default()` in the Burn
  runners), and there is no way to choose. The window is drawn separately (through Direct3D 12 on Windows), so
  choosing the processing card would not move the window.
- **What it would take:**
  - listing the cards and running the models on the chosen one, through Burn's wgpu device selection;
  - a registered engine command, a choice in Preferences and a CLI option, remembered between runs, with Automatic
    (today's behaviour) as the default;
  - Fine detail's requirement check reading the memory of the chosen card;
  - a test on a PC with two cards. Nobody on the project has one, so the person who asked could try a test build.
- **Code:** `crates/upscale-burn/src/runner.rs`, `crates/upscale-diffusion/src/runner.rs`,
  `crates/inference/src/card.rs` and `crates/inference/src/room.rs`.
- **Status:** New.

## 2. Heavier models for cards with a lot of memory

- **Asked:** 2026-12-11 on Reddit, in the same comment as request 1: whether bigger models could be installed for even
  better results on a 24 GB card.
- **What they want:** more model choices that use a large card's memory.
- **Today:** Fine detail (Kandinsky ImageSR 2.0, about 4 billion parameters) is the heaviest model. On a PC it needs a
  card with 4 GB of VRAM (8 GB until 2026-12-11), and uses about 2.6 GB of it whatever the card has.
  Image → Install Model… accepts a `.safetensors` file with the same architecture as a built-in model (DAT,
  RealPLKSR or compact Real-ESRGAN), which then takes that model's place. This has not been tested with files other
  than the built-in models'.
- **What it would take:**
  - support for larger architectures, such as HAT or SwinIR (phase 5 of the [roadmap](../ROADMAP.md)), each one
    checked as [model support](model-support.md) asks: licence, comparison with the reference, measured speed;
  - or room for your own models beside the built-in ones, instead of in their place.
- **Status:** New.

## 3. A background mode that leaves room for other programs

- **Asked:** 2026-12-11 on Reddit: while RePixel enhances, the rest of the PC becomes laggy.
- **What they want:** to keep using the computer while a job runs, even if the job takes longer.
- **Today:** RePixel runs the graphics card flat out until the job is done. The desktop and other programs draw with the
  same card, so they stutter. The workarounds are to start big jobs when stepping away, or press Stop.
- **What it would take:**
  - an option, off by default, since it makes jobs slower;
  - short pauses between tiles, smaller tiles, and a lower priority for the work;
  - measuring how much slower jobs get against how much smoother the desktop stays, on Windows and on a Mac.
- **Code:** `crates/engine/src/jobs.rs` (runs a job's tiles), `crates/tiling` (tile sizes), and the runners in
  `crates/upscale-burn` and `crates/upscale-diffusion`.
- **Status:** New.

## 4. A Flatpak for Linux

- **Asked:** 2026-12-11, by more than one person; where it was asked was not recorded.
- **What they want:** RePixel as a Flatpak, installable from Flathub on any Linux.
- **Today:** 0.3.0 has a `.deb`, an `.rpm` and a `.tar.gz`. A Flatpak is planned instead of an AppImage
  ([Windows and Linux plan](design/windows-linux.md)).
- **What it would take:**
  - granting the shared AI folder (`~/.config/ArtCraft`) and the graphics card through the sandbox;
  - making the window's Linux app id (now `repixel`) match the package's (`io.github.juansebsol.repixel`);
  - a Flatpak manifest, built and tested in CI like the other packages, then Flathub's review.
- **Code:** `packaging/linux/`, and the window's app id (`APP_ID` in `crates/ui-egui/src/app.rs`).
- **Status:** Planned.

## 5. Choose where models are installed

- **Asked:** by many people, mostly with a small system drive; where each asked was not recorded.
- **What they want:** to keep the models on another disk. Fine detail alone needs about 13 GB free while it installs
  and keeps 4.2 GB.
- **Today:** a folder chosen in Preferences → Models, or with `repixel-cli models folder DIR`, takes downloads and
  installs from then on. It is the shared AI layer's download folder, so the other Craft apps use it too. Models
  installed before stay where they are and keep working; RePixel lists them and never copies one a second time
  ([decision 0008](decisions/0008-choosing-the-models-folder.md)).
- **What it would take:** done on the branch `models-folder`, waiting to be merged and released. Moving models
  already installed to the new folder, with progress, could come later.
- **Code:** `crates/inference/src/folder.rs`, `crates/ui-egui/src/preferences.rs`, and the `models.folder`,
  `models.set_folder` and `models.reset_folder` commands in `crates/engine`.
- **Status:** In progress.

## 6. Remove dust and scratches from film scans

- **Asked:** 2026-12-12 in [GitHub issue #13](https://github.com/juansebsol/re-pixel/issues/13), by someone who
  scans film. The tool they use now removes dust well but softens the rest of the picture.
- **What they want:** dust spots and scratches removed, especially from film scans, without losing detail anywhere
  else.
- **Today:** RePixel has nothing for dust or scratches. Compression repair and denoise are made for JPEG artefacts
  and grain, so they leave dust spots in place.
- **What it would take:**
  - finding the dust and scratches and marking them, so that only those pixels change and the rest of the picture
    stays exactly as it was;
  - filling the marked spots from the picture around them, at full resolution;
  - a model for each step, if one is used, checked as [model support](model-support.md) asks: licence, comparison
    with its reference, measured speed. None has been chosen yet;
  - testing on real film scans that their owners are free to share.
- **Code:** a new step before enlarging, like compression repair (`RepairTiles` in `crates/enhancement/src/lib.rs`,
  `repair_feature` in `crates/inference/src/feature.rs`).
- **Status:** New.

## 7. Keep the original file's date

- **Asked:** 2026-12-14 in [GitHub issue #19](https://github.com/juansebsol/re-pixel/issues/19).
- **What they want:** an option to give every processed image the same date as the original file.
- **Today:** an export is a new file, so it gets the date it was written. Export also writes only the colour
  profile, so the original's EXIF data, including the date the photo was taken, is not copied either.
- **What it would take:**
  - an export option, remembered between runs: after writing the result, set its modified date (and its created
    date on Windows and a Mac; Linux files have none to set) to the original's, through the standard library's
    file times, with no new dependency;
  - the option in the export settings, in the CLI and in the export command's arguments, so automation can use it;
  - asking whether the file's date is enough: photo libraries mostly sort by the date taken inside the photo
    (EXIF), and copying that means writing the original's metadata into the export, a larger change;
  - a test that an export with the option has the original's modified date.
- **Code:** `write_export` in `crates/image-io/src/export.rs`, `ExportSpec` in `crates/core/src/export.rs`, and
  the `export.run` and `export.run_selection` commands in `crates/engine/src/commands/mod.rs`.
- **Status:** New.

## Adding a request

Give it the next number, add a row to the overview, and copy this:

```markdown
## N. Short title

- **Asked:** the date, where (with a link if it is public), and the person's setup if it matters.
- **What they want:** a sentence or two.
- **Today:** how RePixel behaves now.
- **What it would take:** the work, and what needs testing.
- **Code:** the files involved, if known.
- **Status:** New.
```

Keep names and personal details out unless the person asks to be credited.
