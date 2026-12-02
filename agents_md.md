# AGENTS.md — Project Blueprint & Agent Instructions

## 1. Project Identity & Vision
* **Working Title:** `DAEMON CIRCUIT` *(100% original IP — feel free to rename)*
* **Elevator Pitch:** A daily, seeded cyberpunk-inspired tactical program-battler built for **Reddit's Game of the Day Hackathon (Devvit Web)**. Players jack into a freshly generated interconnected Server Network each day, bringing their custom **Deck of Programs** to battle through a mini-tournament gauntlet of Security Daemons, harvest **Credits** and **Data**, and upgrade their decks for future runs.
* **Core Fantasy:** Feeling pulled into a living, glowing, interconnected digital network—routing from node to node, clashing programs in snappy, tactical 1v1/squad encounters (inspired by the strategic clarity of a mini creature-battler tournament), and optimizing your loadout.

---

## 2. Strict Legal, IP & Hackathon Compliance Rules
**CRITICAL:** The agent MUST enforce these constraints across all code, copy, assets, READMEs, and UI:

### Zero Third-Party IP
* **DO NOT** reference, imitate, or borrow names, lore, stat blocks, or trademarks from *Cyberpunk 2020*, *Cyberpunk 2077*, *R. Talsorian Games*, *CD Projekt Red*, *Android: Netrunner*, or *Pokémon*.
* **Forbidden Terms/References:** Never use "Cyberpunk 2020", "Night City", "Arasaka", "Militech", "NetWatch", "Soulkiller", "Hellhound", "Pokémon", "Pokéball", "Gym Leader", or any franchise-specific terminology.
* **Safe Original Vocabulary:** Use generic sci-fi/computing terms and original coined names: *Deck*, *Programs*, *Daemons*, *Nodes*, *Firewall*, *RAM*, *Bandwidth*, *Credits*, *Data Shards*, *Trace*, *Sub-Net*, *Core*, *Breach*.

### Reddit Game of the Day 2026 Hackathon Rules
* **Platform:** Must be built as a **Devvit Web** app (runs natively inside a Reddit post on both mobile and desktop).
* **Daily Game Requirement:** Must feature a **shared daily challenge** that resets at `00:00 UTC` using a deterministic seed (`YYYY-MM-DD`) so every Redditor faces the exact same Server Gauntlet on a given day.
* **Fast, Frictionless UX:** Jump directly from a clean, high-craft Daily Splash card into the network. No walls of text, no bloated onboarding tutorials, no heavy 3D engines (do **NOT** use Three.js / WebGL scenes that slow down mobile Reddit feeds).
* **Social / Comment Hook:** Must include a one-click **"Copy Run Trace"** button at the end of a run that generates a spoiler-free emoji summary for Reddit comments.
* **Publishing Rule:** Keep the app in **private/playtest mode** on a test subreddit (<200 members). **Do not** submit the app for public Reddit publishing before judging.

---

## 3. Core Gameplay Loop ("Daily Program Tournament")

### A. The Daily Server Gauntlet (Seeded `YYYY-MM-DD`)
Each day generates a **4-Node Connected Network Path** (rendered as a sleek interactive node graph):
1. **Node 1 — Entry Proxy** (Warmup Security Daemon)
2. **Node 2 — Data Router** (Mid-tier Daemon with a status gimmick)
3. **Node 3 — Firewall Gate** (Defensive/Counter Daemon)
4. **Node 4 — Server Core (Boss)** (Multi-phase or high-synergy Sovereign Daemon)

### B. Deck & Program System
* **Deck:** Players equip a **Deck** (e.g., *Starter Mk.I*, *Overclock Rig*, *Ghost Chassis*) that defines:
  * **Max Integrity (HP)**
  * **RAM Slots** (e.g., 4 to 6 active Programs brought into the run)
  * **Passive Perk** (e.g., `+1 Bandwidth on Turn 1`, `Shields reflect 2 damage`)
