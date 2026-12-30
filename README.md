# XC2-DRS-Lock (null-guarded)

Boot-safe **100% render resolution scale (DRS lock)** mod for **Xenoblade Chronicles 2 + Torna — The Golden Country** (v2.1.0, Title ID `0100E95004038000`, Build ID `F77F1559371C0EC6`).

## Why the null guards?

The standard `[Default Docked RRS 100% (720p)]` cheat from [ChanseyIsTheBest/NX-60FPS-RES-GFX-Cheats](https://github.com/ChanseyIsTheBest/NX-60FPS-RES-GFX-Cheats) dereferences `[[main+0x015E8598]+0x5C8]` unconditionally. When `enable_cheats_by_default=true` in Eden/yuzu-like emulators, that executes on the loading screen before the DRS object is initialized and hangs the game.

Wrapping both pointer loads in Atmosphere `0xC0` register conditionals (`C081F400 00000000 00010000`, i.e., `reg[F] > 0x10000`) ensures the cheat is a harmless no-op until the DRS struct is allocated.

## Resolution values

Replace `3F800000` with another IEEE-754 float if desired:

| Scale | Docked res | Hex |
|---:|---|---|
| 100% | 1280×720 | `3F800000` |
| 90% | 1152×648 | `3F666666` |
| 85% | 1088×612 | `3F59999A` |
| 75% | 960×540 | `3F400000` |

## Installation (Eden / yuzu-like)

Copy `XC2-DRS-Lock/` into:
```
<eden_files>/load/0100E95004038000/XC2-DRS-Lock/
```

## Credits

- Original RRS pointer/cheat offsets: [ChanseyIsTheBest/NX-60FPS-RES-GFX-Cheats](https://github.com/ChanseyIsTheBest/NX-60FPS-RES-GFX-Cheats)
- Documented as part of debugging [AlexSanz0902/turnip-sd865-z#62](https://github.com/AlexSanz0902/turnip-sd865-z/issues/62).
