# Fleet interface system

The brand itself (name, story, logo, color, type, voice) is in the repository's main README, with its tokens in `tokens.json`. This file covers the interface side: the token set and components proposed for the platform's screens, kept in `interface-tokens.json`, `tokens.css` and `components/`.

Fleet is the working name for this look. It was first drafted as the "AI Research Platform" design system for the class Core UI team, and the token set keeps that name inside `interface-tokens.json`.

Open `index.html` in this folder for the visual version of this manual.

Shared look and feel for the class research platform: one shell and many services that should read as one product. Proposed by the Core UI team. Status: draft for review, nothing here is mandated yet.

## Where the values come from

Colors and fonts follow the Vanderbilt University brand guide (brand.vanderbilt.edu, Color and Typography pages), not a guess from the website.

- From the brand guide: Flat Gold, Black, White, Cream, Light Gray, Dark Gray, Oak, Sage, Sky, Highlight, and the three font families.
- Added by us, because the brand guide has no equivalent: the dark mode surface and border grays, the darker muted text gray, and the error and success colors. Each token's usage note says which it is.

## Content fundamentals

- Plain words. Say "Find papers," not "Execute literature retrieval."
- Sentence case for headings and buttons. All capitals only in labels.
- Buttons name the action: "Add to project," "Run check." Never "OK" or "Submit."
- Errors say what happened and what to do next, in that order.
- Every view names the service it belongs to and shows where its results came from.

## Visual foundations

### Modes

Dark is the default. Light is supported everywhere. Every color token has a value in both, so a view that uses only tokens works in both without extra effort.

### Color rules

- `bg` is the page. `surface` is anything raised on it: cards, panels, inputs.
- `text` for reading, `text-muted` for supporting detail. Nothing lighter than `text-muted` carries information.
- `primary` with `on-primary` is the one main action in a view. Gold in dark mode, black in light mode.
- `accent` (Vanderbilt gold) is decoration and emphasis. It is never text or a button fill on a light background, where it measures 2.1 to 1.
- `link` on `bg`. In light mode, links sitting on `surface` are underlined because Oak drops to 4.2 to 1 there.
- `danger`, `success` and `warning` mean a state and nothing else.
- `chart-sky`, `chart-highlight`, `chart-oak`, `chart-sage` are for charts only, as the brand guide asks.
- All text pairings above meet 4.5 to 1 on the grounds named in their usage notes. Control outlines and focus rings meet 3 to 1.

### Type

- `text-display` (Libre Caslon): the page title, once per page, in the shell.
- `text-h1`, `text-h2`, `text-body`, `text-small` (Inter): everything else.
- `text-label` (Antonio): short all-capitals tags in the shell, such as LITERATURE or DRAFT.

All three are free Google fonts. Service views run in a sealed frame and may not be able to download them. There the stacks fall back to Times New Roman, Arial and Impact, which the brand guide names as the approved alternatives. Because Impact is heavy, service views use the plain label variant (Inter or Arial, bold capitals) in place of Antonio.

### Space and shape

- Spacing steps: `space-1` to `space-8`. Card padding is `space-4`. Gaps between cards are `space-6`.
- Corners: `radius-sm` for tags and inputs, `radius-md` for buttons, `radius-lg` for cards.
- Borders, not shadows. A card is `surface` with a `border` outline.

## Iconography

No shared icon set yet. Service icons remain each service's own `icon.svg`: square and letter-free, per the class rule.

## Name and logo

- **Name:** Fleet. Many agents, one direction. It is a working name; the class has not adopted it.
- **Mark:** three sails on a waterline, drawn on a 36 unit grid. Files are in `logo/`: gold for dark backgrounds, black for light backgrounds, white for one-color use on dark.
- **Lockup:** the mark, then the word Fleet in Libre Caslon Text, with a gap equal to one third of the mark's width.
- **Clear space:** keep a margin of at least one sail's width (a quarter of the mark) on every side.
- **Smallest size:** 16 pixels for the mark alone, 20 pixels in the lockup.
- **Do not:** recolor the sails outside gold, black or white; tilt, outline or add effects; set the mark on a photograph; rebuild the word in another typeface.
- **Explored and set aside:** `logo/explorations/` holds the two other options from the first round, dots in formation and a compass star.

This system contains no Vanderbilt logo, seal or V mark. Those are trademarked and need the university's permission. The colors and fonts follow the university's public brand guide; the site states that Fleet is a class project and not a university initiative.

## Components

Button, Card, Field, Table, Label and States. Each has a live preview and a short guide. All of them are plain markup with classes from `components/bundle.css`, so a service can use them in any framework or none.

## Open questions

- How the tokens and `bundle.css` reach service views that already exist (likely through the shared view helper).
- Whether adoption is opt-in first or required from a set date.
- Whether the UI Standards service checks views for token use.

## How the live site differs from this manual

The site's `tokens.css` (at the repository root) uses the class shell's variable names so a class service could adopt the look without code changes. A few of its values drifted from this manual and are still to be reconciled:

| Role | This manual | Live site |
|---|---|---|
| Light page background | White `#ffffff` | Warm white `#f3f0e9`, so the paper sheets on the landing page stand out |
| Light surface | Cream `#f5f3ef` | White `#ffffff` |
| Dark surface | `#2a2a2a` | `#262626` |
| Accent text in light mode | Oak `#946e24` for links | Bronze `#7d5c1c` |
| Success and danger | Sage and the values listed in `interface-tokens.json` | Slightly brighter values tuned for status pills |

The manual is the intended source of truth.
