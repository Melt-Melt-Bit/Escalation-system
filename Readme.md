# Atrum Escalation System — Theralis Planet Mod

## Overview

The **Escalation** system is Atrum's parallel progression mechanic running alongside the player on every sector. Atrum arrives on Theralis with a small pre-placed defense, then begins executing a sequence of **Priorities** — each a self-contained campaign objective with specific build goals. Once all 5 Priorities are complete, Atrum enters **Siege Mode**, their final and permanent state.

---

## Core Rules

- Atrum executes one Priority at a time, **strictly in order**
- Before advancing to the next Priority, Atrum **finishes all current construction** — no half-built structures left behind
- If the player **destroys or threatens** a structure from a previous Priority, Atrum **pauses current work** and diverts resources to respond
- Atrum **saves up resources first** before rebuilding a destroyed structure — no immediate panic rebuild
- Every destroyed structure is rebuilt at **Level+1** up to a cap of **Level 5**
- Atrum build costs are **globally increased** (nerfed) to prevent snowballing too fast
- Player has **no HUD indicator** of Atrum's current Priority — scouting is the only way to know

---

## Structure Level System

Each Atrum structure has 5 levels. Every time the player destroys it, Atrum rebuilds it one level higher. Levels represent a **fundamentally better structure** in every way — more HP, better function, stronger defense — not just cosmetic upgrades.

| Level | Rebuild condition | General quality |
|---|---|---|
| 1 | Initial build | Bare minimum, no defense |
| 2 | Rebuilt once | Weak walls added |
| 3 | Rebuilt twice | Mender added, more HP |
| 4 | Rebuilt three times | Turrets added |
| 5 | Rebuilt four times | Max fortification, hardest to destroy |

**Level cap:** 5. After level 5 is destroyed, Atrum rebuilds at level 5 again but **costs more resources each time**.

**Rebuild behavior:**
1. Structure is destroyed
2. Atrum notes the location and structure type
3. Atrum continues current Priority task
4. When resources are sufficient, rebuild is queued
5. If current Priority is still active for that structure → rebuild immediately after saving
6. If structure is from a previous Priority → handled by **Priority 4: Reinforce**

---

## Pre-placed Defense (Sector Start)

Before the player even lands, Atrum has already placed a minimal foothold. This is **not** part of any Priority — it represents their advance scouts.

**Starting placement:**
- 1 Atrum Core (smaller than player core)
- 2 Atrum Turrets (level 1, weak torpedo type)
- 4 Atrum Walls (level 1)
- No drills, no factories yet

This ensures the player cannot immediately rush and destroy the Atrum base in the first minutes. They have to build up first.

---

## Priority 1 — Extraction

**Objective:** Claim the nearest resource nodes and establish a supply chain

**Atrum goal:** Get resources flowing before the player does

**Build list:**
- Atrum Drills on nearest Ferrite and Saltite nodes
- Basic conveyors connecting to core
- 1 Junction buffer storage

**Defense built this phase:** None — purely economic, they are racing to claim nodes

**Threat to player:** Low. Units still spawning from core at T1 only.

**Player window:** This is the best time to deny resource nodes. Race Atrum to unclaimed ore. Build your own drill first and they cannot place theirs.

**Transition condition:** All target nodes have active drills and supply lines reach core

---

## Priority 2 — Perimeter

**Objective:** Secure and wall the base before expanding further

**Atrum goal:** Make the core unreachable without a real assault

**Build list:**
- Wall ring around core + Priority 1 drills
- 2 additional Atrum Turrets (level 1) facing likely player approach
- 1 Atrum Mender covering turrets

**Defense built this phase:** First real wall. Player can no longer casually walk units to the core.

**Threat to player:** Medium. Turrets start targeting scouting units. T1 + early T2 unit spawns.

**Player window:** Attack the walls before they finish. An incomplete perimeter has gaps. Once sealed it costs significantly more to breach.

**Transition condition:** Full perimeter is sealed and all turrets are operational

---

## Priority 3 — Production

**Objective:** Build factories and begin producing higher-tier units

**Atrum goal:** Stop relying on slow core spawns, manufacture real military units

