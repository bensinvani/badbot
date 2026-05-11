# BadBot

A third-person drone combat game built in **Unreal Engine 5.4** entirely with **Blueprints**. The player possesses a flying combat drone, fights through three escalating waves of enemy drones, and faces a final boss in a single-arena gameplay loop.

Built as a guided learning project (Udemy UE5 course follow-along) to practice Blueprint scripting, Enhanced Input, gameplay interfaces, wave-based AI spawning, projectile systems, and Niagara VFX. All gameplay logic, asset wiring, and level scripting were implemented by hand following the course material.

---

## Gameplay overview

| | |
|---|---|
| **Player** | Possesses a flying drone pawn with full 3D movement and look-direction aiming. Fires energy blaster beams from the mouse/controller input. |
| **Phase 1** | First wave of standard enemy drones — light pressure to teach the player the controls. |
| **Phase 2** | Second wave with more enemies and faster fire cadence. |
| **Phase 3** | Final wave preceding the boss — heaviest standard-enemy pressure. |
| **Boss** | A heavier drone (`BP_BotBoss`) with its own projectile type (`BP_BossBlasterBeam`) and attack pattern. Defeating it ends the game. |
| **HUD** | `WBP_OverlayHUD` displays player health and combat state. |

Enemy drones rotate to face the player and fire blaster beams along the player's direction. Damage is routed through a Blueprint interface so any actor can receive hits uniformly.

---

## Skills demonstrated

- **Blueprint architecture** — base/derived class pattern (`BP_BlasterBeam` → player/enemy/boss variants; `BP_Bot` → `BP_BotBoss`).
- **Blueprint interfaces** — `BPI_Damageable` decouples damage dealers from damage receivers.
- **Enhanced Input system** — modern UE5 input via `IMC_Bot` Input Mapping Context and `IA_Move` / `IA_Look` / `IA_Fire` Input Actions.
- **Pawn / GameMode wiring** — custom `BP_BadBotGameMode` with a possessable drone pawn.
- **Spawner / wave AI** — `BP_BotSpawner` orchestrates three-phase wave progression and culminates in the boss spawn.
- **Projectile physics** — energy blaster beams as Blueprint actors with collision, hit detection, and VFX/SFX feedback.
- **Niagara VFX** — `NS_BeamBurst` for hit and impact bursts.
- **UMG HUD** — health and gameplay state overlay widget bound to the player pawn.
- **Audio** — sound effects routed through attenuation (`Att_Drone`) for spatial falloff.

---

## Project structure

```
BadBot.uproject
Config/
└── DefaultInput.ini, DefaultGame.ini
Content/
├── Blueprints/
│   ├── BotPawn/             BP_BotPawn — player-controlled drone
│   ├── Drone/               BP_Bot, BP_BotBoss, BP_BotSpawner
│   ├── BlasterBeam/         BP_BlasterBeam (base)
│   │                        + BP_PlayerBlasterBeam
│   │                        + BP_EnemyBlasterBeam
│   │                        + BP_BossBlasterBeam
│   ├── SmallSphere/         BP_SmallSphere, BP_SphereSpawner (early prototype)
│   ├── Input/               IMC_Bot, IA_Move, IA_Look, IA_Fire
│   ├── UI/                  WBP_OverlayHUD
│   ├── interface/           BPI_Damageable (damage interface)
│   └── Game/                BP_BadBotGameMode
├── Assets/
│   ├── Drone/               Drone mesh, materials (M_Drone, M_DroneGlass), textures
│   ├── BlasterBeam/         Projectile mesh
│   ├── SmallSphere/         Sphere mesh + material
│   ├── LevelSphere/         Level sphere mesh
│   ├── FX/                  NS_BeamBurst Niagara system
│   └── Sounds/Drone/        SFX_EnergyRifle variants + Att_Drone attenuation
└── Maps/
    ├── BotLevel.umap        Main gameplay level
    └── TestingLevel.umap    Sandbox / prototyping level
```

---

## Key systems at a glance

| System | Class / asset | What it does |
|---|---|---|
| Player pawn | `BP_BotPawn` | Possessable drone with Enhanced Input movement, look, and fire. |
| Enemy AI | `BP_Bot` | Rotates toward the player pawn each tick; fires `BP_EnemyBlasterBeam` on cooldown. |
| Boss | `BP_BotBoss` | Derived from `BP_Bot`; higher health, custom projectile, distinct fire pattern. |
| Wave spawner | `BP_BotSpawner` | Spawns enemies in three phases, then triggers the boss encounter. |
| Damage interface | `BPI_Damageable` | `ApplyDamage(amount)` implemented by pawn, enemies, and boss. |
| Projectiles | `BP_BlasterBeam` family | Forward-moving actor with hit detection, calls `ApplyDamage` via interface. |
| HUD | `WBP_OverlayHUD` | Player health bar and gameplay state. |
| VFX | `NS_BeamBurst` | Niagara burst played on hit / spawn. |
| Game mode | `BP_BadBotGameMode` | Default pawn = `BP_BotPawn`, default HUD widget setup. |

---

## Requirements

- **Unreal Engine 5.4**
- **Windows 10 / 11** (project tested on Windows)
- **Git LFS** for cloning (large binary assets are stored via LFS)

---

## Getting started

```bash
git lfs install
git clone https://github.com/bensinvani/badbot.git
```

1. Open `BadBot.uproject`. If prompted, right-click the file → **Switch Unreal Engine version → 5.4**.
2. In the Editor, open `Content/Maps/BotLevel`.
3. Hit **Play**.

Controls (Enhanced Input):

| Action | Key |
|---|---|
| Move | WASD |
| Look | Mouse |
| Fire | Left mouse button |

---

## Credits

- **Gameplay, Blueprints, level scripting:** Ben Sinvani
- **Course material:** Udemy UE5 drone-combat tutorial (followed as a guided learning project)
- **Environment art:** Third-party UE Marketplace asset pack (not included in this public repository per Epic's Marketplace EULA)
- **Engine:** Unreal Engine 5.4 — © Epic Games

---

## License

Gameplay code and Blueprints in this repository are released for **portfolio and educational viewing**. Third-party marketplace assets that may be used inside the editor are **not** redistributed here and retain their original licenses.
