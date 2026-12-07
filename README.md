# TrayOverflowList

A Windhawk mod that displays the Windows 11 hidden tray icons as a vertical list, with icons on the left and application names on the right.

**Stable version: 0.2.0** · [Русская инструкция](docs/README.ru.md)

![Tray icons displayed as a vertical list with application names](docs/images/preview.png)

## Features

- Uses the original tray icon controls for clicks, context menus, and dragging.
- Keeps the native flyout background and derives width from the original grid measurements.
- Recalculates the width when the number of icons changes, including while startup applications load after a reboot.
- Trims long names with an ellipsis and provides vertical scrolling for long lists.
- Hides configurable technical name endings such as `.Root`, `.App`, and `.Runner`, without changing the Windows name source.
- Uses tooltip or automation text when Windows reports only the shared host name `Windhawk mod` or `Windows Explorer`.
- Speeds up outside-click dismissal, including other taskbar buttons and right-clicks on the chevron, while retaining native left-click chevron timing.
- Offers a row height setting. The right edge correction is fixed at 1 px.
- Uses collection, template, data-context, size, and scroll events with bounded layout follow-ups; width recalculation adds no timers.

## Compatibility

The release implementation was built, installed, and confirmed working by the user on 2026-12-08 on **Windows 11 26H2 build 26300.9974, x64, Windhawk 2.0.0-beta.1**. The checks covered left/right chevron clicks, clicks elsewhere on the taskbar, tray icon context menus, and dragging/reordering icons.

The precise left-chevron exclusion uses the primary x64 taskbar's actual bounds. Unknown or unsupported geometry retains the native wait. ARM64 runtime behavior, secondary taskbars, other Windows builds, and display languages have not been verified. This mod uses internal tray interfaces; Windows updates can affect compatibility.

Click detection samples current mouse-button state, so very short released clicks can retain the native wait. Windows' invisible cursor margin around the flyout is preserved.

## Install

1. Install and open [Windhawk](https://windhawk.net/).
2. Choose **Create a new mod** and replace the template with the complete contents of [`tray-overflow-list.wh.cpp`](tray-overflow-list.wh.cpp).
3. Click **Compile** and enable the mod if needed.
4. Open the hidden tray icons flyout.

To update an existing installation, replace its source with the same file and compile. Do not enable two copies of this mod at once.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `hiddenNameSuffixes` | `.Root, .App, .Runner` | Comma-separated endings to remove from the end of labels, ignoring case. Leave empty to keep original names. |
| `rowHeight` | `33` | Row height in pixels. `0` keeps the native height. Custom values are applied from `20` upward. |

Settings changes reload the mod to restore native dimensions first. Reopen the flyout afterward. For example, `WhatsApp.Root` becomes `WhatsApp`, while `MicaForEveryone.App` becomes `MicaForEveryone`. Internal dots and unlisted endings are preserved. Consecutive listed endings are removed until none remain; the label is never reduced to an empty string.

## Troubleshooting

- **The panel remains narrow after reboot:** check that version 0.2.0 is enabled and that there is only one active copy. If it persists, report the Windows build and whether reopening the flyout changes the result.
- **Layout or highlight problems:** temporarily disable other mods that alter hidden tray icon geometry and compare the result.
- **Windows update breaks the mod:** disable it in Windhawk. Restart Explorer if the original panel layout does not return.

When reporting a problem, include the mod version, Windows build, display scaling, other tray layout mods, reproduction steps, and a screenshot if useful.

## Source and validation

The repository contains one release source file. Release 0.2.0 includes the shared-host label fix and outside-click dismissal changes. Row height remains 33 px by default and suffix cleanup stays configurable.

Review found no actionable code defects. Native tests cover name fallback, suffix cleanup, real XAML timer transitions and restoration, scoped callback lifetime, and the explicit geometry helper ABI with owned wrapper copies. The exact candidate was installed and its loaded DLL and source hashes checked before the user's live verification. The review follow-up respects swapped mouse buttons, preserves automation-name priority for an empty app name, and restores layout even if timer restoration needs a retry. Tests exercise normal/swapped button configurations and injected timer-set failure paths. The final 0.2.0 build was also installed, verified loaded, and checked by the user for opening and closure. The upstream PR validator passed with zero errors/review items; DLL builds passed for x64 and ARM64. Automated Explorer UI testing was not performed.

See [CHANGELOG.md](docs/CHANGELOG.md) for the release history and [NOTICE.md](docs/NOTICE.md) for attribution.

## License

GPL-3.0-only. See [LICENSE](LICENSE). The source includes helpers derived from other GPL-licensed Windhawk tray mods; their existing attribution is retained.