**Build list:**
- 1–2 Atrum Factories (tier scales with available resources)
- Additional drills on Sulfurite if in range
- Conveyor lines from drills to factories
- 1 Vent Reactor if vent zone is accessible (major power upgrade)

**Defense built this phase:** Factories are guarded by existing perimeter. No new walls yet.

**Threat to player:** High. T2–T3 units begin appearing in waves. Factory output means more frequent and larger attacks.

**Player window:** The factory is the most critical target during this phase. Destroying it before it completes resets Atrum's unit production plan and buys significant time.

**Transition condition:** At least one factory is operational and producing units

---

## Priority 4 — Reinforce

**Objective:** Go back and upgrade all weak structures from Priority 1–2 using better resources

**Atrum goal:** Early drills and walls were built with weak materials. Now they fix that.

**Build list:**
- Rebuild Priority 1 drills at Level 2–3
- Upgrade walls to Level 2–3 (adds menders, thicker plating)
- Add turrets to previously undefended drill sites
- Repair any destroyed structures from previous priorities

**Defense built this phase:** Drill sites get their own local turret coverage for the first time. Previously easy raid targets become defended outposts.

**Threat to player:** Medium-High. Raids on drills become much more costly now.

**Player window:** Hit drills NOW before this phase completes. After Priority 4, every drill site has a turret. Raiding becomes a serious military operation instead of a quick strike.

**Transition condition:** All surviving Priority 1–3 structures upgraded to at least Level 2

---

## Priority 5 — Expansion

**Objective:** Push outposts toward the map center, claim remaining neutral resource nodes

**Atrum goal:** Deny the player mid-map resources and establish forward staging positions

**Build list:**
- 2–3 Atrum Outposts placed at map midpoint or nearest unclaimed nodes
- Each outpost has: 1 drill, 2 walls, 1 turret
- Conveyor lines back to main base
- Outpost positions chosen to cut off player expansion paths

**Defense built this phase:** Outposts are small but real. They block player expansion and force a military response.

**Threat to player:** Very High. Atrum now has territory beyond their starting hemisphere. Mid-map fights become necessary.

**Player window:** Outposts are built one at a time. Destroy each one as it's placed before it gets walls. An unwalled outpost is trivial to kill; a walled and turreted one is a miniature siege.

**Transition condition:** All target outpost positions are established and connected to supply chain

---

## Final State — Siege Mode

**Trigger:** Priority 5 complete

**What changes:**
- Atrum stops building new structures
- All resources now go toward unit production and rebuilding destroyed structures
- Wave frequency increases significantly
- Unit composition shifts toward T4–T5 heavy units
- Leviathan and Dreadkeel begin appearing in assault waves
- Atrum Vent Reactor (if built) overclocks — massively boosting factory output

**Atrum behavior in Siege Mode:**
- Continuously sends large mixed waves at player core
- Rebuilds destroyed structures immediately (resources saved faster now)
- No longer pauses for threats — full aggression mode

**Player goal:** Destroy Atrum core before Siege Mode overwhelms defenses. The longer Siege Mode runs, the harder it gets.

---

## Escalation State Summary

| Phase | Atrum focus | Player threat | Best player action |
|---|---|---|---|
| Start | Pre-placed defense | Very low | Scout immediately |
| Priority 1 | Resource extraction | Low | Race for neutral ore nodes |
| Priority 2 | Perimeter walls | Medium | Attack walls before sealed |
| Priority 3 | Factory production | High | Destroy factory ASAP |
| Priority 4 | Reinforce old structures | Medium-High | Raid drills before turrets arrive |
| Priority 5 | Mid-map expansion | Very High | Kill outposts one by one |
| Siege Mode | Full military assault | Extreme | Push for Atrum core |

---

## Rebuild Cost Scaling (Nerf)

To prevent Atrum from snowballing too aggressively:

| Rebuild number | Cost multiplier |
|---|---|
| Level 1 → 2 | 1.5× base cost |
| Level 2 → 3 | 2.0× base cost |
| Level 3 → 4 | 3.0× base cost |
| Level 4 → 5 | 4.5× base cost |
| Level 5 → 5 (repeated) | +1.0× each time |

This means repeatedly destroying a max-level structure still has strategic value — it drains Atrum's resource reserves significantly each time.
