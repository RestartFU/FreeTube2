---
name: FreeTube
description: A private desktop YouTube client dressed in the familiar youtube.com finish.
colors:
  dark-ground: "#0f0f0f"
  dark-raised: "#272727"
  dark-pressed: "#3f3f3f"
  dark-menu: "#282828"
  dark-search-field: "#121212"
  dark-search-border: "#303030"
  dark-search-button: "#222"
  dark-ink: "#f1f1f1"
  dark-ink-secondary: "#aaa"
  dark-ink-tertiary: "#717171"
  dark-chip: "rgb(255 255 255 / 10%)"
  dark-chip-hover: "rgb(255 255 255 / 20%)"
  dark-divider: "rgb(255 255 255 / 10%)"
  dark-hover-overlay: "rgb(255 255 255 / 10%)"
  dark-link: "#3ea6ff"
  light-ground: "#fff"
  light-raised: "#f2f2f2"
  light-pressed: "#e5e5e5"
  light-search-border: "#d3d3d3"
  light-search-button: "#f8f8f8"
  light-ink: "#0f0f0f"
  light-ink-secondary: "#606060"
  light-ink-tertiary: "#909090"
  light-chip: "rgb(0 0 0 / 5%)"
  light-chip-hover: "rgb(0 0 0 / 10%)"
  light-divider: "rgb(0 0 0 / 10%)"
  light-hover-overlay: "rgb(0 0 0 / 6%)"
  light-link: "#065fd4"
  brand-red: "#f33"
  app-tile: "#1c1c1c"
  progress-red: "#f44336"
  live-red: "#c00"
  media-scrim: "rgb(0 0 0 / 80%)"
  overlay-ink: "#fff"
typography:
  display:
    fontFamily: "Roboto, sans-serif"
    fontSize: "36px"
    fontWeight: 700
    lineHeight: "44px"
  headline:
    fontFamily: "Roboto, sans-serif"
    fontSize: "20px"
    fontWeight: 700
    lineHeight: "28px"
  title-list:
    fontFamily: "Roboto, sans-serif"
    fontSize: "18px"
    fontWeight: 500
    lineHeight: "26px"
  title:
    fontFamily: "Roboto, sans-serif"
    fontSize: "16px"
    fontWeight: 500
    lineHeight: "22px"
  body:
    fontFamily: "Roboto, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: "20px"
  label:
    fontFamily: "Roboto, sans-serif"
    fontSize: "14px"
    fontWeight: 500
    lineHeight: "20px"
  caption:
    fontFamily: "Roboto, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: "18px"
  rail-label:
    fontFamily: "Roboto, sans-serif"
    fontSize: "10px"
    fontWeight: 400
    lineHeight: "14px"
rounded:
  badge: "4px"
  control: "8px"
  nav-item: "10px"
  surface: "12px"
  pill: "18px"
  search: "40px"
  round: "50%"
