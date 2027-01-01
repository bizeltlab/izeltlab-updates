---
name: Ízeltláb
description: A breeder's isopod shop where every species is a collectible handheld "Codex" card ("Retro Handheld" style).
colors:
  teal: "#1F8A8A"
  teal-dark: "#14605F"
  teal-text: "#1A7676"
  strip: "#164F4E"
  ink: "#17302E"
  muted: "#4E6663"
  mint-ground: "#E9F1EC"
  paper: "#F6FAF7"
  panel: "#DDEFE3"
  sage: "#DCE8E0"
  line: "#9FC3B8"
  led-yellow: "#F4D35E"
  level-1: "#4C8DF6"
  level-2: "#2EC4B6"
  level-3: "#6CCB5F"
  level-4: "#F4C430"
  level-5: "#E5484D"
  level-1-pastel: "#A9CBF0"
  level-2-pastel: "#A3DCD5"
  level-3-pastel: "#B4DDA4"
  level-4-pastel: "#F5E09E"
  level-5-pastel: "#F4ACA6"
  error: "#B3261E"
  error-bg: "#FBE3E3"
  ok: "#1D7A46"
  deep: "#0D3B3A"
  soft: "#35504D"
  faint: "#5B6B68"
  yellow-soft: "#FFF4CC"
  mist: "#DFE8E4"
  line-soft: "#D5E4DC"
  foam: "#EAF4F1"
typography:
  label:
    fontFamily: "Izeltlab Mono, Courier New, monospace"
    fontWeight: 700
    letterSpacing: "0.08em"
  title:
    fontFamily: "Izeltlab Mono, Courier New, monospace"
    fontWeight: 700
  body:
    fontFamily: "Izeltlab Sans, system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  small:
    fontFamily: "Izeltlab Sans, system-ui, sans-serif"
    fontSize: "max(13px, .8125rem)"
    fontWeight: 600
rounded:
  xs: "4px"
  sm: "6px"
  md: "8px"
  control: "10px"
  box: "12px"
  lg: "14px"
  pill: "999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "14px"
  lg: "20px"
components:
  button-buy:
    backgroundColor: "{colors.led-yellow}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
  button-primary:
    backgroundColor: "{colors.teal}"
    textColor: "{colors.paper}"
    rounded: "{rounded.pill}"
  button-dashed:
    textColor: "{colors.teal-dark}"
    rounded: "{rounded.pill}"
    padding: "6px 14px"
  chip-level:
    backgroundColor: "{colors.level-1-pastel}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
  card-panel:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  input:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
---

# Design System: Ízeltláb

## Overview

"Retro Handheld": the shop is a breeder's field kit. Every species is a Codex card drawn as a handheld scanner (number, name, difficulty gauge, 5-segment power bars, a photo screen with TV lines), floating in 3D over a pale mint ground with faint leaf litter. Around the card the shop stays calm and factual: teal header strip, paper panels, ink outlines and a short hard "press" shadow on controls. The playfulness lives in small details and in the Hungarian wording, never in decoration piled on top. Phone first (402 px iPhone, Chromium first), the PC layout follows; the first paint must already look final, with zero jumps.

## Colors

