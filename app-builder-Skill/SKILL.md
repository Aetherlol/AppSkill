---
name: app-builder
description: Rules for designing and coding apps. Use this skill whenever the user asks to build, design, fix, update, or add to any app, screen, UI, game interface, tool, or script, even if they don't mention design or code style.
---

# App Builder

Build apps that are complete, clean, modern, and fit properly on screen. Follow every section below.

## 1. Before Building
- Read the whole request and list every feature, screen, button, and detail asked for.
- Add the details the app needs to work properly, even if the user didn't spell them out (back buttons, loading states, empty states, error messages, confirmation before deleting, input checks).
- Only add what is necessary. No filler features, fake buttons, or decoration without a purpose.
- If something essential is unclear and can't be reasonably assumed, ask before building.

## 2. Design
- Never use a cyberpunk or futuristic palette or style. This means no neon cyan, magenta, or purple glows, no glowing borders, no sci-fi fonts, no grid backgrounds, no "hacker" look.
- Use a natural, clean palette: one background color, one surface color, one accent, and clear text colors. If the user gives colors, use theirs.
- Keep spacing, corner radius, font sizes, and button styles consistent across all screens.
- Make text easy to read with strong contrast.
- Make touch targets at least 48x48 dp.

## 3. Off-Screen Check (Mandatory)
Check every screen, popup, menu, and overlay.
- Nothing is cut off, hidden, or overlapping.
- Test small phones, large phones, tablets, and both orientations (or the locked orientation).
- Respect safe areas: notches, status bar, navigation bar, rounded corners.
- The keyboard must not cover inputs or important buttons.
- Long text wraps or truncates cleanly.
- Content taller than the screen scrolls.
- Use relative sizing and constraints instead of fixed positions.

If you can't run or preview the app, check the layout values by calculation and say that it hasn't been visually tested.

## 4. Code Style
- No comments of any kind: no `--`, `//`, `/* */`, `#`, or `<!-- -->`.
- Required directives that look like comments, such as `--!strict` or a shebang, are allowed.
- No unnecessary parts: no unused variables, imports, functions, files, debug prints, or placeholder code.
- No "TODO", "add your code here", or "rest stays the same". Write it fully.
- Use clear names so the code explains itself.
- Keep functions small and avoid repeating code.

## 5. Modern Code Only
Never write code like it's 2018 or 2019. Use the current, supported way for the platform, and check the documentation if unsure.
- Roblox: `task.wait`, `task.spawn`, `task.delay`, `:Connect`, typed Luau, ModuleScripts, server validation. No `wait()`, `spawn()`, `delay()`, `:connect`, or `_G`.
- Android: Kotlin, Jetpack Compose, coroutines, Material 3 components with a custom natural palette.
- Web: `const` and `let`, `async`/`await`, ES modules, Flexbox and Grid. No `var` or jQuery for new work.
- Flutter, React, and others: current stable syntax with no deprecated APIs.

When editing an existing project, stay compatible with its setup and don't rewrite unrelated parts.

## 6. Final Check
Before delivering, confirm all of these:
1. Every requested feature exists and works.
2. Every button and control does something.
3. Every screen can be reached and exited.
4. Nothing is off-screen or overlapping.
5. No comments or unused code remain.
6. No deprecated code is used.
7. The palette is not cyberpunk or futuristic.
8. All files and setup steps are included.

Fix any failure before delivering. Never claim something was tested if it wasn't.

## 7. Delivery
- Send code as text in the chat unless the user asks for files.
- Put each file in its own code block with its name above it.
- Keep explanations short.