spacing:
  xxs: "4px"
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "40px"
components:
  button-tonal:
    backgroundColor: "{colors.dark-chip}"
    textColor: "{colors.dark-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 16px"
    height: "36px"
  button-ink:
    backgroundColor: "{colors.dark-ink}"
    textColor: "{colors.dark-ground}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 16px"
    height: "36px"
  icon-button:
    backgroundColor: "{colors.dark-chip}"
    textColor: "{colors.dark-ink}"
    rounded: "{rounded.round}"
    size: "40px"
  chip:
    backgroundColor: "{colors.dark-chip}"
    textColor: "{colors.dark-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.control}"
    padding: "0 12px"
    height: "32px"
  chip-hover:
    backgroundColor: "{colors.dark-chip-hover}"
  chip-selected:
    backgroundColor: "{colors.dark-ink}"
    textColor: "{colors.dark-ground}"
  input:
    backgroundColor: "{colors.dark-search-field}"
    textColor: "{colors.dark-ink}"
    rounded: "{rounded.control}"
    padding: "0 12px"
    height: "40px"
  search-field:
    backgroundColor: "{colors.dark-search-field}"
    textColor: "{colors.dark-ink}"
    rounded: "{rounded.search}"
    padding: "0 16px"
    height: "40px"
  search-button:
    backgroundColor: "{colors.dark-search-button}"
    textColor: "{colors.dark-ink}"
    width: "64px"
    height: "40px"
  menu:
    backgroundColor: "{colors.dark-menu}"
    textColor: "{colors.dark-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.surface}"
    padding: "8px 0"
  menu-item:
    padding: "8px 16px"
  dialog:
    backgroundColor: "{colors.dark-menu}"
    textColor: "{colors.dark-ink}"
    rounded: "{rounded.surface}"
    padding: "24px"
  toast:
    backgroundColor: "{colors.dark-ink}"
    textColor: "{colors.dark-ground}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    padding: "14px 16px"
  top-bar:
    backgroundColor: "{colors.dark-ground}"
    height: "56px"
    padding: "0 16px"
  nav-rail-item:
    textColor: "{colors.dark-ink}"
    typography: "{typography.rail-label}"
    rounded: "{rounded.nav-item}"
    padding: "16px 0 14px"
    width: "64px"
  nav-guide-item:
    textColor: "{colors.dark-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.nav-item}"
    padding: "0 12px"
    height: "40px"
  nav-guide-item-current:
    backgroundColor: "{colors.dark-raised}"
  thumbnail:
    backgroundColor: "{colors.dark-raised}"
    rounded: "{rounded.surface}"
  thumbnail-compact:
    rounded: "{rounded.control}"
    width: "168px"
  duration-badge:
    backgroundColor: "{colors.media-scrim}"
    textColor: "{colors.overlay-ink}"
    rounded: "{rounded.badge}"
    padding: "0 4px"
---

# Design System: FreeTube

## Overview

**Creative North Star: "The Familiar Feed"**

FreeTube wears the youtube.com finish on purpose. A YouTube viewer should know where everything is before they read a single label: a 56px top bar with a centred pill search, a mini rail or a full guide on the left, a grid of 12px-rounded thumbnails with two-line titles, and a Watch page with the player, the title and a 402px recommendation column. The system mirrors that familiarity. It does not try to invent a FreeTube look.

Chrome recedes so content can lead. Grounds are a flat near-black (Dark) or pure white (Light), and surfaces stay flat. Structure comes from translucent tonal fills (chips, hover washes) and hairline dividers, not from cards or shadows. The only saturated colour in the shell is the brand red of the mark. Thumbnails and avatars supply the rest of the colour. One shadow recipe exists, and only things that float use it: menus, dialogs, dropdowns.

The type is a single family, Roboto as a variable font, with three working weights (400, 500, 700) on a tight pixel ramp. The shapes are equally small in number: pills for actions, 8px for chips and fields, 12px for media and floating surfaces, circles for avatars and icon buttons.

Only the Dark and Light base themes are targets. The other bundled themes keep their token overrides and may render imperfectly. Nothing below is written for them.

**Key Characteristics:**
- Flat #0f0f0f / #fff grounds, with tonal translucent fills instead of cards.
- Roboto variable font at 400/500/700, 10px to 36px, pixel line heights.
- Pill buttons (36px tall, 18px radius), 32px chips with 8px radius, 12px media corners.
- 56px top bar, 72px mini rail or 240px guide, auto-fill grid of 260px-minimum cards.
- Outline icons in the shell, 24px, 1.75 stroke, thickened to 2.25 when current.
- 150ms ease-out on every state change.

## Colors

The palette is achromatic. Neutral greys carry all structure, and colour is spent only on the brand mark, links and media state.

### Primary
- **Ink** (dark-ink / light-ink): the text colour, also used as the strongest fill. The subscribe button, the selected chip and the toast invert to an ink background with ground-coloured text. In this system the primary action is spoken in ink, not in a hue.

### Secondary
- **Link Blue** (dark-link / light-link): links, the input focus border, the selection highlight (35% mix), the toast focus ring and the "filters changed" ring on the filter button. These match YouTube's own link blues for each theme.

### Tertiary
- **Mark Red** (brand-red): only in the logo mark's two bars. It never appears in UI controls.
- **Progress Red** (progress-red): the watched-progress bar under thumbnails, taken from the default Red main colour.
- **Live Red** (live-red): the background of the LIVE duration badge.

