# Design System

**Status: Draft; tokens require validation in implementation.**

## Principles
Developer-focused, information-dense but calm. Prioritize readable logs, clear status and predictable actions over decoration.

## Foundations
Use semantic tokens for background, surface, text, muted text, border, accent, success, warning, danger and focus. Support light/dark themes with equivalent contrast. Define consistent spacing and typography scales. Use tabular numerals for durations/versions and monospace for paths, commands and logs.

## Components
Standardize buttons, inputs, selects, dialogs, tabs, navigation, cards, status indicators, progress, tables, log viewer, empty states, tooltips and notifications.

## Interaction
Never communicate status by color alone. Include text/icon and semantic labels. Define loading, disabled and destructive-confirmation states. Logs remain selectable and navigable. Provide visible focus and accessible names.

## Governance
Tokens are authoritative; avoid one-off hard-coded values. Shared component/token changes require visual regression review and documentation updates.