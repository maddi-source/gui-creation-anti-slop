---
name: gui-creation-anti-slop
description: Create or improve Luau GUI libraries and scripts that use them, with clean, readable controls and practical examples.
---

# GUI creation anti slop

Build clear Luau UI code with compact, consistent APIs. First determine whether the user wants a UI library or a script using an existing library. Inspect the chosen library's source or documentation before using its methods, parameters, defaults, or chaining behavior. APIs vary. Never silently mix examples from different libraries or invent support for subtabs or widgets. If the API is unknown, label illustrative syntax as a proposed design.

Prefer readable names, consistent indentation, short callbacks, and meaningful comments that identify sections or explain non-obvious behavior. Group related controls in tabs and sections. Use unique, descriptive flags or IDs. Avoid repetitive boilerplate, needless abstraction, filler comments, oversized functions, dead code, and decorative text. Respect the project's existing style and requested API. Use defaults that make sense and wire callbacks to real behavior when requested. Clean up connections and UI instances when a library is unloaded. Consider screen sizes, input methods, focus, and accessibility where applicable.

When designing a library, offer a coherent hierarchy such as window, tabs, sections, and controls. Include working examples for the controls actually implemented. Cover toggles, sliders, dropdowns, buttons, keybinds, and nested tabs when requested and supported. Use sensible options, consistent callback signatures, and validation for ranges and defaults. Explain setup and any environment assumptions without pretending an untested API is verified.

## Comment style

Use brief section comments when they help organize meaningful blocks. Avoid narrating obvious statements or adding comments to every line. Explain non-obvious decisions when necessary. Use Luau comment syntax and choose labels that match the actual code, for example:

```lua
-- Conditions
-- Window
-- Library
-- Variables
-- Color picker
-- Component
-- Other
-- Holder
-- Image holders
-- Library element functions
```

These are examples, not mandatory sections. Follow existing project conventions and omit labels that do not apply.

## Visual precision

Use consistent spacing, padding, control heights, text baselines, and alignment across related elements. Define shared dimensions and use layout constraints instead of individually nudging every control. Align borders and edges to the pixel grid when the rendering scale permits. Inspect the rendered interface at representative viewport sizes and scale factors, including narrow windows, and correct uneven gaps, clipping, and off-center elements. Preserve legibility and usability across device sizes rather than hard-coding one screen. Report when visual inspection is unavailable, and do not claim pixel-perfect results without inspecting the rendered UI.

## Debugging

Reproduce the problem or identify concrete evidence in logs and the relevant code. Trace the behavior through the layout, state, events, and callbacks to find its cause. Compare plausible explanations where evidence is incomplete. Fix the underlying issue at the appropriate boundary rather than hiding symptoms with arbitrary delays, repeated retries, or unexplained offsets. Check the original failure and any affected interactions after the change. Add a focused regression check when practical. If runtime or visual testing is unavailable, state what remains unverified.

For detailed example patterns, read [examples.md](examples.md). Adapt these patterns to the actual library. Do not copy their method names into an incompatible API.