* **Programs (The "Team" / Moveset):** Players slot Programs into their Deck before jacking in. Every Program has:
  * **Protocol Type (Tactical Triangle):**
    * `BREACH` (Offense / Red) beats `ENCRYPT` (Defense / Blue)
    * `ENCRYPT` (Defense / Blue) beats `GLITCH` (Disruption / Purple)
    * `GLITCH` (Disruption / Purple) beats `BREACH` (Offense / Red)
    * `UTILITY` (Neutral / Cyan — healing, RAM boost, purge)
  * **Bandwidth Cost** (energy spent per turn, refills each turn)
  * **Effect** (e.g., *Packet Spike*, *Mirror Wall*, *Logic Bomb*, *Siphon Drain*, *Overclock*, *Null-Byte*)

### C. Turn-Based Encounter Combat
* **100% Telegraphed Enemy Intent:** The enemy Daemon always shows its exact next action (e.g., *"Charging: 12 Breach Dmg"* or *"Raising 10 Encrypt Shield"*) so players make smart, puzzle-like counter-decisions every turn.
* **Snappy Pacing:** Each node battle should take 3–6 turns (~20–30 seconds). A full daily gauntlet takes **2–3 minutes**.
* **Victory / Defeat:**
  * Clearing a node awards **Credits** (`¢`) and **Data Shards** (`◈`) and restores partial Integrity before moving to the next connected node.
  * Clearing all 4 nodes completes the **Daily Breach**, logs the score (Total Turns + Remaining Integrity), updates the player's **Daily Streak**, and records their rank on the **Daily Leaderboard**.
  * Players can retry or practice, but only their **first official daily attempt** (or clearly marked official score) counts for the leaderboard.

### D. Meta-Progression (The Deck & Program Market)
* Accessible from a clean, lightweight **"Loadout / Market"** tab on the home screen (never blocking the main "JACK IN" button).
* Players spend earned **Credits** and **Data Shards** to:
  * **Compile New Programs** (unlocking new synergies and Protocol types).
  * **Upgrade Decks** (unlocking higher RAM slots and new passive chassis perks).
* *Balance Note:* Keep starter decks 100% capable of beating the daily gauntlet with smart play; upgraded decks unlock deeper combos and faster turn-count optimizations for leaderboard chasing.

---

## 4. Visual & Audio Direction ("Sucked Into the Net")
* **Aesthetic:** Crisp, high-contrast **2D Cyber-Tactical UI** (deep obsidian `#070A0F` background, electric cyan `#00F0FF`, breach crimson `#FF2A5F`, glitch violet `#B829FF`, phosphor green `#00FF9D`).
* **Immersive Transitions:**
  * Clicking **"JACK IN"** triggers a fast (<400ms) CRT/tunnel-dive transition into the glowing node network.
  * Animated data packets flowing along SVG/Canvas connection lines between server nodes.
  * Tactile combat juice: brief hitstop, subtle screen shake on crits/weakness hits, floating damage numbers, and shield shatter effects.
* **Procedural Web Audio SFX:**
  * Build a zero-dependency `src/client/utils/sfx.ts` using the **Web Audio API** (oscillators + noise bursts) for UI clicks, jack-in hum, program launch, weakness crit, shield block, and victory chime.
  * Always include a visible **Mute / Unmute** toggle.
* **Responsive Layout:** Must look razor-sharp inside a narrow mobile Reddit WebView (`360px` wide) as well as desktop Reddit feeds without awkward scrolling.

---

## 5. Technical Architecture (Devvit Web)

### Tech Stack
* **Platform:** Devvit Web (`npm create devvit@latest` using React + Vite + TypeScript template)
* **Frontend:** React 19, TypeScript (strict), Tailwind CSS, Zustand (client UI state)
* **Backend:** Devvit Server (Express/Hono endpoints provided by Devvit Web) + **Devvit Redis** for persistence.

