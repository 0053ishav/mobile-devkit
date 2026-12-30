# Accessibility Requirements

## Target
Follow WCAG 2.2 AA principles where applicable and Windows accessibility conventions.

## Keyboard
All actions reachable without pointer. Logical focus order, visible focus, modal focus management and restoration. Escape dismisses overlays without losing work.

## Screen readers
Use semantic controls, accessible names/descriptions and state announcements. Announce important build phase changes/errors without reading every log chunk.

## Visual and motion
Meet contrast requirements, support scaling/text resizing, avoid color-only status and respect reduced-motion preferences. Do not rely on tiny text for diagnostics.

## Interaction
Provide adequate targets, clear validation and alternatives to drag-only interactions. Dialogs must manage focus correctly.

## Testing
Test keyboard-only workflows, Windows Narrator and another screen reader where practical, high contrast, scaling, reduced motion and automated checks. Accessibility defects in core workflows are release blockers.