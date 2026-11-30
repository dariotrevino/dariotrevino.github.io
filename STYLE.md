# dariotrevino.com style file

Read this before changing anything visual. Replace every default token (font,
color, radius, shadow, spacing) with the values here before placing anything.
The tokens live in `assets/css/site.css` under `:root`.

## References (described, not copied)

1. **A printed literary quarterly.** Big serif headlines, generous margins,
   sections separated by thin rules, never boxes. Space does the dividing.
2. **A personal notebook.** Warm paper tone (here inverted to warm near-black),
   one ink color, one red pencil mark used sparingly.
3. **A well-set book spine.** The bookshelf is the one playful object on the
   page; everything around it stays quiet so it can be the moment.

## Space

- Page max width 1104px, post text max 720px.
- Sections are separated by 56px gaps and a 1px rule (`--line`), not cards.
- The lead item (latest post) gets an `--ink` rule; everything else `--line`.

## Type

- Serif (Newsreader) for anything you read: headlines, intros, post titles, prose.
- Sans (Inter) for anything you scan: nav, labels, dates, metadata.
- Labels: 12px, 600 weight, 0.1em tracking, uppercase.

## Color (OKLCH, one warm hue for every neutral)

| Token | Ramp step | OKLCH | Hex | Use |
|---|---|---|---|---|
| `--bg` | neutral 950 | 0.192 0.005 80 | #151412 | page |
| `--surface` | neutral 900 | 0.228 0.006 80 | #1e1c19 | code blocks, phone menu |
| `--line` | neutral 800 | 0.300 0.007 80 | #302d2a | rules, borders |
| `--spine-grey` | neutral 700 | 0.357 0.008 80 | #3f3c38 | grey book spines |
| `--muted` | neutral 400 | 0.715 0.008 80 | #a6a39e | dates, labels (7.3:1 on bg) |
| `--soft` | neutral 200 | 0.870 0.007 80 | #d7d4cf | body copy |
| `--ink` | neutral 100 | 0.940 0.007 80 | #eeebe6 | headings, main text |
| `--red-tint` | coral 200 | 0.88 0.05 28 | #f7ccc5 | reserved |
| `--red-text` | coral 500 | 0.658 0.19 28 | #ef574b | accent text, rules (5.4:1 on bg) |
| `--red` | coral 700 | 0.50 0.178 28 | #b22520 | the red book spine only |

To add a shade, keep the hue (80 neutral, 28 coral) and move only lightness.

## Contrast

Body text at least 7:1 on `--bg`. Accent text at least 4.5:1. Check any new
pair before shipping.

## Banned

- No pure `#fff` or `#000` anywhere. Use `--ink` and `--bg`.
- No cool grays. Every neutral uses hue 80.
- No solid blocks of accent color. Coral appears as a dot, a rule, a label, or one spine.
- No card grids or boxed tiles on the home page.
- No drop shadows. No rounded corners larger than 10px (code blocks only).
- No hero with two buttons. No third typeface.

## Loop for any change

1. Write the layout in words first.
2. Build it.
3. Screenshot it.
4. List 5 things a default template also has. Fix each. Repeat until the list is empty.
