# AI-assisted development

This project is a deliberately narrow vertical slice. The individualized AI workflow is:

- preserve the combat contract already represented by scenes and scripts;
- use small changes around movement, hit timing and enemy state transitions;
- run tests/test_gameplay.gd after changes;
- state explicitly when a feature is outside the slice.

The 2026-12-07 audit ran the Godot 4.7.1 headless gameplay suite after git lfs pull: 30 passed, 0 failed. The result is script-level evidence only; it does not replace visual, controller or device testing.