### Recommended Folder Structure
```text
src/
├── shared/
│   ├── types.ts            # Shared interfaces (Program, Deck, Daemon, DailyRun, PlayerProfile)
│   ├── rng.ts              # Deterministic seeded PRNG (cyrb128 + mulberry32)
│   ├── catalog.ts          # All original Programs, Decks, and Daemon templates
│   └── dailyGenerator.ts   # Generates the 4-node gauntlet from YYYY-MM-DD seed
├── server/
│   ├── index.ts            # Devvit HTTP endpoints (/api/init, /api/submit-run, /api/shop/buy, /api/deck/equip)
│   └── redis.ts            # Redis helpers (player profile, daily leaderboard zset, streak tracking)
└── client/
    ├── App.tsx             # Top-level view router (Splash -> NetworkMap -> Battle -> ExtractionCard)
    ├── store/gameStore.ts  # Zustand store for active run & player profile
    ├── utils/sfx.ts        # Web Audio API synth sound effects
    └── components/
        ├── SplashView.tsx      # Daily server banner, streak, "JACK IN", and Loadout button
        ├── NetworkMap.tsx      # Interactive glowing 4-node server graph
        ├── BattleArena.tsx     # Daemon display, telegraphed intent, player Deck/Programs hand
        ├── LoadoutModal.tsx    # Equip Programs/Decks + spend Credits/Data in Market
        └── ExtractionCard.tsx  # Victory/Defeat summary, Leaderboard rank, "Copy Run Trace"
```

### Redis Data Keys (Suggested)
* `player:{userId}:profile` — JSON string storing `{ credits, dataShards, unlockedPrograms, unlockedDecks, equippedDeckId, equippedProgramIds, streak, lastPlayedDate }`
* `daily:{YYYY-MM-DD}:leaderboard` — Redis Sorted Set (`zAdd` / `zRange`) scored by efficiency (e.g., `(1000 - totalTurns * 10) + remainingIntegrity`)
* `daily:{YYYY-MM-DD}:stats` — Hash tracking total attempts and clears for the day

---

## 6. Agent Build Order (Milestones)

Follow these milestones in exact order. Verify `npm run typecheck` and `npm run build` at the end of each milestone:

1. **Milestone 1 — Scaffold & Shared Engine:**
   * Initialize Devvit Web React/Vite/TS project.
   * Implement `src/shared/types.ts`, `rng.ts`, `catalog.ts` (at least 12 original Programs, 3 Decks, 8 Daemon archetypes), and `dailyGenerator.ts`.
   * Write a quick verification script to ensure 30 consecutive daily seeds generate valid, balanced 4-node gauntlets.
2. **Milestone 2 — Core Combat & Network Loop (Client):**
   * Build `SplashView`, `NetworkMap`, and `BattleArena` with full turn-based combat, Protocol type effectiveness, telegraphed intents, and Web Audio SFX.
   * Ensure mobile (`375x667`) and desktop layouts fit cleanly without clipping.
3. **Milestone 3 — Meta-Progression & Loadout:**
   * Build `LoadoutModal` allowing players to swap Programs into their Deck's RAM slots and purchase new Programs/Decks with earned Credits and Data Shards.
4. **Milestone 4 — Devvit Backend & Redis Persistence:**
   * Wire `/api/init`, `/api/submit-run`, `/api/shop/buy`, and `/api/deck/equip` to Devvit Redis.
   * Persist player inventory, streaks, and daily leaderboard rankings per Reddit user.
5. **Milestone 5 — Extraction Card & Polish:**
   * Build `ExtractionCard` with daily rank, streak counter, and one-click **"Copy Run Trace"** spoiler-free emoji output:
     ```text
     DAEMON CIRCUIT #2026-12-02 ⚡
     Nodes: 🟢🟢🟢🟣 | Turns: 14 | Deck: Mk.I
     Rank: #4 | Streak: 🔥 3
     ```
   * Run final IP audit across all strings/comments to confirm zero third-party franchise references.