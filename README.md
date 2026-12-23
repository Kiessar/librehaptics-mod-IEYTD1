# I Expect You To Die EventTap (clean-room LibreHaptics haptics)

Clean-room **0.1.0-beta** haptics mod for **I Expect You To Die** (Steam appid 587430, Unity IL2CPP).
Generated with EventForge from the game's own decompiled code (`dump.cs` -> extracted events -> hook
selection -> generated BepInEx plugin); 6 hooks, 6 LHFX rules,
6 effect tags, original first-pass mapping (no vendor code or assets).

Speaks the **LibreHaptics LH Native ABI** (64-byte `LH_EventPacket` over UDP 127.0.0.1:19800
+ Windows SHM ring; `SendSetActiveGame("pc-IEYTD1")`); the release asset is the `LhNative` variant.
The LibreHaptics Player forwards the packets to the vest/haptics device.

## Install

- **LibreHaptics Player (MODS tab, catalogue):** install the release asset; it drops `IEYTD1EventTap.dll` into
  `BepInEx/plugins`.
- **Manual:** copy `IEYTD1EventTap.dll ` from the release zip into `<game>/BepInEx/plugins/`.
- **Requires** BepInEx 6.0.0-be.788 (IL2CPP, with `BepInEx/interop`) installed in the game folder (the zip carries only the plugin DLL).

Config: `BepInEx/config/dev.chris.eventforge.ieytd1.cfg` (transport host/port/ActiveGame, capture). Runtime mapping override:
`<game>/BepInEx/config/EventForge/IEYTD1EventTap/mapping.json` (hot reload, no rebuild;
the same JSON is embedded in the DLL as `src/DefaultMapping.g.cs`).

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks (game events) | bus | intensity | fill/position | decay ms |
|---|---|---|---|---|---|
| `IEYTD1Shoot` | `Valve.VR.InteractionSystem.ArrowHand.FireArrow` | WEAPON_RECOIL | `0.50` | `front` | 150 |
| `IEYTD1Grab` | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.RequestFreezeState` | UI_FEEDBACK | `0.40` | `front` | 120 |
| `IEYTD1Damage` | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Damage` | CRITICAL_IMPACT | `0.85` | `front` | 220 |
| `IEYTD1Stun` | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.States.PlayerAliveState.StunByExplosion` | ENVIRONMENT | `0.70` | `both` | 350 |
| `IEYTD1Heal` | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Heal` | PLAYER_VITALS | `0.30` | `both` | 250 |
| `IEYTD1Death` | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Kill` | PLAYER_VITALS | `0.60` | `both` | 700 |

## Mapping

`mapping.json` is the source of truth; table in `docs/MAPPING.md`, tuning state and open items in
`docs/TUNING.md`. Check offline:

    python -m lhmodengine validate mapping.json
    python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run

## Build

    export EVENTFORGE_GAME_DIR="<game install dir>"
    ./scripts/build_release.sh 0.1.0-beta        # builds src/ (LhNative) -> dist/IEYTD1EventTap-0.1.0-beta.zip

`src/` is the generated plugin project (Plugin.cs, Defs.g.cs, Patches.g.cs, Runtime/); the mapping is
embedded with `python -m eventforge gen ... --default-mapping mapping.json`.

## Status

`0.1.0-beta`: built and installed offline, **playtest pending** (first in-game run = capture + tune).
`dev/` holds the extracted event list (`events.json`) and the extraction report.