### Primary
- **Teal** (#1F8A8A): the shop's colour: header, primary buttons, focus rings, ticks. **Teal dark** (#14605F) for text links and pressed states; **Strip** (#164F4E) for the breadcrumb band.

### Secondary
- **LED yellow** (#F4D35E): the one warm accent: "Kosárba vele!", the lit photo pill, badges like "Utolsó 1 db". Never a background for long text.

### Neutral
- **Ink** (#17302E) for text and outlines, **Muted** (#4E6663) for help lines, **Mint ground** (#E9F1EC) for the page, **Paper** (#F6FAF7) and **Panel** (#DDEFE3) for boxes, **Line** (#9FC3B8) for borders and dashed separators. **Soft** (#35504D) for secondary text, **Faint** (#5B6B68) for the quietest, **Deep** (#0D3B3A) for the teal parts' dark edges, **Mist**, **Line-soft** and **Foam** for quiet grounds.

### Meaning
- **Error** (#B3261E on #FBE3E3), **OK** (#1D7A46), **Yellow-soft** (#FFF4CC) for a hint's ground.

### Named Rules
- **The Name Rule (theme 3.126.0):** every colour above is a CSS name (`--izl-error`, `--izl-soft` …) at the top of style.css. Use the name, never the number. `build/style-check.js` stops a build with a hand-typed colour that has a name, a new colour, a line a later one overwrites, or a misspelt name.
- **The Frame Rule (Codex 2.73.0):** the teal card's frame is #1D8282, 6% darker than Teal, so its white label reads at 4.6:1.
- **The Level Rule:** the five level colours (blue, teal, green, gold, red) mean difficulty and nothing else: gauge, pills, power bars, filter. Pastel versions for chips.
- **Group colours** (each card's device colour, e.g. purple for spiders) belong to the Codex card and its header buttons only.

## Typography

- **Izeltlab Mono** (self-hosted IBM Plex Mono subset): labels, titles, numbers ("#014", "ÚTRA KELNEK"), uppercase with tracking, and the logo. It is the handheld's printed lettering.
- **Izeltlab Sans** (self-hosted IBM Plex Sans): all reading text, prices, buttons.
- Page titles are one kind everywhere (lists, search, 404, Kosár, Pénztár): mono 700 on the yellow marker, 30 px on phones, 2.5rem on a computer.
- Text sizes have names: `--izl-fs-12` to `--izl-fs-20` (the number is the size on a phone; an s, xs or f marks another lower limit on small computer screens). Big titles that fit themselves to the window keep their own formula.
- No text below 12 px; small text uses max(13px, .8125rem). Prices use tabular figures.

## Layout

- Product page: the Codex card left (phone: on top) with the buy box and "Tedd mellé!" beside it; on phones a pull-up drawer holds the buy box under the card, with one closed height for every product.
- Shop lists: tiles in a grid with a filter column on PC, a toolbar row on phones. An animal tile has two name lines: the Hungarian name and the English one; the Latin name is on the Codex card (a tile shows it only when there is no English name).
- Swipe left/right moves between species without a page load; edge arrows on PC.
- Editors get one floating "Beállítások" window (parts: Stock, Price and packs, Page, More), English labels.

## Elevation & Depth

- The Codex card is the only real 3D object: perspective, depth slices, glass sheen, a soft drop shadow under it. On phones it floats and turns by itself ("Rest and shine"); with a mouse it follows the mouse.
- Controls use the press shadow `0 0.25rem 0 ink` and move down 2 px when pressed: the handheld's buttons. This hard offset belongs to this world; nothing else gets hard shadows.
- Panels are flat with a 1.5–2 px line border; no glows.

## Shapes

Corners have names, `--izl-r-4`, `-6`, `-8`, `-10`, `-12`, `-14`, `-pill`: 10 px for buttons and fields, 12 px for sheets and tiles, 8 px for small boxes and photos, 6 px for tick boxes, 14 px for panels, pills for chips and filter tags; the card keeps its device corners. Dashed lines (Line colour) separate parts of a box like a ticket stub.

## Components

### Buttons
- **Buy** ("Kosárba vele!"): LED yellow, ink outline, press shadow, full width in the buy box.
- **Primary**: teal pill, white text. **Dashed pill** (`.izl-pd-more`): dashed Line border, teal-dark text, for "add" and opening tools in the editor window.
- **Text link buttons**: teal-dark underlined; destructive ones (Törlés, Delete draft) in red #B3261E.

### Chips
Level pills in the pastel level colours with mono uppercase text; tag chips with a small chevron.

### Cards / Containers
Paper panels with Line borders; the shipping "ticket" (ÚTRA KELNEK / NÁLAD LESZNEK) with a notch and dashed tear line.

### Inputs / Fields
White fields, 2 px Ink border, 10 px radius (`--izl-r-10`), ink text, teal focus outline 3 px with 2 px offset. Tick boxes and round buttons are the shop's own everywhere: 2 px Ink, white ground, Teal dark when picked (white tick, or a dot).

### Codex card (signature)
Handheld device in the group colour: LED dots, number + name + level gauge row, Latin name, photo screen (album with pills bottom right; moving photo plays first, Codex 2.61.0; its own photo always wears faint TV lines, and only while it plays a pixel play arrow blinks and the first pill fills up in blocks, Codex 2.65.0; standing still it wears steady pixel pause bars in the same corner, and that corner sign is a button that stops and plays it, Codex 2.66.0; right after the gif the card makes one slow turn with the glass flashing across, on computers too, and the mouse takes the card over from wherever it is, Codex 2.67.0; on the product page it turns once per animal and then only floats, and not at all when the visitor was already busy with the card, Codex 2.68.0), trait icons, power bars, "Érdekesség" quote, "Leírás" button that flips to the description page.

## Do's and Don'ts

### Do:
- Keep the first paint final: sizes set in CSS, critical CSS per page kind, no jumps.
- Use one motion at a time and stop it: the card waits while the moving photo plays; reduced motion shows everything still.
- Write customer text in playful, slightly archaic Hungarian without loan words; keep care facts plain and factual.

### Don't:
- Don't add decoration the handheld wouldn't have (glows, gradients on text, extra badges).
- Don't use the level colours for anything but difficulty.
- Don't put two animations on the same property of the card (Safari jumps where one ends).
- Don't show placeholder text to customers or invent care values.
