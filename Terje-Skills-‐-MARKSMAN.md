<p align="center">
  <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Zero Dawn Banner">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/DayZ-MARKSMAN-darkred?style=for-the-badge&logo=steam" alt="DayZ Marksman">
  <img src="https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge" alt="Version 1.0">
  <img src="https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge" alt="Made By ZeroDawnBR">
  <img src="https://img.shields.io/badge/Status-UNDER%20DEVELOPMENT-darkred?style=for-the-badge" alt="Status Under Development">
</p>

# 🎯 Skill Tree: MARKSMAN

<p align="center">
  <img src="https://github.com/zerodawnbr/TerjeSkill/blob/main/images/shooter.png" alt="Mod Banner">
</p>

> *Master the art of firearms and become the ultimate apex predator.*

The **MARKSMAN** skill tree was created to represent a survivor's absolute progression in the use of long-range firearms and stealth tactics. Accuracy, breath control, invisibility, and lethal damage transform an ordinary survivor into a true combat ghost.

⚠️ **THE MARKSMAN'S BURDEN (Exclusive Path)**  
By default, walking the path of the Sniper is a point of no return. Purchasing the first Marksman skill will **wipe and lock all other survival skill trees**. In return, the Marksman gains unparalleled lethality and learns to use the wilderness to their advantage.

---

## 🎯 Skills Overview

The MARKSMAN tree contains **10 unique skills**, each representing a different aspect of sniper mastery.

| # | Skill | Description |
| :--- | :--- | :--- |
| **1** | 👁️ **Steady Aim** | Reduces weapon sway. At max level, the weapon freezes completely. |
| **2** | 🫁 **Controlled Breathing** | Reduces stamina drain while holding breath, reaching 0% drain at max level. |
| **3** | 🔥 **Recoil Control** | Improves weapon handling by reducing the recoil impact after each shot. |
| **4** | 🦅 **Eagle Eye** | Unlocks a Tactical HUD that tracks targets (AI/Players) up to 500m. |
| **5** | ⚡ **Quick Reload** | Reduces the time required to reload rifles and magazines. |
| **6** | 🌿 **Ghillie Master** | Grants true invisibility and absolute silence against AI when wearing Ghillies. |
| **7** | 💀 **Headhunter** | Applies a massive damage multiplier to headshots. |
| **8** | 🛡️ **Piercing Shot** | Grants an absolute damage absorption shield (God Mode) at max level. |
| **9** | 🧘 **Calm Mind** | High resistance to shock damage when aiming down sights. |
| **10**| ☠️ **Deadshot** | A lethal opening attack. Deals catastrophic direct health damage bypassing armor. |

---

## 📈 Progression System

Each skill has **5 progression levels**, scaling mathematically by **20% per level**, reaching ultimate perfection (**100%**) at Level 5.

`Level 1 (20%) ➔ Level 2 (40%) ➔ Level 3 (60%) ➔ Level 4 (80%) ➔ Level 5 (100% - MAX)`

Players gain experience strictly through actual combat: landing shots, securing kills, and mastering extreme distances.

---

## 📖 Detailed Skill Anatomy

### 👁️ 1. Steady Aim
> *The first rule of sniping is a steady hand.*

Improves basic weapon control. At Level 5, the crosshair freeze is absolute, transforming the survivor's arms into a concrete tripod.

### 🫁 2. Controlled Breathing
> *A good marksman knows how to freeze time.*

Reduces stamina consumption while holding breath through a scope. Scales by 20% per level. At **Level 5**, stamina drain drops to zero, allowing for infinite overwatch.

### 🔥 3. Recoil Control
> *Recoil is the enemy of follow-up shots.*

An experienced marksman can quickly recover their aim after each shot, reducing the visual kick and recoil physics of the weapon.

### 🦅 4. Eagle Eye
> *Seeing the enemy before they see you.*

Unlocks an Augmented Reality Tactical HUD. Scanning the horizon with a raised weapon will lock a red tracking box on any living entity (Players, Infected, Animals). The tracking distance scales with the skill level:
* **Level 1:** 100 meters
* **Level 2:** 200 meters
* **Level 3:** 300 meters
* **Level 4:** 400 meters
* **Level 5:** 500 meters

### ⚡ 5. Quick Reload
> *In combat, a few seconds can determine who lives and who dies.*

Increases the animation speed at which the survivor reloads their weapon and manages magazines.

### 🌿 6. Ghillie Master
> *Become one with the forest.*

