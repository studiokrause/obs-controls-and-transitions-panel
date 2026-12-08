# OBS Horizontal Panels

**Turn the tall OBS Studio docks into slim horizontal toolbars.** Three small plugins put the
**Controls**, **Scene Transitions** and **Studio Mode transition** panels into a single row each,
so you can dock them along the bottom of the window and give the space back to preview, program and your scenes.

[**⬇ Download for Windows**](https://github.com/studiokrause/obs-controls-and-transitions-panel/releases/latest) · OBS Studio 31.1 or newer · free and open source (GPL-2.0-or-later)

![Horizontal OBS docks stacked at the bottom of the OBS window](docs/hpanels-all.png)

*The two bottom rows of an OBS window. The Status Panel at the bottom right is a separate plugin,
[obs-status-panel](https://github.com/studiokrause/obs-status-panel).*

![Full OBS Studio window with the horizontal panels at the bottom](docs/hpanels-full.png)

*The same panels in the full OBS window (demo content).*

Each plugin is installed on its own: use one, two or all three.

## Transitions - Studio Mode (H)

![Horizontal Studio Mode transition panel with T-bar](docs/hpanels-studio-transitions.png)

*Transition* button, options menu, quick transitions with their menus, add quick transition and the **T-bar**.

## Controls (H)

![Horizontal OBS Controls panel with colored buttons](docs/hpanels-controls.png)

Start Streaming, YouTube broadcast, Recording and pause, Replay Buffer and save, Virtual Camera and its
settings, Studio Mode, Settings.

Colored buttons show the state at a glance (off / on):

| Button | Off | On |
|---|---|---|
| Start Streaming, Start Recording | dark red | red |
| Start Virtual Camera | dark green | green |
| Studio Mode | dark blue | blue |

## Scene Transitions (H)

![Horizontal OBS Scene Transitions panel](docs/hpanels-scene-transitions.png)

Transition list, add / remove / properties and duration.

## Install (Windows x64)

1. Download from the [releases page](https://github.com/studiokrause/obs-controls-and-transitions-panel/releases/latest)
   either single plugins (`horizontal-controls-<version>-windows-x64.zip` etc.) or all three
   (`obs-horizontal-panels-<version>-windows-x64.zip`).
2. Close OBS and extract into `C:\ProgramData\obs-studio\plugins\`, so that you get for example:

   ```
   C:\ProgramData\obs-studio\plugins\horizontal-controls\bin\64bit\horizontal-controls.dll
   C:\ProgramData\obs-studio\plugins\horizontal-controls\data\locale\*.ini
   ```

3. Start OBS and switch the panels on in the **Docks** menu. OBS remembers their position with the rest of the layout.

Languages: English, Polish, German. Button texts come from the OBS translations, so they match the
language of the interface.

## How it works, and why it survives OBS updates

The panels **mirror** the original OBS panels: their buttons copy the state of the originals (text, enabled,
visible, theme classes, menus) and pass clicks on to them. OBS itself does all the work, including
confirmations, delayed streams, the YouTube flow, hotkeys, quick transition menus and the T-bar,
so the panels behave exactly like the originals, in every theme.

- Original controls are found by their Qt object names (the Studio Mode panel by its T-bar), so it also
  works when another plugin has moved that panel.
- If a future OBS version changes the window and an original cannot be found, the panel falls back to the
  public **obs-frontend-api** instead of stopping to work.
- Only the stable libobs / obs-frontend-api C API and Qt 6 Widgets are used, no private OBS symbols.
- The original docks can be closed; the panels keep working.

Tested on OBS 33.

## Build

You need CMake 3.22+, Visual Studio (MSVC), Qt 6 and the `libobs` and `obs-frontend-api` CMake packages
(e.g. from [obs-plugintemplate](https://github.com/obsproject/obs-plugintemplate) or a built OBS with `obs-deps`).

```bash
cmake -S . -B build -G "Visual Studio 18 2026" -A x64 -DCMAKE_PREFIX_PATH="C:/path/to/obs-sdk;C:/path/to/obs-deps-qt6;C:/path/to/obs-deps"
```

```bash
cmake --build build --config RelWithDebInfo
```

```bash
cmake --install build --config RelWithDebInfo --prefix dist
```

Releases are built with OBS 31.1.0 headers and Qt 6.8 (`obs-deps` 2025-05-23). Builds made with older
headers also run in newer OBS, not the other way round.

```
common/hpanels.hpp                 shared code: MirrorButton, HorizontalPanel
horizontal-controls/               plugin: Controls
horizontal-scene-transitions/      plugin: Scene Transitions
horizontal-studio-transitions/     plugin: Studio Mode transitions
```

Versions start at `1.0.1` and are shared by the three plugins; the release tag is `v<version>`
(set in `CMakeLists.txt`).

## Also for OBS

- [SceneWall](https://github.com/studiokrause/SceneWall): all your scenes as live thumbnails in one dock
- [Downstream Keyer with Thumbnails](https://github.com/studiokrause/obs-dsk-with-thumbnails): logos, lower thirds and tickers with live previews

---

<sub>Keywords: OBS Studio plugin, horizontal dock, horizontal toolbar, OBS controls panel, scene transitions dock,
Studio Mode transition panel, T-bar, quick transitions, compact OBS layout, live streaming, live production.</sub>

## License

GPL-2.0-or-later, same as OBS Studio – see [LICENSE](LICENSE).
