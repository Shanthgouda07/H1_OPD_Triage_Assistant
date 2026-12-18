# TRIAGE AI · Visual redesign notes

## Direction
A calm, precise clinical instrument for a district hospital OPD. The page is paper and ink. Colour means urgency. Triage level colours are the only saturated colours on a page. Teal is a signal, not a decoration: primary actions, focus rings and live/safe states only.

## Colour tokens
| Token | Value | Role |
| --- | --- | --- |
| `--paper` | `#f3f6fa` | Page ground for every workspace route |
| `--ink` | `#08172d` (navy-950) | Text, sidebar, primary dark panels |
| `--panel` | `#ffffff` | Flat content panels and inputs |
| `--line` | `#e2e8f0` (slate-200) | Hairline borders and dividers |
| `--signal` | `#0d9488` / `#14b8a6` | Primary actions, focus outer ring, live/safe states |
| `--muted` | `#64748b` (slate-500) | Secondary text, labels, hints |

Urgency tokens stay fixed: L1 `#dc2626`, L2 `#ea580c`, L3 `#d97706`, L4 `#16a34a`, L5 `#0d9488`, ABSTAIN `#7c3aed`, Pending `#64748b`. Status colours stay fixed: slate, sky, emerald, amber, violet.

## Type roles and scale
- **Display** — Familjen Grotesk 500/600/700: the logo wordmark, page headings, KPI numerals, the triage tag numeral, modal titles and comparison figures.
- **Body / UI** — Public Sans 400/500/600/700, with Noto Sans Devanagari fallback: all body text, labels, table cells, units, percentages, timings and small labels. Figures use `font-variant-numeric: tabular-nums`.
- **Mono** — Spline Sans Mono 500/600: visit IDs and the header clock only.
- Scale: 12, 13, 14 (body), 16, 20, 28, 40, 56. Body line-height 1.55. Headings 1.1–1.2. Prose is capped near 65–70 characters. Headings use `text-wrap: balance`; paragraphs use `text-wrap: pretty`.
- Labels are sentence case, 12–13px, weight 500–600, slate-500/600. No tracked-out capitals except genuine urgency text: NURSE NOW, ABSTAIN and level tags.

## Radius, spacing, elevation
- Radius by role: controls 8px, panels 14px, hero/tag/modal surfaces 22px, chips and avatars full. No single global radius.
- Spacing: 4px base. Panels pad 20/24px. Dense table rows pad 12/16px. Icons: lucide at stroke 1.75, sizes 16/18/20.
- Elevation: content panels are flat, 1px slate-200 border on white. Only floating objects carry shadow: modal, toast, dropdowns, sticky header after scroll. Dark panels use a 1px inner top highlight `rgba(255,255,255,.08)`.
- Page grid: the 28px ECG-paper grid exists only on the login panel and dashboard hero, masked to fade out at the edges.

## The memorable element: the triage tag
A physical triage tag, scaled to screen. On Results it is a tall solid-colour tag with a punched hole, a faint perforation line, a 120–160px Familjen Grotesk level numeral and the level name. Department, target time and confidence sit on a plain white panel beside it. ABSTAIN is violet with a diagonal hatch and the word ABSTAIN. Pending is a dashed outline with no fill.

The same silhouette repeats at 28px as `TagMarker` in queue rows, the dashboard queue and modal headers, and as a notched `LevelBadge` for text labels. The tag on Results drops in and settles once (450ms); the login ECG trace draws once. Nothing else enters on page load.

## Motion
Only the tag settle, the one-time ECG draw, and feedback to an action: modal scale/fade 160ms, toast slide-in with a shrinking timer, accordion/processing steps, button press scale .985 at 120ms. All motion sits behind `prefers-reduced-motion: no-preference`.

## Deliberately not doing
- No identical five-card row of gradient KPI cards. Dashboard uses one ledger row separated by hairlines.
- No gradient fills on tags, charts, bars or panels. Flat fills only.
- No glow blobs, noise, floating decoration, hover lifts or translate on cards. Hover only changes background or border colour on real controls.
- No staggered fade-up on page sections and no entrance animation on every mount.
- No tracked-out uppercase eyebrows, table heads or field labels.
- No accent-coloured word inside a headline. Login, greeting and "Safer care." are one colour.
- No mono for generic labels, percentages or timings. No decorative numbered markers.
- No " · " run of facts where spans with a hairline or spacing can carry the same text.
- Not touching behaviour, routes, API calls, data, types, wording or numbers. Backend, ML code, tests and datasets stay untouched.
