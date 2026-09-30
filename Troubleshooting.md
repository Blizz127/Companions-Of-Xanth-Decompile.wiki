# Troubleshooting

- **Assets not found:** use `--data /path/to/game_assets` or the README’s `game_cd/XANTH/`, `original/` or `XANTH_DATA` discovery routes. Supply your own required files; this repository does not supply them.
- **SDL2 missing while building:** SDL2 development libraries are a documented prerequisite. Install the package appropriate to your Linux distribution; the README calls it `libsdl2-dev`.
- **No window or audio:** `--headless` explicitly disables both. Check the command you used.
- **Wrong disc/variant:** the verification target is the 1997 XANBUD budget CD. Other variants are not independently verified here.
- **Black screen, sound failure, controller not detected or permission error:** no confirmed release-specific fix is published. Report exact output and reproduction steps in [Issues](https://github.com/Blizz127/Companions-Of-Xanth-Decompile/issues). Controller support is not established by the user docs.

Do not attach retail files or private information to reports.

Source checked: 2026-09-30, [README snapshot](https://github.com/Blizz127/Companions-Of-Xanth-Decompile/blob/5e711dc767febce66a9297ac651636150386be6e/README.md).
