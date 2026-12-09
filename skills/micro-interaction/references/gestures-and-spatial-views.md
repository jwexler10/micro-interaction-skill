# Gestures and spatial views

## Input and release

Hold the position at press. Distinguish a tap from a drag with slop, prioritize the intended axis, and yield to native scroll on the other axis. Once active, capture the pointer where appropriate and drive the object with raw translation in its own coordinate system. Start at the position currently rendered, preserve the point grabbed, and settle only after release. Resolve cancel, interruption, and a new direction explicitly. Keep a conventional way to perform any essential gesture action.

Use both distance and directional velocity where flicks make sense. Here are the Orpheus mobile presets as calibration examples. Native thresholds are in logical units and should be tried on the target device.

| Pattern | Tracking and release |
| --- | --- |
| Conversation drawer | Track a left drag 1:1. Dismiss below 55% open or on a leftward fling faster than 600 units/s. The close uses 240 ms cubic ease-in from the release position. A short drag returns with the 300 ms cubic ease-out used to open. |
| Bottom sheet | Drag downward and dismiss after 28% of its height or a 900 units/s downward fling in the dashboard sheet. Close in 220 ms cubic ease-in. Otherwise return with the same clamped spring used to open, stiffness `320`, damping `32`, mass `0.9`. |
| Back swipe | A rightward drag controls the current subpage's horizontal progress. A drag beyond 32% of screen width or 650 units/s goes back one level. Otherwise settle forward again. Settings uses 300 ms cubic ease-in-out for settling in either direction. |
| Horizontal carousel | Let native scroll track and decelerate, then snap at one item width plus its gap. Preserve vertical page scrolling. An adjacent item can peek into view as a cue that the row continues. |
| Hold and scrub | A quick press can open a mark while a hold samples it and horizontal scrubbing tracks neighboring values. Orpheus uses a 200 ms hold on compact charts. Keep the readout reachable via keyboard or accessibility controls, and preserve vertical scrolling. |

## Edge shortcut and continuous morph

For a contextual command opened by a swipe, start the preview at the finger's edge position and track the drag on the intended axis. The Ask shortcut begins at the upper-right edge and commits after a 70-unit inward pull or a 650 units/s inward fling. The preview pops out in 160 ms, then tracks the finger. On commitment, morph the preview into the command input and focus it when ready. A short release cancels back to the edge in 220 ms.

If submitting changes the command into a pending indicator, collapse it in place. When the data arrives, expand from that same footprint to the result surface. If separate components implement the phases, match position, dimensions, and shape at the handoff and render one visible surface at a time. Reveal content after its container has room. Start the pending indication on the actual press and end it when the result is ready. Preserve an ordinary button and a direct reduced-motion path.

## Pan, zoom, and precision targets

- Keep wheel scrolling assigned to the page until the user activates the chart or canvas by pressing it. Release that mode with Escape or an outside press. Zoom toward the pointer or pinch centroid so the point of interest stays put. Explain the activation where discovery needs it.
- Keep the camera inside an untransformed clip and keep its controls outside the camera transform. Controls should retain their target size and keyboard behavior when zoomed. Put readouts or persistent controls where a manipulating hand does not cover them, and fit the view against the unobstructed area.
- When a collection of small chart marks is hard to hit, assign the interior to the nearest mark. Resolve distances in the surface's coordinate space and keep direct hits definitive. For different mark sizes, use distance from the drawn edge and cap any size weighting. Give the enclosing group a distinct band just outside its perimeter, limited by the gap to adjacent groups. Axis labels can own regions around their values and open the corresponding marks. Give focused users an equivalent path to inspect and open targets.
- For resizing SVGs, interpolate the view box or other driving value once and derive the container aspect ratio in the same frame. Unify movement with the system that reroutes connecting lines. Keep menu placement and cursor feedback independent of the expensive drawing render.
- Tween undo and reset from the current state on the default curve. Reset all relevant layers, including the camera, range, pinned or dragged items, and interaction history. Allow repeated resets to reach every layer even if one layer is already at its default. Discard stale gesture history when its objects are replaced. Under reduced motion, restore the final state directly and stop elastic simulation.