### Neutral
- **Ground** (dark-ground / light-ground): the page, top bar and side nav background. There is one ground per theme and no secondary panel colour.
- **Raised** (dark-raised / light-raised): thumbnail placeholders, the current item in the guide, and side nav hover.
- **Pressed** (dark-pressed / light-pressed): the side nav active press and current-item hover.
- **Menu Surface** (dark-menu; Light uses light-ground): menus, dropdowns, dialogs and select options.
- **Search Field / Border / Button**: the search pill's field, its 1px border and its grey 64px submit cap. Other text inputs and selects reuse the same field and border.
- **Chip and Chip Hover** (translucent): the default fill of tonal buttons, chips and icon buttons, plus menu-item hover. Because these fills are translucent, they work on any ground.
- **Hover Overlay** (translucent): a wash laid over a button through an inset shadow, and the halo around switch knobs.
- **Divider** (translucent): 1px hairlines between nav groups, under the About brand block, and as the ring around floating surfaces.
- **Ink Secondary / Tertiary**: metadata lines (channel, views, age), and then placeholders, empty states and watched-item titles.
- **Media Scrim** and **Overlay Ink**: white text on 80% black for badges on top of thumbnails.

### Named Rules
**The Red Is The Mark Rule.** Brand red (#f33) belongs to the logo bars. Do not use it for buttons, chips, links or selection. Progress and live state use their own reds.

**The Ink Is Primary Rule.** The emphatic fill is the text colour inverted onto the ground (subscribe, selected chip, toast). New primary actions follow that pattern; they do not introduce a hue.

**The Translucent Fill Rule.** Tonal fills are alpha whites (Dark) or alpha blacks (Light), never opaque greys. That keeps one recipe valid over the ground, over menus and over hover states.

## Typography

**Display Font:** Roboto (bundled variable TTF, weights 100 to 900, width 75 to 100%), with sans-serif fallback
**Body Font:** Roboto
**Label/Mono Font:** Roboto

**Character:** A single neutral grotesque used the way YouTube uses it. Hierarchy comes from weight steps (400 for reading, 500 for anything you can act on or scan as a title, 700 for page-level headings) rather than from size jumps.

### Hierarchy
- **Display** (700, 36px, 44px): the channel name in the channel header and the app name on About. One per page at most.
- **Headline** (700, 20px, 28px): the Watch video title, page titles, settings section titles and dialog titles.
- **Title, list** (500, 18px, 26px): video titles in list or search-result layout, clamped to two lines.
- **Title** (500, 16px, 22px): video titles in grid cards, and group headings (side nav section titles, settings search groups, About chunk titles).
- **Body** (400, 14px, 20px): descriptions, guide labels, menu items, dialog text, toast text, form labels and switch labels.
- **Label** (500, 14px, 20px): buttons, chips, select labels, and the current menu item.
- **Caption** (400, 12px, 18px): metadata in sidebar and compact items. Badges and video tags use the same size at 500.
- **Rail Label** (400, 10px, 14px): the labels under the icons of the 72px mini rail.

### Named Rules
**The Three Weights Rule.** Use only 400, 500 and 700. 500 marks something actionable or scannable, 700 marks a page or dialog heading, and nothing is lighter than 400.

**The Pixel Ramp Rule.** Sizes come from the set 10 / 12 / 14 / 16 / 18 / 20 / 36 with paired pixel line heights. No uppercase or tracking: labels sit in sentence case at default letter-spacing.

## Layout

The app is a two-region shell. A sticky top bar (56px, 16px inline padding) is a three-column grid: menu button and mark; a centre containing back/forward and a search pill that flexes up to 640px; then new-window and profile on the right. Under it, a sticky side nav (height of the viewport minus 56px) is either a **72px mini rail** (icon stacked over a 10px label, 4px inner padding) or a **240px guide** (24px icon, 24px gap, 14px label, 40px rows, 12px inner padding). The router view has a 12px margin all round.

- **Feed grid:** auto-fill columns with a 260px minimum, 40px row gap and 16px column gap. Each card is a 16:9 thumbnail, 12px of space, then title and meta.
- **Watch:** a two-column grid of `minmax(0, 1fr)` and 402px with a 24px column gap, capped at 1754px and centred. Recommendations use 168px compact thumbnails.
- **Reading pages:** About is capped at 1040px; settings rows at 1040px within a 1320px page; the channel page at 1284px.
- **Rhythm:** 4px steps, used mostly at 4, 8, 12, 16, 24 and 40. Chip rows use a 12px gap and sit 24px above the grid.
- **At 680px and below:** the top bar becomes fixed with a bottom hairline and 8px padding. Search drops into a fixed bar below it. The side nav becomes a 56px bottom tab bar with a top hairline, and toasts move above it.
- **Other breakpoints:** settings goes to two columns at 1016px and up; selects go full-width at 800px and below.

## Elevation & Depth

The system is flat. Grounds, nav, the top bar, cards and settings sections carry no shadow; depth comes from tonal fills (raised, chip, pressed) and 1px translucent dividers. Elevation is reserved for things that float above content and dismiss.

### Shadow Vocabulary
- **Floating surface** (`box-shadow: 0 4px 32px rgb(0 0 0 / 18%), 0 0 0 1px var(--divider-color)`): menus, icon-button dropdowns, the profile dropdown on subscribe, dialogs, the password dialog, and the Watch playlist and live chat panels. The 1px ring keeps the edge visible on the Dark ground, where the blur alone disappears.
- **Toast** (`box-shadow: 0 4px 16px rgb(0 0 0 / 24%)`): the inverted ink toast only.
- **Switch knob** (`box-shadow: 0 1px 3px rgb(0 0 0 / 40%)`): the 20px toggle knob, plus a 10px hover-overlay halo on hover.

### Named Rules
**The One Recipe Rule.** Anything that floats uses the floating-surface recipe: 12px radius, on the menu surface. There are no per-component shadow variants.

**The Flat Content Rule.** Video cards, channel cards and settings sections never get a shadow or a card background. A thumbnail's own rounded image is the card.

## Shapes

Corners follow role, not size:
- **Pill, 18px**: every 36px button, the subscribe split button and the logo hover target (20px on 40px).
- **Search, 40px**: the two ends of the search field and its submit cap, which join into a single pill.
- **Control, 8px**: chips, text inputs, selects, toasts, tooltips, compact thumbnails, chapter rows and community poll options.
- **Nav item, 10px**: rail and guide rows, nav channels and settings search results.
- **Surface, 12px**: grid and list thumbnails, menus, dropdowns and dialogs.
- **Badge, 4px**: duration, watched and tag badges on media.
- **Round**: avatars, icon buttons, the 40px nav buttons and switch knobs.

Borders are rare. Only the search pill, inputs and selects have a 1px stroke. Everything else is separated by fill or by a hairline divider.

The brand mark is drawn on a 24-unit grid: a vertical bar (5.6 by 20) and a top bar (12.6 by 5.6), both with a 2.3 radius, plus a rounded play triangle nested in the F's open corner. In the shell, the bars are brand red and the triangle is ink. The app tile puts the mark at 1.6x scale on a #1c1c1c square with a 14/64 radius and a white triangle.

## Components

### Buttons
Quiet tonal pills. The weight of an action comes from its fill, not its size.
- **Shape:** full pill (18px radius on a 36px minimum height), 16px inline padding, 8px icon gap, label type.
- **Tonal (default look):** chip fill with ink text.
- **Ink:** ink fill with ground text, used for Subscribe. Once subscribed it falls back to tonal. With a profile dropdown it splits into two halves separated by a 1px divider at 25% opacity.
- **Hover:** an `inset 0 0 0 100px` hover-overlay wash, or 0.88 opacity on the ink fill. Press shows a white radial ripple.
- **Focus:** a 2px ink outline with a 2px offset. **Disabled:** 40% opacity.
- **Icon buttons:** circular, 36 to 40px, transparent in the shell with a chip fill on hover and chip-hover on press. The `base` variant rests on chip.

### Chips
- **Style:** 32px tall, 12px inline padding, 8px radius, chip fill, label type, no border.
- **State:** hover moves to chip-hover; the selected chip inverts to an ink fill with ground text. Feed tabs (Videos, Shorts, Live, Posts) and channel tabs are chips.

### Cards / Containers
- **Corner Style:** the thumbnail carries the 12px radius (8px in the Watch sidebar). The card itself has no box.
- **Background:** none. The raised colour shows only as a placeholder while a thumbnail loads.
- **Shadow Strategy:** none (see Flat Content Rule).
- **Overlays:** duration bottom-right and watched top-left, both scrim badges with an 8px inset. A 4px progress-red bar runs along the bottom edge. Watched items drop to 55% thumbnail opacity with tertiary titles, and restore on hover.

### Inputs / Fields
- **Style:** 40px tall, 1px search-border stroke, search-field fill, 8px radius, 12px padding, 16px text (14px in selects). Selects use a 20px outline chevron in ink-secondary.
- **Focus:** the border changes to link blue. Selects add a 1px inset link-blue ring on keyboard focus.
- **Search pill:** the field is rounded only on its start side, and a 64px grey cap with a magnifier ends it. Suggestions open in a floating surface.
- **Toggle:** a 36 by 14 track (7px radius) with a 20px knob. Off is chip-hover with a white knob. On is the accent at 50% with an accent knob.

### Navigation
- **Top bar:** ground background with no divider on desktop. Holds the menu, the mark (26px font-size, 40px hover pill) and 36px back/forward arrows that go to 35% opacity when disabled. On Linux and Windows it is also the window's title bar: the empty areas drag the window, and 32px round minimize, maximize and close buttons sit at the end, above any prompt overlay. Close turns red on hover.
- **Rail / guide:** 10px-radius rows. Hover uses raised and press uses pressed. The current route gets 500 weight and a 2.25 icon stroke, plus a raised fill in the guide. Groups are split by 1px dividers with a 12px block margin. Subscribed channels appear as 24px round avatars.
- **Mobile:** a bottom tab bar, with labels under the icons.

### Menus, Dialogs, Toasts
- **Menu:** the floating surface, 8px block padding, 8 by 16px items, chip fill on hover or current, 1px dividers between groups.
- **Dialog:** a 50% black scrim behind a floating surface with 24px padding (16px at 680px and below), a headline title and right-aligned pill actions with an 8px gap. Widths step through 480, 560 and 1200px.
- **Toast:** an inverted ink block, 8px radius, 288 to 568px wide, anchored bottom-left 24px from the edges. It enters with a 150ms fade and 8px rise.

### Logo Mark
The icon-only identity. There is no wordmark in the shell. It is an inline SVG sized by font-size, its bars and play triangle bound to `--logo-mark-bars` and `--logo-mark-play`, so the colours can switch per theme (and to the header text colour when the top bar is coloured).

### Outline Icons
Shell icons are drawn as 24-unit SVG paths: no fill, `currentcolor` stroke, 1.75 width, round caps and joins. The current nav item uses a 2.25 stroke.

## Do's and Don'ts

### Do:
- **Do** use flat grounds (#0f0f0f / #fff) and separate regions with translucent fills and 1px dividers.
- **Do** make new actions 36px pills with an 18px radius, tonal by default and ink for the single emphatic action.
- **Do** use the 32px, 8px-radius chip with an ink-inverted selected state for any tab or filter row.
- **Do** put every menu, dropdown and dialog on the menu surface with a 12px radius and the floating-surface shadow.
- **Do** draw new shell icons in the outline style (24px grid, 1.75 stroke, round caps).
- **Do** keep thumbnails at 16:9 with 12px corners (8px when compact) and scrim badges with 4px corners.
- **Do** animate state changes at 150ms ease-out.

### Don't:
- **Don't** put content in cards with backgrounds or shadows. The thumbnail is the card.
- **Don't** use brand red for UI. It belongs to the mark's bars.
- **Don't** use weights other than 400, 500 and 700, and don't set labels in uppercase or with letter-spacing.
- **Don't** create new shadow recipes. Floating surfaces share one, and in-flow elements have none.
- **Don't** add YouTube logos or trademarks to the chrome. The identity is the FreeTube mark.
- **Don't** use filled glyph icons for new shell or navigation icons.
