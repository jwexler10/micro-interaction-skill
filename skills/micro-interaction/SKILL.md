---
name: micro-interaction
description: Design, implement, and review UI motion and micro-interactions on web and mobile. Use for control feedback, anchored menus and dialogs, expand and reveal sequences, swipe and drag gestures, chart interactions, loading transitions, and reduced motion. Apply the behavior within the host product's visual design.
---

# Micro-interaction

Use motion to show where something came from, what the user is manipulating, what changed, or which state is active. Keep the host product's components, visual identity, and platform conventions. These interaction patterns and starting values come from Orpheus.

## Design the interaction

1. Identify the trigger, the immediate acknowledgment, the pending state if work continues, and the actual result. Confirm success when the underlying operation succeeds. Give the user a way forward after empty, partial, or failed results. Keep useful existing content visible where possible.
2. Keep the origin and return path clear. If an existing object changes position or size, carry it continuously from its current geometry. Keep surrounding layout stable while it travels. Ordinary data updates and filter results can render immediately.
3. During direct manipulation, follow input without easing lag. Keep the original grab offset, wait for a movement threshold before dragging, and animate the release from the current position. Test repeated presses, reversals, and cancellation. Use the current visual state as the start of any retargeted motion.
4. Let one value drive each geometric change. Derive dependent positions, sizes, and backdrop progress from it in the same frame. Keep per-frame input out of expensive renders. Use the existing animation system and shared primitives for repeated patterns.
5. Preserve the same destination, selection, feedback, focus, and controls under reduced motion. Shorten or skip spatial transitions, staged reveals, and decorative loops. Give gesture-only and hover-only interactions a discoverable equivalent when they carry essential actions or information.

## Choose a starting point

Use established motion tokens in the host product. When defining a system, start with these Orpheus values. Tune after trying the interaction at real size and speed.

| Motion | Starting value |
| --- | --- |
| Default ease | `cubic-bezier(0.4, 0, 0.2, 1)` |
| Fade-up entrance | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Occasional playful overshoot | `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| Ordinary hover feedback | 220 ms |
| Dropdown opening | 140–250 ms, with 150 ms for the shared picker |
| Drawer and backdrop | 280 ms slide and 220 ms backdrop on web |
| Page or section entrance | 400–800 ms with roughly 100 ms between groups |

## Pattern references

- [Controls and overlays](references/controls-and-overlays.md) for hover, press, checkboxes, switches, selection, tooltips, menus, confirmations, dialogs, drawers, and progressive lists.
- [Gestures and spatial views](references/gestures-and-spatial-views.md) for touch swipes, dismissible sheets, carousels, edge shortcuts, hold and scrub, drag, pan, zoom, chart targets, undo, and reset.
- [Reveals and feedback](references/reveals-and-feedback.md) for expand and collapse, swipe masks, first-open reveals, chart drawing, loading, and transitions into real results.

## Verify through the normal UI

- Try a normal action, then repeat or reverse it mid-transition. Check the first and last frames for position jumps and verify that stale exits cannot close a newly opened surface.
- Try pointer, touch, and keyboard paths as applicable. Check focus and scroll restoration, gesture cancellation, and whether an inner gesture interferes with page scrolling.
- Enable reduced motion. Confirm the final state is immediately usable and pending, success, and failure still read distinctly.
- Test on a representative device with realistic content and latency. If a transition looks smooth at its endpoints but still stutters, record consecutive frame positions through the whole move. Check for layout changes, competing animation values, and unnecessary renders.
