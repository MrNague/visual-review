---
name: visual-review
description: Review rendered app or website screens for usability, visual hierarchy and responsive layout. Use for screenshot critiques, pre-release UI checks or comparisons against an approved design.
---

# Visual review

Review in the user's language. Identify the screen, its main task and any supplied acceptance criteria. Use the actual screenshot or rendered page as evidence. If neither is accessible, ask for a screenshot of the relevant state. Use an approved design as a comparison when available.

## Inspect the screen

- Start at the entry point and trace one representative task. Look for the first useful piece of information, the action the user needs next and the feedback that follows. Check whether navigation, promotional copy or decoration takes attention or space away from that sequence.
- Inspect alignment along shared edges, grouping through whitespace, text wrapping, control dimensions and spacing, practical line lengths, clipped content and overlap. Look for colors and shapes that imply the same action or state inconsistently. Report a visual choice only when you can identify its consequence or a specific departure from the brief.
- In a live review, check a wide and narrow viewport using real labels and representative data. Resize around the first failure if a control disappears or collides. Inspect keyboard focus and sticky controls when they affect the task. Record viewport dimensions and state for each finding. With screenshots alone, restrict observations to the supplied views and mark interaction questions as untested.
- Use computed styles or measured geometry for exact values. Distinguish an estimated spacing issue from a measured offset. Report a contrast ratio only after measuring the actual foreground and background.

## Return actionable findings

Lead with the most consequential observed issue. For each distinct finding, name the location and state, describe what the user sees, explain the impact, and propose the smallest correction with an observable acceptance check. Rank a blocked task above one that takes extra effort. Put cosmetic inconsistencies last. Group repeated instances with the same cause.

Example: “On the narrow results screen, the sticky filter bar covers the first result after applying a filter. Reserve space for the bar or adjust the scroll offset. Reapply the filter and check that the first result title is fully visible.”

Keep the report proportional to the evidence. If the task works and no material issue is visible, say so and identify the views reviewed. When fixes are requested, recheck the same state and viewport after editing before marking a finding resolved.
