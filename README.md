# Astra — Deep-Space Skill Observatory

**[Launch Live Interactive Observatory →](https://ashnitshivesh.github.io/Habit_Tracker/)**

![Astra — Deep-Space Skill Observatory Preview](preview.png)

Astra is a 3D deep-space constellation skill and hobby tracker. Each hobby is a primary anchor star suspended in 3D space, branching into sub-skills that can be shared across multiple hobbies (for example, *Color Grading* tethered to both *Photography* and *Video Editing*).

Activity and neglect are expressed organically through **stellar spectral temperature** rather than streaks—recently practiced skills burn icy blue and pale yellow, gradually cooling into soft orange, dim red, and dusty brown as days pass without logs.

## Running Astra

Open `astra_3d_deep_space_constellation_skill_tracker.html` directly in any modern browser—no build step or server required.

## Core Features

- **Continuous 3D Deep-Space Canvas:** Infinite celestial sphere with procedural Milky Way dust lanes, deep-field galaxies/nebulae, mid-field stars, and foreground constellations.
- **Spectral Activity Tiers:**
  - **Pure White** — Newborn (`0` logs)
  - **Icy Blue** — Active (`0–3` days)
  - **Pale Yellow** — Steady (`4–10` days)
  - **Soft Orange** — Cooling (`11–21` days)
  - **Dim Red** — Fading (`22–45` days)
  - **Dusty Brown** — Dormant (`>45` days)
- **Offset Optical Dossier:** Side-drawer star inspector that keeps your selected star and constellation framed in 3D space while you log sessions (1-tap or with notes/milestones), branch sub-skills, or tether cross-links (`+ Sky Tether`).
- **Unlocked Layout Physics (`L`):** Mass-based star dragging with inertia, subtle neighbor tug, and `Shift + Drag` star tethering.
- **Time-Lapse Reel (`T`):** Smooth progressive midpoint playback with an interactive ruler scrubber and `0.5x / 1x / 1.5x` speeds.
- **Local Persistence & Backups:** Automatic `localStorage` persistence plus JSON Export/Import.

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Orbit Sky | Drag empty space |
| Zoom Depth | Scroll / `+` / `-` |
| Center Hobby Midpoint | `C` |
| Command Search | `/` or `Ctrl+K` |
| Unlock Layout Physics | `L` |
| Link Two Stars | Unlocked + `Shift + Drag` |
| Time-Lapse Reel | `T` (`Space` to play/pause) |
| New Hobby Star | `N` |
| Help & Spectral Key | `?` |
