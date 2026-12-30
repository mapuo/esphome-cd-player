# ESPHome CD Player

A `640 × 172` LVGL touchscreen interface, compile-time theme set, localization package (`en`, `bg`), and bundled font collection for the Waveshare ESP32-S3-Touch-LCD-3.49 V1 paired with [mapuo/esphome-cd-audio](https://github.com "mapuo/esphome-cd-audio on GitHub").

Keeping the UI in its own repository leaves `esphome-cd-audio` as a headless USB optical-drive `microphone` component while letting ESPHome Device Builder pull the layout, themes, strings, and fonts straight from GitHub.

## Features

- `640 × 172` horizontal deck faceplate (`main_page`) with an animated spinning CD arc, status pill, `Title - Artist` CD-TEXT marquee, elapsed/remaining monospace readout (`MM:SS` or `Xh YYm ZZs`), track seek bar, overall disc percentage pill, and transport controls (`Prev`, `Play`/`Pause`, `Next`, `Repeat`, and dual-state `Stop`/`Eject`).
- Touch track picker (`track_picker_page`) backed by an LVGL `roller`.
- Hardware settings view (`settings_page`) toggled with `BOOT` (`GPIO0`) and controlled with `PWR` (`GPIO16`), showing drive vendor/model/serial, USB status, repeat mode, persistent time format toggle, and backlight off with tap-to-wake.
- Range-mode OTA progress screen (`ota_page`) that pauses playback and saves track/sector offset to NVS across firmware updates.
- Compile-time theming (`themes/*.yaml`) and localization (`i18n/*.yaml`) via ESPHome `substitutions:` and `packages:` with zero runtime lookup overhead.

## Required Component IDs

`ui/bar_640x172.yaml` expects these IDs in your board configuration:

| ID | Component | Purpose |
| --- | --- | --- |
| `cd_deck` | `microphone` (`platform: cd_audio`) | Transport commands, track/disc timers, repeat mode, CD-TEXT, and drive info |
| `cd_display` | `display` (`AXS15231`, `172 × 640`, `color_order: RGB`) | QSPI display rotated `90°` by LVGL to `640 × 172` |
| `cd_touch` | `touchscreen` (`axs15231`) | Touch input and wake-from-backlight-off handler |
| `lcd_backlight` | `light` | Backlight toggle from `settings_page` |

## Installation & Compile-Time Options

Add both repositories to your device YAML (works with both local ESPHome CLI and Home Assistant's ESPHome Device Builder):

```yaml
substitutions:
  theme: carbon_mustard
  lang: en

external_components:
  - source:
      type: git
      url: https://github.com
      ref: main
    components: [cd_audio]
    refresh: 1d

packages:
  cd_player_ui:
    url: https://github.com
    ref: main
    refresh: 1d
    files:
      - themes/\${theme}.yaml
      - i18n/\${lang}.yaml
      - ui/bar_640x172.yaml
```

Override the theme or language from the CLI without editing your YAML:
```bash
esphome run cd-sendspin.yaml -s theme carbon_mustard -s lang bg
```

## Adding a Theme or Language

• Themes (`themes/<name>.yaml`): Define `c_bg`, `c_card`, `c_btn`, `c_border`, `c_accent`, `c_accent_ink`, `c_eject`, `c_eject_ink`, `c_info`, `c_ok`, `c_ok_bg`, `c_text`, and `c_muted` under `substitutions:`.

• Languages (`i18n/<code>.yaml`): Copy `i18n/en.yaml` and translate the `s_*` keys. Keep multi-line strings (such as `s_screen_toggle`, `s_fmt_repeat_btn`, and `s_fmt_time_btn`) in single quotes so `\n` stays escaped for C++ lambdas.

## License

Code and YAML configurations are licensed under the Apache License 2.0.

## Third-Party Fonts

The font files under fonts/ remain under their upstream licenses:

• NotoSans-Medium.ttf and NotoSansMono-Regular.ttf — SIL Open Font License 1.1 (fonts/LICENSE-Noto.txt).

• tabler-icons.ttf — MIT License (fonts/LICENSE-tabler-icons.txt).
