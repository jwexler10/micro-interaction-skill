# Reveals and feedback

## Expand, swipe, and collapse

1. Open room beneath the trigger by animating height `0 → measured content height` over **300 ms** on the default ease. Keep the content above stable. Measure before the first frame and clip overflow while height is in motion. Return to intrinsic height on completion so later content and viewport changes can reflow naturally.
2. Reveal the settled rows in place with a left-to-right clipping mask over **400 ms**, with a **22 ms** per-row stagger. Apply the starting clip during the delay so the expanding space opens empty. Cap the stagger for long lists. Use masks for chart marks so their category position remains truthful. The vertical expansion precedes the horizontal reveal.
3. On collapse, start at the currently rendered height and animate to zero over **300 ms**. Keep the content mounted through exit. The height collapse already removes it from view. Resolve rapid toggles from current geometry, or keep a measured-keyframe implementation guarded while its measurement is unstable. Match the intended animation when handling a bubbled end event. Clear temporary clipping, styles, and timers on cancellation or completion.

## Compose a result once

Use staged composition for analytical detail or an answer with several meaningful sections. Open an empty content area, use one pending indicator, then reveal the response in reading order. Keep headings, charts, captions, stats, and evidence together by section. Arriving content grows below what the user has already read. A single press in the panel body or Tab completes the reveal immediately. Keep the completed content available on revisit within the session, keyed by the entire subject. Skip the sequence under reduced motion or when the user disables it.

- Actual data readiness gates the reveal. If fetching already showed a loader, hand off from that loader directly into the first section. Orpheus's optional first-open composition uses a 2 s initial lead and later pauses of 250 ms for prose, 500 ms for drawings, and 1 s for grids. Use these as presentation pacing only when it serves the reading order and the user can skip it.
- Give each graphic a reveal that follows what it encodes. Clip horizontal bars from their origin and vertical bars from their baseline. Draw a ring or path by exposing its stroke. Reveal a grid in a deterministic scattered order and a strip from left to right. Fade an atomic block together or use a top-to-bottom mask for an unclassified graphic. Keep marks in their final coordinate positions throughout. In Orpheus a bar fill takes 620 ms, a continuous path trace takes 900 ms, and an unclassified graphic takes 700 ms.
- Spread the starts of a large set over a fixed window. Orpheus uses a 130 ms lead and a 420 ms start spread for chart parts. Let the next unit start while the last part is still settling when reading order allows. Preserve the positions of units already revealed.
- Gate nested reveals behind the active outer reveal. If the outer sequence is skipped, make the nested result available immediately. Make cancellation, preference changes, and unmount restore any real content the transition temporarily hid.

## Pending, outcomes, and ambient motion

- Show prompt acknowledgment, then real progress when measurable or an inline indicator where the result will arrive. Orpheus uses counter-phased dot rotation for inline waits and optional cycling phrases for longer waits. For a genuine full-page wait, give it context and a way to recover when appropriate. Keep existing results visible while refreshing if the user can still use them.
- Derive success and failure from operation state. Give a partial result with what is missing, or a failure with what happened, what state was preserved, and the next useful action. Keep repeated states consistent. Status text and controls must remain useful when a loop becomes a static cue.
- Reserve longer entrances for substantial sections. A typical Orpheus entrance fades up once on entry to the viewport over 600–800 ms with around 100 ms stagger. Keep decorative scroll effects on an independent layer so readable content and hit targets stay put. For a two-stage text or effect handoff, finish the entrance before starting the second effect and match the two layers' geometry. Stop loops on exit, when offscreen, or under reduced motion.
