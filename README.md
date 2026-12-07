# Strings Chase — Broken Strings

A Godot vertical slice for a 2D action game in the Strings universe. Ondra faces the Spindle Hound in the Frayed Ruins.

## Current scope

- movement, running, variable jump, falling and dodge;
- two-hit combo, aerial attack and special ability;
- hitboxes, hurtboxes, hit-stop, knockback, damage and death;
- enemy patrol, alert, telegraph, lunge and recovery;
- HUD, combat effects, parallax and lighting;
- one phase and one enemy, with no progression or save system yet.

## Controls

| Action | Keys |
|---|---|
| Move | A/D or arrows |
| Jump | Space, W or Up |
| Attack | X or J |
| Special | C or K |
| Dodge | Shift or L |
| Restart | R |

## Run

Open game/ in Godot 4.7.1 or run:

    godot --path game

The project uses Git LFS for binary assets. After cloning, run git lfs pull.

## Tests

    godot --headless --path game -s res://tests/test_gameplay.gd

Audit evidence from 2026-12-07: 30 passed, 0 failed with the Godot 4.7.1 console binary after resource import.

## AI-assisted development — Vibe Coding

The project uses agent assistance as a focused gameplay feedback loop: inspect the vertical-slice contract, keep movement and combat rules explicit, run the headless gameplay suite, and document what is still intentionally absent. The evidence is the 30-test pass above; it does not claim additional levels, progression, save data or device QA.
