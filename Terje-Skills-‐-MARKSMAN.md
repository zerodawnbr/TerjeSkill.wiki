<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Zero Dawn Banner"> </p>


![badge1](https://img.shields.io/badge/DayZ-MARKSMAN-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-UNDER%20DEVELOPMENT-darkred?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)

# 🎯 Skill Tree: MARKSMAN

## under development

![Mod Banner](https://github.com/zerodawnbr/TerjeSkill/blob/main/images/shooter.png)

> Master the art of firearms and become the ultimate apex predator.

The **MARKSMAN** skill tree was created to represent a survivor's absolute progression in the use of long-range firearms and stealth tactics. Accuracy, breath control, invisibility, and lethal damage transform an ordinary survivor into a true combat ghost.

⚠️ **THE MARKSMAN'S BURDEN (Exclusive Path)**
By default, walking the path of the Sniper is a point of no return. Purchasing the first Marksman skill will **wipe and lock all other survival skill trees**. In return, the Marksman gains unparalleled lethality and learns to use the wilderness to their advantage (crafting bushcraft items using camouflage expertise).

---

# 🎯 Skills

The MARKSMAN tree contains **10 unique skills**, each representing a different aspect of sniper mastery.

| #  | Skill                        | Description                                                                                          |
| -- | ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| 1  | 👁️ **Steady Aim**            | Reduces weapon sway, providing a much steadier aim.                                                  |
| 2  | 🫁 **Controlled Breathing**  | Significantly reduces stamina consumption while holding breath through a scope.                      |
| 3  | 🔥 **Recoil Control**        | Improves weapon handling by reducing the recoil impact after each shot.                              |
| 4  | 🦅 **Eagle Eye**             | Enhances focus and awareness, allowing better target tracking at distances.                          |
| 5  | ⚡ **Quick Reload**           | Reduces the time required to reload rifles and magazines.                                            |
| 6  | 🌿 **Ghillie Master**        | Grants true invisibility against AI and zero noise movement when wearing Ghillie suits. Unlocks bushcrafting. |
| 7  | 💀 **Headhunter**            | Applies a massive damage multiplier to headshots.                                                    |
| 8  | 🛡️ **Piercing Shot**         | Bullets ignore target armor, transferring maximum health damage upon impact.                         |
| 9  | 🧘 **Calm Mind**             | High resistance to shock damage when aiming down sights, preventing you from dropping your weapon.   |
| 10 | ☠️ **Deadshot**              | A lethal opening attack. Deals catastrophic damage if the target is at full health.                  |

---

# 📈 Progression

Each skill has **5 progression levels**.
Players gain experience through actual combat: landing shots, securing kills, and mastering the distance.

    Level 1 → Level 2 → Level 3 → Level 4 → Level 5 (MAX)

The maximum level represents complete mastery of that skill, unlocking its full multiplier in the server settings.

---

# 👁️ 1. Steady Aim
> The first rule of sniping is a steady hand.

Improves basic weapon control and drastically reduces shot dispersion and weapon sway while aiming.

# 🫁 2. Controlled Breathing
> A good marksman knows how to freeze time.

Reduces stamina consumption while the player holds their breath, allowing for prolonged overwatch without exhaustion.

# 🔥 3. Recoil Control
> Recoil is the enemy of follow-up shots.

An experienced marksman can quickly recover their aim after each shot, reducing the visual kick of the weapon.

# 🦅 4. Eagle Eye
> Seeing the enemy before they see you.

Improves visual tracking and tactical awareness, ensuring that distant targets are easier to acquire.

# ⚡ 5. Quick Reload
> In combat, a few seconds can determine who lives and who dies.

Increases the speed at which the survivor reloads their weapon and manages magazines.

# 🌿 6. Ghillie Master
> Become one with the forest.

When wearing a Ghillie Suit (or parts), the sniper becomes undetectable. 
* **Invisibility:** AI (Zombies and Animals) will completely ignore you if you are crouching or prone.
* **Ghost Steps:** Completely silences your movement noise.
* **Bushcrafting:** Compensating for the loss of the Survival tree, this skill allows the sniper to craft wilderness items (Bows, Knives, Torches) with perfect durability.

# 💀 7. Headhunter
> One shot, one kill.

Applies a devastating bonus damage multiplier specifically calculated when the projectile hits the target's head.

# 🛡️ 8. Piercing Shot
> No vest can stop a perfect caliber.

Advanced ballistic knowledge allows the survivor's shots to penetrate armor, applying a calculated percentage of direct health damage to the target.

# 🧘 9. Calm Mind
> Under fire, a sniper never flinches.

Reduces the amount of shock damage received while aiming, ensuring the sniper doesn't pass out instantly from a counter-attack.

# ☠️ 10. Deadshot
> The final stage of evolution. The opening shot is always lethal.

The sniper's first strike is catastrophic. If the target is at nearly full health (above 95%), the shot receives a massive damage multiplier, usually resulting in an instant drop against players and apex predators (Bears/Wolves).

---

# 🎯 XP Gain & Progression

Experience for the MARKSMAN skill tree is earned purely through lethality and precision.

## 💀 Securing Kills
> Real combat is where knowledge is put to the test.

Killing enemies grants the bulk of your experience. Server owners can configure different XP values for Players, Infected, and Animals.

## 🎯 Headshot Mastery
> A true marksman knows where to aim.

A kill performed with a headshot multiplies the base XP gained.
*Example: Base Kill (50 XP) × Headshot Modifier (1.5) = 75 XP*

## 🔭 Long-Range Kills
> The greater the distance, the greater the challenge.

Kills performed beyond a specific distance threshold (e.g., 100 meters) grant a flat bonus of experience on top of the kill.

---

# ⚙️ Server Configuration (Skills.cfg)

The MARKSMAN mod is fully customizable. Upon starting the server, a new section will be generated inside your `Skills.cfg` profile file. Server owners have absolute control over the exclusivity of the tree, the XP rates, and the mathematical balance of every single perk.

## 👑 Marksman Core

| Parameter | Default | Description |
| :--- | :---: | :--- |
| `Skills.MarksmanIsExclusive` | `true` | If true, purchasing a Marksman perk will trigger a UI warning and wipe/block all other skill trees (Survival, Hunting, etc). Set to `0` to allow multi-classing. |

## 📈 Marksman Experience

| Parameter | Default | Description |
| :--- | :---: | :--- |
| `Skills.MarksmanKillSurvivorExp` | `50` | Experience gained when killing a player with a projectile. |
| `Skills.MarksmanKillInfectedExp` | `10` | Experience gained when killing an infected with a projectile. |
| `Skills.MarksmanKillAnimalExp` | `15` | Experience gained when killing an animal with a projectile. |
| `Skills.MarksmanHeadshotExpMod` | `1.5` | XP multiplier for securing a headshot kill. |
| `Skills.MarksmanLongShotDistMin` | `100.0` | Minimum distance (in meters) to trigger the Long Shot bonus. |
| `Skills.MarksmanLongShotExp` | `25` | Flat bonus experience awarded for a Long Shot. |

## ⚖️ Marksman Balance (The 10 Perks)

| Parameter | Default | Description |
| :--- | :---: | :--- |
| `Skills.MarksmanSteadyAimSwayMod` | `0.5` | Weapon sway reduction multiplier (Steady Aim). |
| `Skills.MarksmanBreathStaminaMod` | `0.25` | Stamina consumption reduction when holding breath. |
| `Skills.MarksmanRecoilMod` | `0.5` | Weapon recoil reduction multiplier. |
| `Skills.MarksmanReloadSpeedMod` | `1.2` | Reload animation speed multiplier (Quick Reload). |
| `Skills.MarksmanGhillieVisibilityMod`| `0.8` | Visibility and Noise reduction modifier when wearing Ghillie. |
| `Skills.MarksmanHeadhunterDmg` | `1.5` | Damage multiplier applied specifically to headshots. |
| `Skills.MarksmanPiercingDmg` | `0.5` | Bonus damage multiplier that bypasses armor. |
| `Skills.MarksmanCalmMindShockResist` | `0.5` | Shock resistance multiplier while aiming down sights. |
| `Skills.MarksmanDeadshotDmg` | `2.0` | Massive damage multiplier applied on the very first hit. |
| `Skills.MarksmanDeadshotHpMin` | `0.95` | Target's minimum HP required (95%) to trigger Deadshot. |

---

# 🧠 Skill Philosophy

> **"The weapon does not make the marksman. Experience does."**

The MARKSMAN skill tree was designed to reward the player through **practical, lethal experience**. The goal is not simply to increase character attributes, but to create a hardcore progression path that forces the player to make a choice: lose the comfort of standard survival skills, and become the apex predator of the server.

🎯 **Train.**

🔥 **Fight.**

☠️ **Master.**