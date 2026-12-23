# I Expect You To Die EventTap — tuning state (0.1.0-beta)

## Status

- **Built and installed offline, not yet playtested.** No in-game capture exists yet, so every
  intensity/decay/cooldown number in `mapping.json` is a first-pass design value (own design, clean-room).
- First playtest run: start the LibreHaptics Player (LH Native, UDP 19800) and the game, play 2-3 min,
  then read `<game>/BepInEx/eventforge/*events.jsonl` / `BepInEx/LogOutput.log` to see which hooks fired.

## Target

- **I Expect You To Die** Steam appid 587430, `IEYTD.exe`, folder `I Expect You To Die`, Unity IL2CPP,
  BepInEx 6.0.0-be.788, `IEYTD1EventTap.dll`.
- Plugin guid `dev.chris.eventforge.ieytd1`, active game `pc-IEYTD1`, variant `LhNative`.
- 6 hooks / 6 rules / 6 effect tags.

## Hooks (from `src/generation.json`)

| event id | category | score |
|---|---|---|
| `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Damage` | damage | 0.87 |
| `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Heal` | item | 0.82 |
| `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Kill` | death | 0.7 |
| `SchellGames.Spectre.Assets.Scripts.Interactables.Player.States.PlayerAliveState.StunByExplosion` | impact | 0.69 |
| `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.RequestFreezeState` | status | 0.65 |
| `Valve.VR.InteractionSystem.ArrowHand.FireArrow` | combat | 0.56 |

## Rebuild / re-tune

- Mapping only (no rebuild): edit `mapping.json` and copy it to
  `<game>/BepInEx/config/EventForge/IEYTD1EventTap/mapping.json` (hot reload).
- Ship a changed default mapping: embed it (`eventforge gen ... --default-mapping mapping.json` or update
  `src/DefaultMapping.g.cs` + `src/mapping.default.json`), then
  `EVENTFORGE_GAME_DIR=<game dir> ./scripts/build_release.sh <version>`.
- A hook that never fires while the game clearly does the action is a wrong hook, not a tuning problem:
  pick another candidate from `dev/events.json` and regenerate.

## Open items

- First playtest capture: hook fire counts per rule, parameter ranges (`eventforge analyze`), then tune.
- Intensity ladder confirmed by vest feel; add `mutex`/`cooldown_ms` if sibling hooks double-fire.