When wearing a Ghillie Suit (or parts) and staying low (crouched/prone), the sniper becomes undetectable.
* **Invisibility:** At Level 5, the visibility coefficient drops to zero. AI will completely ignore you.
* **Ghost Steps:** Sound emission is muted. Predators won't hear your approach.
* **Bushcrafting:** Compensates for the loss of the Survival tree by allowing the crafting of flawless wilderness items.

### 💀 7. Headhunter
> *One shot, one kill.*

Applies a devastating bonus damage multiplier specifically calculated when the projectile hits the target's head/brain hitbox.

### 🛡️ 8. Piercing Shot
> *A true juggernaut of the wild.*

Grants extreme physical resilience. At Level 5, the survivor gains a "God Mode" armor mechanic, instantly regenerating 98% of received Health and Shock damage from bullets, animal attacks, and infected.

### 🧘 9. Calm Mind
> *Under fire, a sniper never flinches.*

Reduces the amount of shock damage received while aiming, ensuring the sniper doesn't pass out instantly from a counter-attack or explosion.

### ☠️ 10. Deadshot
> *The final stage of evolution. The opening shot is always lethal.*

The sniper's first strike is catastrophic. If the target is at nearly full health (above 95%), the projectile ignores vest/helmet armor zones and deals massive raw damage directly to the target's global health pool, usually resulting in an instant drop.

---

## 🎯 XP Gain & Combat Mechanics

Experience for the MARKSMAN skill tree is earned purely through lethality and precision.

### 💀 Securing Kills
Killing enemies grants the bulk of your experience. Server owners can configure different XP values for Players, Infected, and Animals to balance the grind.

### 🎯 Headshot Mastery
A kill performed with a headshot multiplies the base XP gained.
*(Example: Base Kill (50 XP) × Headshot Modifier (1.5) = 75 XP)*

### 🔭 Long-Range Kills
Kills performed beyond a specific distance threshold (e.g., 100 meters) grant a flat bonus of experience on top of the kill calculation.

---

## ⚙️ Server Configuration (`Skills.cfg`)

The MARKSMAN mod is fully customizable. Upon starting the server, a new section will be generated inside the `Skills.cfg` profile file. Server owners have absolute control over the exclusivity of the tree, the XP rates, and the mathematical balance of every single perk.

### 👑 Marksman Core
| Parameter | Default | Description |
| :--- | :---: | :--- |
| `Skills.MarksmanIsExclusive` | `true` | If true, purchasing a Marksman perk will trigger a UI warning and wipe/block all other skill trees. Set to `false` to allow multi-classing. |

### 📈 Marksman Experience
| Parameter | Default | Description |
| :--- | :---: | :--- |
| `Skills.MarksmanKillSurvivorExp` | `50` | Experience gained when killing a player with a projectile. |
| `Skills.MarksmanKillInfectedExp` | `10` | Experience gained when killing an infected with a projectile. |
| `Skills.MarksmanKillAnimalExp` | `15` | Experience gained when killing an animal with a projectile. |
| `Skills.MarksmanHeadshotExpMod` | `1.5` | XP multiplier for securing a headshot kill. |
| `Skills.MarksmanLongShotDistMin` | `100.0` | Minimum distance (in meters) to trigger the Long Shot bonus. |
| `Skills.MarksmanLongShotExp` | `25` | Flat bonus experience awarded for a Long Shot. |

### ⚖️ Marksman Balance (The 10 Perks)
| Parameter | Default | Description |
| :--- | :---: | :--- |
| `Skills.MarksmanSteadyAimSwayMod` | `0.5` | Weapon sway reduction multiplier. |
| `Skills.MarksmanBreathStaminaMod` | `0.25` | Stamina consumption reduction when holding breath. |
| `Skills.MarksmanRecoilMod` | `0.5` | Weapon recoil reduction multiplier. |
| `Skills.MarksmanReloadSpeedMod` | `1.2` | Reload animation speed multiplier. |
| `Skills.MarksmanGhillieVisibilityMod`| `0.8` | Visibility and Noise reduction modifier when wearing Ghillie. |
| `Skills.MarksmanHeadhunterDmg` | `1.5` | Damage multiplier applied specifically to headshots. |
| `Skills.MarksmanPiercingDmg` | `0.5` | Bonus damage multiplier that bypasses armor. |
| `Skills.MarksmanCalmMindShockResist` | `0.5` | Shock resistance multiplier while aiming down sights. |
| `Skills.MarksmanDeadshotDmg` | `2.0` | Massive damage multiplier applied on the very first hit. |
| `Skills.MarksmanDeadshotHpMin` | `0.95` | Target's minimum HP required (95%) to trigger Deadshot. |

<br>

> **"The weapon does not make the marksman. Experience does."**
> 
> *Train. Fight. Master.*