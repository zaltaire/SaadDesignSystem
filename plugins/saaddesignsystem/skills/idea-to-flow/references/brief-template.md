# <Feature name>

Version 1 · date · author

## Product and context
Product name, audience, and relevant product context.

## Problem
Who the user is, what gets in their way, and what they do today.

## Goal and success metric
What should change, how it will be measured, and the baseline/target if known. Unknown metrics remain open questions.

## Decisions and assumptions
Settled decisions, with their source where useful. Separate confirmed facts from assumptions and hypotheses.

## Platforms, themes, and languages
- Platforms: mobile (iOS / Android) and web. Mark platform-exclusive screens explicitly.
- Themes: light / dark, subject to actual design-system support.
- UI language(s):

## Flows

### A · <Lane name>
1. The user ...
2. The system ...

### B · <Lane name>
1. ...

## Screens

| Code | Screen | When we show it | What's on it | States | Platforms |
|---|---|---|---|---|---|
| A1 | Menu | opened the app | drinks and prices, Cart action | loading | mobile, web |

Rules:
- Every app screen has one unique code: lane letter + sequential number.
- The code and screen name match the FigJam rectangle and Figma frame.
- A logical screen shared by mobile and web uses the same code on both platforms.
- Mark a screen mobile-only or web-only when it does not exist on the other platform.
- Decisions, start/end markers, and external events are not app screens and receive no screen code.

## Rules and constraints
Confirmed limits, permissions, deadlines, formats, prices, error messages, accessibility requirements, and operational rules.

## Open questions

| # | Question | Why it matters | Who decides |
|---|---|---|---|
| 1 | <Unresolved point> | <Impact> | <Owner or TBD> |

## Flowchart
FigJam: <link to the board>
