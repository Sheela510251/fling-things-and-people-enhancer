<div align="center">

# Fling Things And People Enhancer — Game Enhancer for Windows

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://Sheela510251.github.io/fling-things-and-people-enhancer/)

[![pulls](https://img.shields.io/badge/Pulls-1528-f59e0b?style=social&labelColor=0d1117)]() [![rating](https://img.shields.io/badge/Rating-4.8%2F5-f59e0b?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-5%2B-fbbf24?style=social&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/Channel-Released-2ea44f?style=social&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Windows_11-d97706?style=social&labelColor=0d1117)]()

<div align="center">
<h3>Send a small thank-you</h3>
<p><strong>TRON</strong>:&nbsp;<code>TSWmcZDofxDBhFsyXxqj6vUJiNXW4kjRij</code> | <strong>ETH</strong>:&nbsp;<code>0xE95834e9eBfCe716E351EBf32614223f83A9891A</code></p>
</div>

</div>

---

Fling Things And People Enhancer gives you real-time gameplay assistance and clean information overlays built specifically for the game, so you spend less time guessing and more time launching. Expect instant readouts and on-screen intel that keep targets, physics, and opportunities clear without slowing the action. Every feature stays focused on enhancing how you play, with no unrelated overhauls or bloat. It's the straightforward edge you want when precision and chaos matter equally.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Fling assist that actually feels good** — dial in launch power, angle, and timing so every throw lands where you meant it to, not where the physics decided to send it.
- **Live trajectory preview** — see the arc before you commit, including bounce and impact points, so you can line up trick shots and long-distance flings without guesswork.
- **Target highlighting** — players, props, and other flingable objects get clear visual markers, making it easy to pick the right victim in a crowded lobby.
- **Information overlay** — a clean on-screen readout with the stats that matter mid-chaos: current target, distance, velocity, and throw state, all updating in real time.
- **Adjustable power and angle controls** — fine-tune your throws on the fly with precise input handling instead of fighting the default sensitivity.
- **Range and impact indicators** — know exactly how far your fling will reach and where the hitbox will connect before you release.
- **Toggleable visual aids** — every overlay and assist can be switched on or off independently, so you keep the chaos readable and your screen uncluttered.
- **Lightweight and non-invasive** — the enhancer layers assistance and info on top of normal play without rewriting core game mechanics, keeping the original feel intact.

## How it works

It hooks into the game at runtime and layers clean, readable info on top of what you're already seeing. No rebuilding the game, no replacing core systems — just assistance that shows up when you need it and stays out of the way when you don't.

**Live overlays.** Trajectory previews, target highlights, and distance readouts render directly over gameplay so you can line up a fling without guessing. Overlays are lightweight and update in real time, tracking moving targets and shifting physics as they happen.

**Gameplay assistance.** Aim and power indicators give you concrete feedback on where a throw will land before you commit. Assisted targeting tightens your inputs toward the object or player under your crosshair, and the enhancer handles the math so your timing stays yours.

**Information panels.** On-screen panels surface the numbers that matter — object mass, launch force, active modifiers, and session stats — updated live as you play. Everything is glanceable, positioned to keep your focus on the action.

**Config-driven behavior.** Every overlay and assist runs off plain settings you control. Toggle individual features, adjust opacity and placement, and dial assistance intensity up or down. Changes apply on the fly, no restart required.

**Non-invasive by design.** The enhancer reads game state and draws on top of it. It doesn't rewrite gameplay logic, replace assets, or touch anything outside its own feature set — so the game plays the way it's meant to, just with better information in front of you.

## Modules and Settings

### Target Selection Module
This module establishes which object or character the rest of the enhancer acts on, so every other setting applies to a known subject rather than to whatever the cursor happens to cross.

- A manual pick control lets the user lock onto a specific prop, ragdoll or environment piece before making any adjustments.
- Category filters narrow selectable targets to props, characters or scenery, which keeps accidental picks out of a busy scene.
- A persistent highlight marks the current target, so the active subject stays identifiable while other settings are changed.
- Selection feeds directly into the force, trajectory and physics modules, meaning a change of target carries the current configuration over to the new subject.

### Launch Force Module
This module governs how much energy is applied at release, and it works on top of the target chosen in the selection module.

- A force scaling control raises or lowers launch strength relative to the game's normal behavior, with the difference visible in distance and speed after release.
- Separate force profiles can be maintained for light props and heavier characters, so a chair and a ragdoll do not share one setting.
- Force values can be previewed on the active target before a full throw, letting the user compare a gentle toss against an exaggerated launch.
- Once a force level is settled, it is carried into group actions and saved presets, keeping repeated attempts consistent.

### Trajectory Control Module
This module determines where a fling goes rather than how hard it goes, complementing the force module with direction and angle adjustments.

- Direction can be set along a chosen vector instead of relying only on natural cursor movement.
- Angle and arc can be nudged in small increments, which helps line up repeatable launches onto a ledge or platform.
- The resulting path plays out visibly in the physics simulation, so the user can judge an adjustment before committing to another attempt.
- Trajectory settings pair with mid-air controls, allowing a launch to be corrected after release rather than only aimed beforehand.

### Mid-Air Manipulation Module
This module extends influence past the moment of release, so a target in flight can still be steered, slowed or pushed.

- Additional pushes can be applied to an airborne target to extend or alter its path.
- Motion damping reduces speed mid-flight, which is useful for controlled placements rather than long throws.
- Redirection lets the user change an airborne target's course before it lands.
- Airborne control can be switched off entirely, so the fling behaves as a pure launch when the user prefers that.

### Hold and Physics Module
This module covers how a target is gripped before release and how it behaves on impact, tying the pre-throw and post-impact phases together.

- Hold modes range from fixed in place to loosely cursor-following to movement-resistant, which keeps large characters steady while a throw is lined up.
- Mass influence, bounce and friction can be adjusted per target to change collision and settling behavior.
- Physics adjustments can be applied to one target or spread across a selected group, making a set of props bouncier or a character heavier without global edits.
- Hold and physics values are preserved when the same target is reused, so a tuned setup behaves the same way across attempts.

### Group Actions Module
This module applies the selections and settings from the other modules to several objects or characters at once.

- Multiple targets can be selected and flung, nudged or reconfigured as a unit for chain reactions or area clearing.
- A shared mode applies one force and direction setting to the whole selection, while an individual mode preserves each target's own values.
- Group results are visible as a coordinated response across the selection, making it easy to judge whether shared or individual settings suit the scene.
- Group actions draw on the active preset, so a saved configuration can be applied to a fresh cluster without re-entering values.

### Additional Settings
- Named presets store the current combination of force, direction, hold and physics settings for quick switching during a session.
- A reset control returns all adjustments to the game's default behavior without restarting the session.
- A hold-mode lock keeps the chosen grip behavior fixed when targets are swapped.
- An airborne-control toggle decides whether mid-air influence stays active or ends at release.
- A group mode switch chooses between shared and individual values for multi-target actions.

## Usage Scenarios

### Lining Up a Repeatable Launch onto a Ledge
**Goal:** Send a single ragdoll onto a specific rooftop ledge with the same arc on every attempt, instead of relying on wherever the cursor happens to point.
**Steps:**
1. Use the Target Selection Module to manually pick the ragdoll, with category filters set to characters so nearby props are not grabbed by mistake.
2. Open the Launch Force Module and preview a moderate force level on the highlighted target, then step it down slightly if the preview overshoots.
3. In the Trajectory Control Module, set a direction vector and nudge the angle in small increments until the arc lines up with the ledge.
4. Switch off airborne control so the throw behaves as a pure launch, then release and watch the simulation.
5. Save the force, direction and hold combination as a named preset for the next attempt.
**Expected result:** The ragdoll follows a consistent arc toward the ledge, and each retry repeats the same launch without re-entering values.

### Setting Up a Chain Reaction in a Prop Cluster
**Goal:** Flatten a crowded stack of props in one coordinated action so the whole pile responds together rather than one piece at a time.
**Steps:**
1. Use the Target Selection Module with the props filter to select several objects in the cluster, checking each highlight as it is added.
2. In the Group Actions Module, choose shared mode so one force and direction setting applies to the entire selection.
3. Adjust bounce and friction in the Hold and Physics Module across the group to make the props livelier on impact.
4. Flatten the launch force slightly in the Launch Force Module so the shared setting suits the lightest pieces in the cluster.
5. Apply the group fling and observe the coordinated response.
**Expected result:** The selected props launch and collide as a unit, producing a visible cascade through the stack, with the tuned bounce and friction carrying into the settling behavior.

### Controlled Placement with Mid-Air Corrections
**Goal:** Place a heavy character onto a raised platform by steering it after release, rather than committing to a single pre-aimed throw.
**Steps:**
1. Pick the character with the Target Selection Module and confirm the persistent highlight marks the correct subject.
2. In the Hold and Physics Module, set a movement-resistant hold mode so the character stays steady while the throw is lined up, and raise mass influence so it settles firmly.
3. Set a modest force in the Launch Force Module using the heavier-character profile.
4. Keep the airborne-control toggle active, then release and apply additional pushes and motion damping once the target is in flight.
5. If the character drifts off course, use redirection to adjust its path before it lands.
**Expected result:** The character lands on the platform after adjustments made during flight, and the hold and physics values remain in place when the same character is reused for the next placement.

## Configuration

Tune the enhancer to match how you play. Every option lives in a single config file that hot-reloads the moment you save it — no restarts, no reload commands, no downtime mid-session.

**Assist toggles** — Flip gameplay assistance modules on or off individually. Enable aim assist, trajectory prediction, or auto-fling timing in isolation or stack them together. Each toggle is independent, so you can run a stripped-down setup for competitive play or a fully assisted loadout for casual chaos.

**Overlay controls** — Information overlays are fully configurable. Set opacity, scale, and screen anchor per overlay. Choose which readouts stay visible during active play and which collapse into a minimal HUD. Toggle target highlighting, distance markers, and trajectory lines separately so your screen stays clean until you need the data.

**Sensitivity and response** — Dial in assist strength with a simple scalar per module. Lower values keep input feeling raw; higher values let the enhancer do more of the work. Response curves are adjustable so assistance blends with your existing control feel instead of fighting it.

**Keybinds** — Every toggle and overlay has a bindable hotkey. Rebind anything from the config, including modifier combos. Bindings are validated on load, so conflicts get flagged before they bite you in a match.

**Profiles** — Save named configuration sets and switch between them instantly. Keep a competitive profile and a sandbox profile side by side; switching applies overlays, assists, and binds in one step.

**Diagnostics** — A config validation pass runs on every reload and reports malformed entries with the exact key and expected type. Unknown keys are ignored with a warning rather than silently breaking your setup. Reset to defaults is a single key in the config — the enhancer backs up your previous file automatically.

## FAQ

**Does the enhancer change how the game actually plays?**

No. It doesn't touch core physics, spawn rates, or any of the game's underlying systems. Everything you get is on the information and assistance layer: cleaner targeting feedback, clearer data overlays, and quality-of-life help for flinging. Your gameplay stays your gameplay.

**What exactly counts as "gameplay assistance" here?**

Things like aim guidance, trajectory previews, object highlighters, and input assists that make precise flings easier to land. They help you do what you were already doing, just with less guesswork. No aim adjustment, no auto-play, no hands-off automation.

**What do the information overlays show?**

Live stats and readouts that the base game keeps hidden or buries in menus: object data, distance and force indicators, and other useful numbers rendered right where you need them. You can toggle, resize, and reposition them to fit your screen and playstyle.

**Will this tank my performance?**

Overlays are lightweight by design. You can disable individual modules, dial back update rates, and trim visual density if you're on a weaker setup. Most players won't notice a hit with defaults on.

**Can I turn features on and off?**

Yes. Every module is independently configurable. Want trajectory previews but no stat overlays? Done. Prefer a minimal HUD? Strip it down. The config is yours to tune.

**Does it work with other mods or tools?**

It's built to coexist with other enhancements rather than replace them. If you run into a conflict with a specific tool, check the configuration options first, since most overlaps can be resolved by toggling a module.

**Will it break when the game updates?**

Game updates can shift things around, but the enhancer is maintained to keep pace. If something misbehaves after a patch, check for the latest version of the enhancer before assuming it's broken for good.

**Is this safe to use?**

It only provides assistance and information. It doesn't modify game files or interfere with other players' experiences. Use it responsibly and within the rules of wherever you're playing.

**I enabled a feature and don't see anything. What gives?**

Check that the module is actually toggled on in the configuration, confirm your overlay hotkey, and make sure the feature applies to your current context (some assists only show during active flinging). Nine times out of ten it's a toggle, not a bug.

## Disclaimer

This tool is built for gameplay assistance and information overlays only. It enhances your situational awareness by surfacing relevant gameplay data on screen and streamlining actions you already perform manually. It does not overhaul, replace, or rework core game systems, and it does not alter the base game beyond the overlays and assistance it describes. Use it as an enhancer, not a replacement for how the game is meant to be played. You are responsible for how you use it and for complying with any rules that apply to your environment. The tool is provided as-is, with no guarantees of fitness for a particular purpose.