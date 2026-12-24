# Medieval Fortress – Unreal Engine FPS (Assignments 1 + 2)

A first-person medieval shooter made in **Unreal Engine 5 (Blueprints only)**.
Both course assignments are combined into a single game: the shooter base (Assignment 1) and the animation/interaction layer (Assignment 2).

- **Engine version:** UE 5.___ (open `ShooterProject.uproject`)
- **Main map:** `Content/.../L_Main`
- **Goal:** infiltrate the fortress and defeat **every guard and the boss**.

---

## Controls
| Key | Action |
|---|---|
| WASD | Move |
| Mouse | Look |
| Shift | Sprint |
| Space | Jump |
| Left Mouse | Shoot / throw |
| Tab | Switch weapon |
| E | Interact (collect pouches/chest, put out torches) |

---

## Features

### Assignment 1 – Shooter base
- **Two weapons** built on one parent class (`BP_WeaponBase` → `BP_Weapon_Bow`, `BP_Weapon_Axe`). Weapons are picked up by overlap; **Tab** switches by visibility (no spawning).
- **Physics projectiles** (`BP_ProjectileBase` → `BP_Arrow`, `BP_ThrownAxe`, `BP_EnemyArrow`, `BP_BossAxe`).
- **Ammo:** max 50 per weapon, "No bullets!" when empty. **10 ammo pickups** spawn at random among the ammo spawn points; a pickup can't be collected without its weapon.
- **Guards** patrol between points, detect the player, chase, give up, and cause **game over** on contact. Guard health is shown in **green for 5 s** when hit. Walls block both vision and shots.
- **Victory** when all guards (including the boss) are dead.

### Assignment 2 – Animations & interaction
- **Guards (Mixamo):** walk on patrol, idle at each patrol point, run when chasing, play a **death animation and stay down**.
- **Animals:** ravens with **Idle** (pecking) and **Alert** (turn away and fly off with irregular wing flaps); shot ravens play a death animation and ragdoll.
- **Animated environment:** torches with irregular flickering fire and light; pressing **E** extinguishes them (fire and light fade out together).
- **Collectibles with points by type:** small pouch (5–20), large pouch (30–50), chest (100). They glow with their own light, and an **E prompt** appears on the HUD when looking at an interactable.

### Extras
- **HUD:** health bar, ammo, coins, crosshair with a red **hit marker**.
- **Guard animations:** aim + release shoot montage (the arrow spawns on an anim notify, so a guard interrupted mid-aim does not shoot), hit reactions from front/back, three deaths (headshot / front / back).
- **Sentinel archers** on the walls: longer sight, never chase, hold position when they lose the player.
- **Boss (Paladin):** throws a spinning axe that flies past the player, slows down and returns to his hand; then chases for a few seconds and throws again; once alerted he never gives up.
- **Accurate aiming:** the aim point is traced from the camera, and arrows fly from the bow towards it.
- Invisible blockers around the map, custom `Interact` trace channel for interactions.

---

## ⚠️ Differences from the assignment spec
1. **Weapon 1 damage by hit region** (head 100 / torso 50 / legs 20) instead of a fixed 10.
2. **Guard health:** 100 and 500 (boss) instead of 100 and 200.
3. **Weapon 2:** starts with 2 and pickups give 2 (instead of 5 and 5–10).
4. **Give-up rule:** guards give up after **7 s without seeing the player** (instead of 7 s from the start of the chase).
5. **Detection:** sight cone + short proximity radius (instead of proximity only).
6. **Several guards** (normal, sentinel and boss); victory = kill all of them.
7. **The player has health** and can die from damage.
8. **Game over message** shows for 10 s when caught (5 s when killed) instead of 30 s.
9. **No white/red colour coding:** weapons and ammo use textured models; the model shape identifies each type.
10. **Guard combat:** on spotting the player a guard alerts for 3 s, shoots, then alternates between chasing and shooting (instead of following for 3 s and then chasing). A guard that gets shot enters combat instead of continuing its patrol.

## Known issues
- **Boss axe damage:** the boss's thrown axe flies, spins and returns to his hand correctly, but it currently **does not damage the player**. The boss's close-range attack still causes game over.
- **Project organization:** the Content folders and some Blueprint graphs are not fully organized yet. A few graphs still need comment boxes and tidier wiring, and some imported asset packs keep the folder structure they came with from Fab.

---

## Credits
Third-party assets used (please check each licence; CC-BY assets require attribution):
- Raven – Rigged & Animated Common Raven – **KasitStudio** (Fab)
- Stylish Fire VFX (Fab)
- Medieval Castle Walls, Medieval Castle Tower 4, Medieval Building, Medieval Well, Medieval Torch (Fab)
- Barking Abbey Gate (3D scan), Mud Surface Scan, Forest mud puddle, Ground (Fab)
- Gothic Environment (Fab)
- Quixel **Megascans** surfaces and props
- Characters and animations: **Mixamo** (Adobe)
- E key prompt icon: made for this project
