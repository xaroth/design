# @xaroth.nl/design

## 0.13.1

### Patch Changes

- [#69](https://github.com/xaroth/design/pull/69)
  [`edd78b0`](https://github.com/xaroth/design/commit/edd78b046d013a25e683dafc2b9c642e269a0c4d) - Modal and Dialog
  ignore the cancel and close events of a dialog nested in them, so Escape closes only the top one. Closing returns
  focus to the element that opened it. The dialog resets the text alignment, white space, weight, transform and letter
  spacing it would inherit from where it is mounted.

- [#80](https://github.com/xaroth/design/pull/80)
  [`a3d0771`](https://github.com/xaroth/design/commit/a3d0771b970a38beba55b4231c1a28dcfed0f6d8) - Update the Sofia Sans
  font package to 6.0.0.

## 0.13.0

### Minor Changes

- [#65](https://github.com/xaroth/design/pull/65)
  [`6391893`](https://github.com/xaroth/design/commit/6391893a3adc6502800108840764a7d2b1db676e) - New `Bar` part for a
  bar under the header: navigation at the start (`start`), fields right aligned at the end (`end`), a line under it, and
  a polite live region under the bar for one short `notice`. The live region is always rendered, so a notice that
  appears or changes later is announced. Below 720px of its own width the fields come first, on as many lines as they
  need, and the navigation under them.

- [#62](https://github.com/xaroth/design/pull/62)
  [`78fafa4`](https://github.com/xaroth/design/commit/78fafa482be8b486595497db8e0e4f29584ccbd6) - Field takes
  `layout="inline"`: the label and the control on one row, the control at its own width, help and error under the row.
  Stacked stays the default and renders the same HTML as before.

### Patch Changes

- [#65](https://github.com/xaroth/design/pull/65)
  [`6391893`](https://github.com/xaroth/design/commit/6391893a3adc6502800108840764a7d2b1db676e) - Header (inline):
  actions sit at the right end of the bar when there is no navigation, as they already did on narrow bars.

## 0.12.1

### Patch Changes

- [#60](https://github.com/xaroth/design/pull/60)
  [`58d72e8`](https://github.com/xaroth/design/commit/58d72e81433ad5e1b29caea24deb1781c59f1a40) - ItemCard shows no
  footer when its children are false, null or blank, in React and Astro.

## 0.12.0

### Minor Changes

- [#58](https://github.com/xaroth/design/pull/58)
  [`393ad0f`](https://github.com/xaroth/design/commit/393ad0fe75dfb9cc173f96f378e0f07b3d7640e9) - Add `ReplacementList`
  and `Replacement`: what each entry becomes, or the lines it gains when nothing replaces it, with room for marks such
  as tags. Empty `to` and `meta` content counts as absent, in React and Astro.

## 0.11.0

### Minor Changes

- [#54](https://github.com/xaroth/design/pull/54)
  [`2926190`](https://github.com/xaroth/design/commit/2926190996581466d281b171ed6c5d942b363b82) - Add EquipmentSlots and
  EquipmentSlot: named slots that hold an item or show an empty state, with actions, laid out as a grid of cards or a
  list of rows. With `href` the item, or the empty label, is a link that chooses the slot, marked `aria-current` when
  `current`.

- [#53](https://github.com/xaroth/design/pull/53)
  [`15f7178`](https://github.com/xaroth/design/commit/15f71785f76206bac5a4fcbc2f63d6afa361f7b4) - Add ItemCard and
  ItemName: an item's name, base and mod lines, its name in the rarity's color (ItemName also tells screen readers the
  rarity), with a quiet mark on lines that do not count. Every theme gets `--x-color-rarity-normal`, `-magic`, `-rare`
  and `-unique`.

- [#55](https://github.com/xaroth/design/pull/55)
  [`e65e26d`](https://github.com/xaroth/design/commit/e65e26d222af4021cdeb4e7cd9ff7af1b4abe64a) - Workspace takes `nav`,
  shown above the main region, such as tabs that switch what it shows while the panel stays, and `scroll`, for a main
  region that scrolls instead of clipping.

## 0.10.0

### Minor Changes

- [#50](https://github.com/xaroth/design/pull/50)
  [`0bc021a`](https://github.com/xaroth/design/commit/0bc021a2e0c7a49af8ee179c142e699bdfb1280e) - Add StatChangeList and
  StatChange: rows of a stat's name, old value and new value, marked better, worse or neutral by color and shape.

## 0.9.0

### Minor Changes

- [#48](https://github.com/xaroth/design/pull/48)
  [`0050ce8`](https://github.com/xaroth/design/commit/0050ce810c189f74774d1cc966f18cbde5ebdf20) - Add `HoverCard`: a
  small card with a title, lines and optional body, shown at a point inside its positioned container and kept inside it.
  It flips to the side of the point that has room, in CSS only, for things without a DOM element of their own such as
  nodes on a canvas.

## 0.8.0

### Minor Changes

- [#44](https://github.com/xaroth/design/pull/44)
  [`f96767b`](https://github.com/xaroth/design/commit/f96767be509892903f7220e15d665f5b4f2b3e9e) - Add a pbt favicon:
  `favicon/pbt.svg`, a `favicon/pbt.ico` fallback (16, 32 and 48 px) and a 180 px touch icon `favicon/pbt-180.png`.

## 0.7.0

### Minor Changes

- [#41](https://github.com/xaroth/design/pull/41)
  [`1683a3e`](https://github.com/xaroth/design/commit/1683a3eb2e164a39aa7b709a894504a7cbb08895) - PageHead takes
  `compact`, a smaller title and tighter gaps for the top of a panel, and `titleFocusable`, which puts `tabindex="-1"`
  on the title so a script can move focus to it after a screen change. React also takes `titleRef` for the title
  element.

### Patch Changes

- [#40](https://github.com/xaroth/design/pull/40)
  [`02f084c`](https://github.com/xaroth/design/commit/02f084cb8bbe4954bed146ae7ca0eb6592f9c747) - The header folds its
  nav by its own width instead of the viewport's, so a header in a narrow region folds too. In a workspace the header
  spans the full width.

## 0.6.0

### Minor Changes

- [#34](https://github.com/xaroth/design/pull/34)
  [`827f960`](https://github.com/xaroth/design/commit/827f96044e943f4bea69ee240846945633b1b59c) - Add ChoiceCard: one
  option of a radio group drawn as a card, with a title, a short text and an optional image. Cards in a RadioGroup tile
  as a grid.

- [#36](https://github.com/xaroth/design/pull/36)
  [`b29cb8d`](https://github.com/xaroth/design/commit/b29cb8da4fda4a06c33bc1c896fc61ca6b50d34a) - Add Workspace: an app
  screen that fills the viewport with a header, a main region that takes the remaining space and a side panel. Only the
  panel scrolls. Below 720px of its own width the panel moves under the main region.

### Patch Changes

- [#37](https://github.com/xaroth/design/pull/37)
  [`f24392b`](https://github.com/xaroth/design/commit/f24392bf45838122401f22d34fe54b48a001223d) - Workspace: a single
  child of the main region fills it. EmptyState: content is centered when the state is taller than it. ChoiceCard: cards
  in a horizontal group keep the same gap between rows as between columns.

## 0.5.0

### Minor Changes

- [#30](https://github.com/xaroth/design/pull/30)
  [`3bb2f5b`](https://github.com/xaroth/design/commit/3bb2f5be3951db71faf8b2b88c05bd03b49a55ec) - Density utilities
  `x-density-comfortable`, `x-density-compact` and `x-density-dense` set the row spacing and text size of description
  lists in an area. The `pbt` theme defaults to compact; other themes are unchanged.

- [#31](https://github.com/xaroth/design/pull/31)
  [`9cb62ef`](https://github.com/xaroth/design/commit/9cb62ef10d47417d4ee0f19f63a1085b0c14d8b7) - Description list items
  take an optional `change` (`{ amount, effect: 'better' | 'worse', label? }`): the row gets a success or danger wash,
  the amount shows with an up or down triangle, and screen readers hear the effect after the amount.

- [#32](https://github.com/xaroth/design/pull/32)
  [`55da5cb`](https://github.com/xaroth/design/commit/55da5cbc17d90f52637775d29f6bceec2fda2ae4) -
  `DescriptionListGroups` and `DescriptionListGroup` put titled description lists in one area, stacked or in columns
  that follow the area's width (one column in a side panel, several on a wide screen). Description lists take `striped`
  to shade every other row. Density utilities also set the gap between groups.

- [#29](https://github.com/xaroth/design/pull/29)
  [`cb0473c`](https://github.com/xaroth/design/commit/cb0473ccc3615029c2b15859fadd3ca7a153c38c) - New `pbt` theme for
  pbt-web: neutral graphite with a muted stone accent, Onest throughout, square shapes and little ornament, tuned for
  dense panels of numbers. Load `themes/pbt.css` or use `data-x-theme="pbt"`.

## 0.4.0

### Minor Changes

- [#21](https://github.com/Xaroth/design/pull/21)
  [`11069b6`](https://github.com/Xaroth/design/commit/11069b61f39b95d55af2601db33d73940cff02e5) - Tooltip: add `left`
  and `right` placements. The bubble centers vertically on the trigger, flips once to the other side when it does not
  fit, stays 8px inside the viewport and keeps the arrow on the trigger's middle. Side placements ignore the horizontal
  alignment tokens (`--x-tooltip-left`, `--x-tooltip-shift`, `--x-tooltip-arrow-left`).

## 0.3.1

### Patch Changes

- [#16](https://github.com/Xaroth/design/pull/16)
  [`975b05f`](https://github.com/Xaroth/design/commit/975b05fec53d9d851cdce703a896d863c01798dd) - Tooltip: show the
  bubble in the top layer (Popover API) at fixed coordinates. Overflow containers no longer clip it or grow a scrollbar
  for it, it shows above modal dialogs, flips once when the requested side does not fit, and stays 8px inside the
  viewport. `open` tooltips keep the inline bubble. Browsers without popover support keep the CSS-only bubble. Adds
  `tooltipScript` and `installTooltips`; `tooltipEscapeScript` is deprecated.

## 0.3.0

### Minor Changes

- [#13](https://github.com/Xaroth/design/pull/13)
  [`d74de3d`](https://github.com/Xaroth/design/commit/d74de3d7e82ad8b71f5f6099feacfcaa3dcc25b1) - Add `Modal`, `Dialog`
  and `ConfirmDialog`, built on the native modal `<dialog>`. `Modal` is the centered surface with backdrop, Escape and
  backdrop dismissal, and scroll lock. `Dialog` adds a title, body, actions and a close button. `ConfirmDialog` is the
  "are you sure" preset with a danger tone and a pending state. React is controlled through `open` and `onClose`; Astro
  opens and closes through invoker commands (`modalCommand`) without client JS. Adds the `--x-color-overlay` token to
  both themes.

## 0.2.0

### Minor Changes

- [#7](https://github.com/Xaroth/design/pull/7)
  [`cda755f`](https://github.com/Xaroth/design/commit/cda755faa74c849129d1a37db52620da517e18b8) - New theme fonts. EVE
  Online uses Saira, Sofia Sans and Azeret Mono. Xaroth uses Alegreya SC, Alegreya, Alegreya Sans and Red Hat Mono.

### Patch Changes

- [#6](https://github.com/Xaroth/design/pull/6)
  [`62e4b41`](https://github.com/Xaroth/design/commit/62e4b41fb2902b8d5de367557810631699fa6b6c) - Prose and
  DescriptionList link colors only apply to plain links, so a Button, Tag or other part rendered as an `<a>` inside them
  keeps its own color.
