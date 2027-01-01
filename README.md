# GamePad Paint

**A free drawing and painting app for the Nintendo Wii U GamePad.** Create artwork with the touchscreen and stylus, work with layers and drawing tools, and display your canvas on the TV. Designed for Aroma.

[![Latest release](https://img.shields.io/github/v/release/Oddyseeee/GamePadPaint?label=latest%20release&color=0078D7)](https://github.com/Oddyseeee/GamePadPaint/releases/latest)
[![GitHub release downloads](https://img.shields.io/github/downloads/Oddyseeee/GamePadPaint/total?label=GitHub%20downloads&color=0078D7)](https://github.com/Oddyseeee/GamePadPaint/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## Download

**[Download GamePad Paint v1.0.5 (.zip)](https://github.com/Oddyseeee/GamePadPaint/releases/download/v1.0.5/GamePadPaint_v1.0.5.zip)**

[All releases and previous versions](https://github.com/Oddyseeee/GamePadPaint/releases)

## Features

- Draw directly on the GamePad touchscreen, with your artwork mirrored on the TV.
- Pen, pencil, marker, square brush, eraser and adjustable brush size.
- Colour wheel, brightness controls and eyedropper.
- Fill bucket, lines, shapes, editable text and selection tools.
- Up to eight layers, with layer visibility and ordering.
- Undo/redo, canvas zoom and panning.
- Gallery with saved artwork and editable projects.
- PNG export and custom PNG backgrounds.
- Optional MP3 music player with volume control.

## Installation

**Requirements:** a Wii U running [Aroma](https://aroma.foryour.cafe/) and an SD card.

1. Download the latest ZIP above and extract it.
2. Open the extracted `GamePadPaint_v1.0.5` folder.
3. Copy the `apps` and `gamepadpaint` folders into the existing `wiiu` folder on your SD card. Merge the folders if prompted.
4. Insert the SD card into your Wii U, boot into Aroma and select GamePad Paint on the Wii U Menu.

The installed app should be located here:

```text
SD:/wiiu/apps/gamepadpaint/GamePadPaint.wuhb
```

**Updating:** replace just the existing `.wuhb` with the new one. Keep your artwork, projects and custom files.

## Quick controls

| Control | Action |
| --- | --- |
| Touchscreen / stylus | Draw and select tools |
| + | Open or close drawing tools |
| - | Open or close Gallery, Music and Backgrounds |
| Y | Toggle eraser |
| L / R | Undo / redo |
| D-pad Up | Save artwork on the canvas |
| D-pad Down | Clear active layer (undoable) |
| Right stick | Zoom in or out |
| Left stick | Pan when zoomed in |
| L3 | Eyedropper |
| R3 | Open or close Layers |
| HOME | Exit to the Wii U Menu |

Some controls change depending on which tool or menu is active. Save before exiting.

## Artwork and custom media

Your artwork and custom files are kept on the SD card, under `wiiu/gamepadpaint/`:

| Folder | Contents |
| --- | --- |
| `export/` | Flattened PNG artwork |
| `projects/` | Editable GamePad Paint projects |
| `custom/` | Your own PNG backgrounds |
| `music/` | Your own MP3 tracks |

Keep the exported PNG and matching project file if you want to edit the artwork later.

## Recent update

**v1.0.5:** performance improvements to drawing, zoomed rendering, TV scaling, shape previews, selections and menu updates. Existing tools and saved projects remain supported. See the [release notes](https://github.com/Oddyseeee/GamePadPaint/releases/tag/v1.0.5) for details.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Oddyseeee/GamePadPaint/issues) and include your app version, what happened and how to reproduce it.

## Contributors

- **Oddyseee** — Project creator, design, feature direction and Wii U hardware testing.
- **[ChatGPT (OpenAI)](https://chatgpt.com/)** — AI-assisted programming, graphics, interface development, debugging and performance optimisation.

Repository created on 29/12/2026. Released under the [MIT license](LICENSE).

GamePad Paint is an unofficial homebrew project and is not affiliated with Nintendo.
