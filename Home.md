# SimpleNES

Win32 SNES emulator skeleton in C++17 with no external dependencies: only the
Windows API and OpenGL 1.1.

**Current release: 0.3.0 "Bus and CPU"** — the 65816 core and the address bus
are in: loading a ROM executes its code and the window shows a live CPU status
panel. Cartridge loading (also from `.zip`), ten savestate slots per game, audio
and joypad settings in `simple_snes.ini`, US English interface and a Super
Famicom icon in both executables.

## Status at a glance

| Area | State |
| --- | --- |
| Cartridge loading | Working: `.smc/.sfc/.fig/.swc/.bin`, ROMs inside `.zip`, copier header, LoROM/HiROM, CRC32. |
| Savestates | Working: 10 slots per ROM, versioned format. |
| Settings | Working: sample rate, volume, Joy 1 and Joy 2 maps. |
| Video | Working: GDI and OpenGL 1.1 backends, hot-swappable. |
| Audio | Settings only: nothing is generated or played yet. |
| Input | Rebinding works, but the keys are not read by the emulation loop yet. |
| Machine | 65816 and bus working; no PPU or APU, so the picture is a CPU status screen. |

## Links

- [Roadmap](Roadmap) — what is left, in milestones from 0.3.0 to 1.0.0.
- [Releases](https://github.com/Dragonfire51/SimpleNES/releases) — both
  executables and `SHA256SUMS`.
- [README](https://github.com/Dragonfire51/SimpleNES/blob/main/README.md) —
  layout, build instructions and file formats.
- [Source](https://github.com/Dragonfire51/SimpleNES) — the code itself.

## Building

```bash
make                # snes_emu64.exe and snes_emu32.exe (MinGW-w64)
```

## Running

```bash
snes_emu64.exe game.sfc      # or game.zip, or drop it on the window
```

Settings, battery saves and savestates are written next to the executable
(`simple_snes.ini`, `<rom>.srm`, `<rom>.slotN.sst`).
