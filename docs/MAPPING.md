# I Expect You To Die EventTap — mapping (0.1.0-beta)

`mapping.json` (LHFX v1.1, 6 rules -> 6 effect tags) for **I Expect You To Die** (`pc-IEYTD1`, Steam appid 587430).

First-pass original design: each rule fires one LHFX effect on one hook (`on`, plus optional `when` condition and `cooldown_ms`/`mutex`). Edit in the LH Mapper / LH Editor; verify offline with `python -m lhmodengine validate mapping.json` and `python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run`.

## Rules

| # | event (`on`) | when | effect tag | effect name | bus | intensity | zone/fill | decay ms | cooldown ms | mutex |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `Valve.VR.InteractionSystem.ArrowHand.FireArrow` | — | `IEYTD1Shoot` | Projectile / arrow fire | WEAPON_RECOIL | `0.50` | Torso/`front` | 150 | 80 | — |
| 2 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.RequestFreezeState` | — | `IEYTD1Grab` | Item grab / freeze | UI_FEEDBACK | `0.40` | Torso/`front` | 120 | 80 | — |
| 3 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Damage` | — | `IEYTD1Damage` | Player damage | CRITICAL_IMPACT | `0.85` | Torso/`front` | 220 | 80 | — |
| 4 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.States.PlayerAliveState.StunByExplosion` | — | `IEYTD1Stun` | Stunned by explosion | ENVIRONMENT | `0.70` | Torso/`both` | 350 | 400 | — |
| 5 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Heal` | — | `IEYTD1Heal` | Heal | PLAYER_VITALS | `0.30` | Torso/`both` | 250 | 300 | — |
| 6 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Kill` | — | `IEYTD1Death` | Player death | PLAYER_VITALS | `0.60` | Torso/`both` | 700 | 1000 | — |

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks | bus | tags |
|---|---|---|---|
| `IEYTD1Shoot` | `Valve.VR.InteractionSystem.ArrowHand.FireArrow` | WEAPON_RECOIL | combat, shoot |
| `IEYTD1Grab` | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.RequestFreezeState` | UI_FEEDBACK | item |
| `IEYTD1Damage` | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Damage` | CRITICAL_IMPACT | damage |
| `IEYTD1Stun` | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.States.PlayerAliveState.StunByExplosion` | ENVIRONMENT | impact, explosion |
| `IEYTD1Heal` | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Heal` | PLAYER_VITALS | heal |
| `IEYTD1Death` | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Kill` | PLAYER_VITALS | death |
