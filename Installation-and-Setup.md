# Installation and Setup

No release archive is published at this source check. Build from source on Linux using Git, CMake and GCC or Clang plus SDL2 development libraries (`libsdl2-dev` is the README’s package name).

```sh
git clone https://github.com/Blizz127/Companions-Of-Xanth-Decompile.git
cd Companions-Of-Xanth-Decompile
./scripts/build_port.sh
ctest --test-dir build
./build/xanth_port --data /path/to/game_assets
```

Supply your own retail game files in `game_cd/XANTH/`, `original/`, or the directory passed to `--data`. The README also documents `XANTH_DATA` and executable-relative discovery. Required presentation files include `XANTH_98.PIC`, `XANTH_99.PIC`, `XANTH_94.PIC`, `XANTH_91.PIC`, `XANTH_02.PIC`, `XANTHSTR.DAT`, `OBJECT.DAT` and the original sound files. None are included here.

The selected verification target is the 1997 XANBUD budget CD. The README’s mention of floppy assets does not establish that variant’s compatibility.

Windows 11 builds are documented with CMake 3.16+, Visual Studio 2022 or MinGW-w64 and SDL2 development libraries. Follow [the README](https://github.com/Blizz127/Companions-Of-Xanth-Decompile#building-the-native-port). macOS, Steam Deck/Game Mode setup and controller support are not verified in the published user docs.

For matching-decompilation reproduction, use [Reproduction](https://github.com/Blizz127/Companions-Of-Xanth-Decompile/blob/main/docs/REPRODUCE.md) with your own selected disc. Matching verification and native playability are separate claims.

Source checked: 2026-09-30, [README snapshot](https://github.com/Blizz127/Companions-Of-Xanth-Decompile/blob/5e711dc767febce66a9297ac651636150386be6e/README.md).
