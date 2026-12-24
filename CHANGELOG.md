# Changelog

All notable changes to **ThemeKit** are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html) — from **1.0.0** on,
breaking changes bump the **major**.

## [Unreleased]

## [1.26.2] - 2026-12-24

### Fixed

- **Pushing a screen with a styled `.buttonDock` no longer freezes the app.** A style pads the bar by
  `safeAreaBottomInset` and the inset is measured under the bar, so on 3x screens floating-point noise in the
  measurement could keep layout from ever settling. `ButtonDockChromeStyleConfiguration.safeAreaBottomInset` now only
  changes when the inset moves by a point or more.

## [1.26.1] - 2026-12-16

### Fixed

- **Bottom sheets keep only the side safe area both edges share.** The system hands a sheet the window's side
  insets even where the sheet covers what caused them, so on iPhone Duo the trailing system strip left the content
  of every `.bottomSheet` and `sheetHost()` sheet short of its right edge. A one-sided inset is now dropped and the
  content sits symmetrically; a notch on both sides in landscape is still kept.

## [1.26.0] - 2026-10-08

### Added

- **`.dateWheelPickerSelectionBand(_:)`** draws the choice's band once behind the middle row of the `DateWheelPicker`s
  in a view; it stays put while the drum spins past it. The closure gets a `DateWheelPickerSelectionConfiguration`
  (`isEnabled`). Unset, ThemeKit's own style draws its band and a custom style none, so a style that paints its
  selected row keeps working as before.

### Changed

- **`DefaultDateWheelPickerStyle`'s soft primary surface** is drawn as the selection band, no longer behind the
  selected row, so it no longer slides with the rows during a spin.

## [1.25.0] - 2026-10-07

### Changed

- **`DateWheelPicker` spins with momentum.** Let go after a drag, a column carries on with the fling — about two and
  a half times SwiftUI's own prediction, as far as a scroll view's would go — through the rows between, slowing to a
  stop on one (0.2–1.25s by distance). A fast fling turned a year column ten years before; it now turns about
  seventeen, and the rows are seen passing rather than jumping. A tap turns a day or month column the short way round.
  A finger stops a spin where it is.
- **`DateWheelPicker` shows a selection outside its `range` at the nearer end** of it. A year outside the column
  used to show the column's first year.
- **`DateWheelPicker` reads its calendar once a render**; it built a `Calendar` for every value it read.

## [1.24.0] - 2026-10-06

### Added

- **`CouponChromeStyle`** (`.couponChromeStyle(_:)`) draws a `Coupon` — the shell, the label and code, the icon,
  discount and expiry, and the copy control. The coupon keeps the copy action and its copied state (1.2s), the
  caller's `onCopy`, the copy control's accessibility words and the motion; a `CouponChromeStyleConfiguration`
  carries them with the content and the axes (`couponStyle`, `size`, `fullWidth`). `DefaultCouponChromeStyle`
  (`.default`) draws the stock look. With no style set the coupon draws exactly as before.

## [1.23.0] - 2026-10-05

### Changed

- **`MultiLineTextInput` with an empty label** draws no header line over the box, and VoiceOver names the editor by
  its placeholder. The message row under the box shows only with a message or a character counter.

## [1.22.0] - 2026-10-05

### Added

- **`FieldButton.valueTextStyle(_:)`** — the value's type, `.bodyBase400` by default, the way `labelTextStyle(_:)` sets
  the label's.

## [1.21.0] - 2026-10-05

### Added

- **`View.accordionMotion(_:)`** — the `MotionSpring` accordions in a subtree open and close on (`.layout` is
  Compose's expand). `nil`, the default, keeps the eased `Motion.base`.
- **`View.tooltipScalesIn(_:)`** — tooltips grow out of their arrow as they appear, on `MotionSpring.layout`, instead of
  only fading. Off by default.

## [1.20.0] - 2026-10-05

### Added

- **`MotionSpring`** — physical spring tokens named by what they move (`value`, `layout`, `sheet`, `effect`, `exit`,
  `nudge`, `settle`), each a stiffness and a damping ratio as Jetpack Compose and Material 3 name them, so an iOS and
  an Android app share one motion language. `response = 2π / √stiffness`; `animation` is an
  `interpolatingSpring` (iOS 15.6 floor). Gated like the rest: `MicroMotion.animation(_: MotionSpring, …)`.
- **`Motion.standard` / `.decelerate` / `.accelerate`** — Material's standard `(0.4, 0, 0.2, 1)`, entering and leaving
  curves for each duration, beside the symmetric `animation`.
- **`View.shake(trigger:amplitude:)`** — a four-beat side shake (each beat 60% of the last) with a selection tick per
  beat, for something the user must fix. Reduce Motion or `microAnimations(false)` keep the view still; the ticks
  still play. `ShakeBeats.offsets` exposes the beats.
- **`View.selectionHaptics(_:)`** — an opt-in selection tick on `ThemeToggle`, `Checkbox` and `RadioButton` when their
  value changes. Off by default, so no app's feel changes under it.
- **`Haptics.selection()`** — the selection feedback generator.

## [1.19.0] - 2026-10-03

### Added

- **`TextInput.hasError(_:)`** — rings the field and its label in the error colour without a message under it, for a
  screen that words the error elsewhere (as `OTPInput.hasError(_:)`).

## [1.18.0] - 2026-10-03

### Added

- **`OTPInput.digitTextStyle(_:)`** — the digits' and placeholders' type, `.headingBase` unless set. A design system
  whose code boxes are larger (a 64pt box with 28pt digits) sets its own; the boxes' chrome was already the
  `FieldStyle`'s.
- **`OTPInput.hasError(_:)`** — rings the boxes in the error colour without a message under them, for a screen that
  words the error elsewhere.

## [1.17.0] - 2026-10-03

### Added

- **`View.infoMessageIcons(_:)`** — shows or hides the severity glyph before the messages under fields
  (`InfoMessageList`: `TextInput`, `SelectBox`, `PhoneField` and the rest). On by default; a design system
  whose form errors are plain coloured text turns it off. The text, its colour and the error state stay.

## [1.16.0] - 2026-10-03

### Added

- **`AlertToast.leading(_:)`** — a custom leading view in place of the status glyph, as `Callout` and
  `InfoBanner` have: a design system's own icon font instead of an SF Symbol. It wins over `icon(_:)`;
  the loading spinner still wins over it. VoiceOver reads it as the variant's status.
- **`AlertToast.titleTextStyle(_:)`** — the title's type, `.labelBase600` unless set. A toast on a light
  surface (a custom `ToastStyle`) may want a lighter weight.

## [1.15.0] - 2026-10-02

### Added

- **`DateWheelPicker`** — a day / month / year drum picker for a date the user knows by heart (a birth
  date, a passport's expiry), where paging a month calendar back forty years is the wrong tool. Pure
  SwiftUI, no `UIPickerView`: three columns of five rows, the middle one chosen; drag (with the fling's
  momentum) or tap a row. Days and months run round past their ends, years stop at theirs. The day
  column follows the month and the year — a day the new month lacks moves to its last day — and
  `.range(_:)` keeps the date inside its bounds. Each column is one adjustable VoiceOver element.
  `.columnTitles(day:month:year:)` puts headers over the columns.
- **`DateWheelPickerStyle`** (`.dateWheelPickerStyle(_:)`) — draws a column's rows and header from
  `DateWheelPickerRowConfiguration` (label, `isSelected`, `distance` from the middle, `isEnabled`) and
  `DateWheelPickerHeaderConfiguration`. The picker keeps the behaviour and the row metrics; a host design
  system paints the chosen row's surface and the fade around it. `DefaultDateWheelPickerStyle` draws the
  chosen row on the primary's soft surface in the hero's text.
- **`FieldButton.errorText(_:)`** and **`FieldButton.labelTextStyle(_:)`** — a trigger field can be in error
  now, as `SelectBox` can: the message sits under it (`.bodySm400`, error colour), the label turns the error
  colour and the `FieldStyle` gets `hasError`; an empty field's hint (its name, then) turns it too; VoiceOver
  reads the message as the trigger's hint. The label's
  type stays `.overline500` unless set. A form whose "choose a country" field is required needed both.
- **`TextInput.floatingLabelTextStyle(_:)`** — the type a `.floating` label takes once it has floated
  (focused or filled); `.labelSm600` by default, so nothing changes unless it is set. For a design whose
  filled field names its value in a smaller overline above it.

## [1.14.0] - 2026-09-23

### Added

- **`PriceTrendPoint.priceText`** — the price in the host's own words, for a chart whose prices are
  already worded. A second initialiser takes it (`PriceTrendPoint("13", sublabel: "Çar", price: 43,
  priceText: "4.300 TL")`); the old one is untouched and `nil` formats the number as before. When it
  is there, the column's value, the axis rows and — the reason this exists — the column's
  accessibility label all say it, so the drawing and the announcement agree. A style reads it as
  `configuration.priceText`, as it already did.

  It exists because the chart needs a *number* to measure a bar against the others, and a host may
  have only words: a fare calendar is handed "4.300 TL" by its backend, or sizes a column by a share
  rather than a sum. Such a host had to pass its measurement as the price — and the chart then
  formatted *that* into the column's accessibility label, which no style could override, because the
  label is applied to the whole column outside the style's body. VoiceOver announced a price that was
  nowhere on screen. Found by a UI test reading a real accessibility tree, not by looking.

  `price` still measures the bar; `priceText` only speaks.

## [1.13.0] - 2026-09-23

### Added

- **`PriceTrendChartStyle`** (`.priceTrendChartStyle(_:)`) draws a `PriceTrendChart`'s columns — the
  value over the bar, the bar, and the day under it — while the chart keeps the points, which one is
  selected and the tap that changes it, the layout (the stack, its spacing, the bar width, the
  scrolling), the header with its paging, the axis overlay and the accessibility. ADR-0009 again: the
  protocol, a `PriceTrendChartStyleConfiguration` (the `point`, its `index`, `isSelected`, the
  `fraction` and `barHeight` the chart measured, `barAreaHeight`, `labelReserve`, `valueReserve`, the
  formatted `priceText`, `showsValues`, `showsWeekday`, the `accent` and `selectionAccent` tokens,
  `cornerRadius` and `usesGradient`), `DefaultPriceTrendChartStyle` drawing the stock column, and
  `.priceTrendChartStyle(.default)` to restore the built-in path for a subtree. With no style set a
  chart renders its 1.12.0 columns unchanged.

  It exists because a day is more than a bar. A fare calendar marks the day it is showing inside its
  bar, greys a day it has no price for and puts a glyph there instead — drawing, not behaviour, and
  none of it reachable from a modifier.

  Unlike the other styles, the configuration is one *item*: the chart asks for a column at a time.

## [1.12.0] - 2026-09-23

### Added

- **`ToggleChromeStyle`** (`.toggleChromeStyle(_:)`) draws a `ThemeToggle`'s chrome — the track
  and the knob — while the switch keeps the flip, the slide animation, the loading, read-only
  and `.disabled(_:)` gates, and the accessibility value and traits. It follows ADR-0009 like
  the rest: the protocol, a `ToggleChromeStyleConfiguration` carrying what the switch resolved
  (`isOn`, `isEnabled`, `isPressed`, `isReadOnly`, `isLoading`, the `thumbContent(_:)` slot for
  the current state, the knob and track glyphs, `accent`, `controlSize`, the animation, and the
  `trackSize` / `knobSide` metrics), `DefaultToggleChromeStyle` drawing the stock look, and
  `.toggleChromeStyle(.default)` to restore the built-in path for a subtree. With no style set
  a switch renders its 1.11.0 body unchanged.

  It exists because `accent(_:)` only ever reached the *on* track. The off track is
  `bg-secondary` and the knob is `fg-secondary`; a brand whose tokens make those the wrong
  colours for a switch had no way to repaint them without redrawing the control.

  The style reaches every `ThemeToggle` in the subtree, including the switches inside
  `ToggleGroup`, `ControlRow` (`.control(.toggle)`) and `ListRow` (`.toggle`).

## [1.11.0] - 2026-09-23

### Added

Four style protocols, for the components a filter screen is built from. Each follows
ADR-0009: the protocol, a configuration carrying what the component resolved, a default style
drawing the stock look, and a `.…Style(_:)` modifier read from the environment. With no style
set every one of them renders its 1.10.0 body unchanged.

- **`AccordionStyle`** (`.accordionStyle(_:)`) draws an `Accordion` — the header (title,
  subtitle, icon, number, the `leading` and `trailing` slots) and the content under it. The
  configuration carries those parts, `isExpanded`, a `toggle` closure that opens and closes the
  row through the component's own binding, the axes (`indicator`, `titleSize`, `density`,
  `truncatesSubtitle`, `showsDivider`), the content ready to place, and `expansionValue` — the
  "Expanded" / "Collapsed" word for the style to announce on its header control. `Accordion`
  keeps the state, the binding and the animation. `AccordionGroup` draws its own rows, so a
  style reaches the `Accordion`s inside a group's content but not the group's rows.
- **`CheckboxChromeStyle`** (`.checkboxChromeStyle(_:)`) draws a `Checkbox`, as
  `RadioButtonChromeStyle` draws a radio: the box, the label and description (as plain text and
  as the `label { }` slot), `isChecked`, `isIndeterminate`, `isEnabled`, `isPressed`,
  `isReadOnly`, the `type`, `variant`, the token-bound `swatch`, `validation`, `accent`,
  `controlSize`, `customSize` (with the resolved `side`), `controlPlacement`, `alignment`,
  `lineThrough` and the animation. `Checkbox` keeps the toggle, the disabled and read-only
  gates, the accessibility and the validation messages under the chrome.
- **`SegmentedControlStyle`** (`.segmentedControlStyle(_:)`) draws the whole pill: the items
  (title, glyph name, custom content, enabled, tooltip), the selection, a `select(_:)` closure
  that keeps the component's gates, `size`, `shape`, `selectionStyle`, `fullWidth`,
  `showsDividers`, the resolved `tint`, `isEnabled`, the axis, and the namespace and id for a
  style's own sliding thumb. Not to be confused with `SegmentedTabBarChromeStyle`, which draws
  the underlined tab bar.
- **`RangeSliderStyle`** (`.rangeSliderStyle(_:)`) draws a `RangeSlider`'s track, the span
  between its thumbs and the thumbs themselves. The configuration carries the two values and
  the bounds, the `lowerFraction` / `upperFraction` the component measured (from the leading
  edge, over the length a thumb can travel — so a knob drawn at a fraction is where a touch at
  that value lands), the formatted end labels and marks, the `axis`, `accent`, `isEnabled`,
  `step`, which thumb is being dragged, the linked min/max inputs already wired, the thumb's
  size, and `offsetDirection` — the sign that carries the right-to-left mirroring, so a style
  never reads the layout direction. `RangeSlider` keeps the gestures, the stepping, the
  clamping, the ordered pair and the adjustable accessibility, wrapped around whatever the
  style drew.

### Changed

- **A segment of `SegmentedControl` now carries the `.isSelected` trait**, on both chrome
  paths: its segments were buttons but announced no selected state. No pixels move.

## [1.10.0] - 2026-09-22

### Added

- **`EmptyStateStyle`** (`.emptyStateStyle(_:)`) draws an `EmptyState` — the
  media / title / message / actions block a screen shows when it has nothing to
  list. The style draws the whole block: the media's shape and tint, the type of
  the title and message, the buttons and where they sit, the spacing between the
  parts and the width the block fills. The configuration carries the raw `title`
  and `message`, the `messageLinks` the caller attached and a `messageContent`
  view that carries them ready to paint and routes a tapped link to its handler,
  the `mediaKind` (`.symbol` / `.image` / `.animated`) to switch on beside a
  ready-made `media` view to place as-is, a `primaryAction` and a
  `secondaryAction` (each an `EmptyStateStyleAction`: its `title` and a `perform`
  closure running the caller's handler), the `actions` slot when the caller set
  one, and the icon axes the stock media keeps — `iconCircleSize`,
  `imageMaxHeight` and the `iconForeground` / `iconBackground` already resolved
  against the environment theme. `EmptyState` keeps the content model: the media
  variant and the stock view built from it, the link routing, and the rule that
  a custom `.actions { }` slot replaces the stock buttons.
  `DefaultEmptyStateStyle` (`.default`) draws the stock block. `ResultView`,
  which generalizes the same shape with its own slots, doesn't consult the style.

## [1.9.0] - 2026-09-22

### Added

- **`DialogStyle`** (`.dialogStyle(_:)`) draws the fixed-layout dialog card — the
  one `.dialog(isPresented:title:message:primaryTitle:…)` and
  `FeedbackPresenter.confirm(…)` present. The style draws the whole card: its
  surface, corner, padding, type, buttons, kind icon, close button, width, shadow
  and its margin from the screen's edges. The configuration carries the raw
  `title` and `message`, the `kind` whose icon the stock card shows, a
  `primaryAction` and an optional `secondaryAction` (each a `DialogStyleAction`:
  its `title`, the intent `color` the caller asked for, `isLoading` / `isDisabled`,
  and a `perform` closure with ThemeKit's loading and dismissal built in), the
  `onClose` handler when the dialog is closable, the `maxWidth` the caller sized
  (`width:` → `size:` → 320) and the `stockMargin` the stock card keeps (`lg`),
  for a style that wants the same clearance. ThemeKit keeps the presentation:
  the scrim, placement, transitions, swipe / scrim / VoiceOver-escape dismissal,
  the modal trait, the async primary's loading (the spinner flag, and the
  dismissal once the work ends) and dismissal on every action. `perform` does
  nothing while its action is loading or disabled, so a host button without a
  loading guard can't start the work twice. `DefaultDialogStyle` (`.default`)
  draws the stock card. The slotted forms — `.dialog(content:footer:)`,
  `.dialog(header:content:footer:)`, `.dialog(content:)` — and `AlertDialog` don't
  consult the style.

### Changed

- **The dialog card keeps its own margin.** `.dialog(isPresented:title:…)` and
  `confirm(…)` padded the card by `lg` from outside; the card now applies that
  margin itself, so a custom `DialogStyle` owns its margin and gets none from
  ThemeKit. With no style set, no pixels move.

## [1.8.1] - 2026-09-18

### Fixed

- **Toast text is readable on every brand's fill.** `AlertToast` painted its status
  variants with a solid status fill but took the text from the named
  `foreground.fg-secondary` token. That token is near-white in ThemeKit's own themes,
  so the pairing looked right here — but a brand whose export spells `fg-secondary`
  as a marketing color (an orange, say) got that color as text on a saturated blue or
  green fill. Fill and text now come from the same `SemanticColor`: the variant's
  `solid` and its auto-contrasting `onSolid`. Fills are unchanged; the text is
  computed from the fill, so it stays legible whatever the theme says. `.warning`'s
  hand-picked dark text and `.accent`'s existing auto-contrast behave as before.

## [1.8.0] - 2026-09-18

### Added

- **`ButtonDockChromeStyle`** (`.buttonDockChromeStyle(_:)`) draws the bar of a
  `.buttonDock { }`: the rule along its top edge, the surface, the corners, the
  padding around the content and any elevation. The configuration carries the
  dock's `content` unpainted (no stock padding, surface or divider around it),
  the environment `controlSize`, and `safeAreaBottomInset` — the bottom inset
  SwiftUI hands the bar, measured by ThemeKit so a style can pad for the home
  indicator (`max(spec, inset)`) without reading the geometry itself. ThemeKit
  keeps the pinning: the bottom `safeAreaInset` that holds the bar over the
  screen's content and takes its height out of the content's safe area.
- **`SheetHeaderStyle`** (`.sheetHeaderStyle(_:)`) draws a whole `SheetHeader`:
  where the back and close buttons sit, whether the title is centred or
  leading, the type and colour of the title and its description, and how the
  progress line is drawn. The configuration carries the raw `title`, the
  unpainted `content` (the title as a `Text`, carrying the heading semantics),
  the `subtitle`, a wired `backButton` and `closeButton` whose labels carry no
  font or colour of their own (your metrics on ThemeKit's buttons, with their
  VoiceOver labels and the chevron's RTL turn), the raw `onBack` / `onClose`
  for a style that draws its own, the `progress` fraction (already clamped to
  0…1), the `leading` and `trailing` slots, the `accent` and `showsDivider`
  axes, ThemeKit's own `backLabel` / `closeLabel` / `progressLabel` for a style
  that labels its own controls, and the environment `controlSize`.
  `SheetHeader` keeps the content model and the accessibility decisions — the
  heading rides `content` and the labels ride the wired buttons, so a style
  drawing its own controls labels them from the configuration. It is the outer of the two hooks: `BarStyle`
  still draws the surface, hairline and slot layout the *stock* header is built
  from, and `DefaultSheetHeaderStyle` routes back through it, so
  `.sheetHeaderStyle(.default)` under `.barStyle(.floating)` still floats. The
  component's `surface(_:)` / `showsDivider(_:)` overrides ride the public
  `\.barChromeOverrides` environment value on both paths, so a custom style can
  honour them too.
- **`bottomSheet(…, contentPadding:)`** and **`SheetPresenter.present(…, contentPadding:)`**
  — the inset around a sheet's content, for a sheet that brings its own padding
  (a header that runs edge to edge, a spec whose side and top insets differ).
  `nil` keeps the `md` on all four sides both entry points hardcoded before.
  Each is a second overload beside the 1.7.0 signature rather than one more
  defaulted parameter on it: inserting a parameter renames a function for the
  API digester, and this release is additive.

### Fixed

- **A `SheetHeader`'s title is its heading.** It carried no `.isHeader` trait,
  so VoiceOver read it as ordinary text and gave a sheet no heading to jump to.
  The title now carries the trait on both chrome paths (the subtitle stays its
  own element, so a style that draws it is not read twice). No pixels move.

## [1.7.0] - 2026-09-17

### Added

- **`TitleStyle`** (`.titleStyle(_:)`) draws a `Title`: the type style and colour
  of the eyebrow, title and subtitle, the gaps between them, the action link's
  type and where every part sits. The configuration carries the raw `text`,
  `eyebrow` (as written — the stock style is the one that uppercases it) and
  `subtitle`, the unpainted `content` (the title as a `Text`), the
  `leading` slot, the `actionTitle`, a ready-wired `action` whose label carries
  no font or colour of its own (your type on ThemeKit's button), the raw
  `onAction`, and the environment `controlSize`. `Title` keeps the content
  model, the wired button and the accessibility.
- **`Title.leading { }`** — a view before the title's text (a host glyph, a
  flag, an avatar). It inherits the surrounding font and foreground colour, and
  is decorative for VoiceOver.
- **`SegmentedTabBarChromeStyle`** (`.segmentedTabBarChromeStyle(_:)`) draws
  **one tab** of a `SegmentedTabBar`: its label's type and colour, the glyph,
  the caption and badge, padding, the selected fill and the selection
  indicator. The configuration carries the raw `title`, `caption` and `badge`,
  the `leading` slot (else the SF Symbol, pre-sized) with its `systemImage`
  name, the `trailingSystemImage`, the resolved `isSelected` / `isEnabled` /
  `isPressed`, the `tabStyle`, `size`, `controlSize`, `isScrollable` and
  `fillsWidth` axes (plus `isStretched`), the closable card tab's wired
  `closeButton` and its `onClose`, the resolved `animation`, and
  `indicatorNamespace` / `indicatorID` — pass those two to
  `matchedGeometryEffect(id:in:)` and your indicator slides from tab to tab.
  On this path the bar draws neither its underline nor its pill fill: the
  style owns the indicator. The bar keeps each tab's button and the selection
  it writes, the selected trait, the tab's VoiceOver label, the bar's
  identifier and value, scroll-to-selection, the content pane, and what sits
  around the tabs — the `.pill` track, the `.card` add button, `.dividers()`
  and `.baseline()`.
- **`TabItem.leading { }`** — a view before a tab's title, in place of the
  `systemImage` shorthand, in the tab's icon font.
- **`SegmentedTabBar.fillsWidth(_:)`** — on (the default) the tabs share the
  bar's width as they always have; off, they hug their content from the leading
  edge with no space between them, so a chrome style's own padding sets the gap.
- **`SegmentedTabBar.baseline(_:)`** — a hairline under the whole bar (Ant Tabs'
  nav line; off by default). It lies along the bottom edge behind the tabs, so
  the selected tab's indicator covers it, and it's a `DividerView`, so a
  `DividerStyle` paints it.

### Fixed

- **A `Title` is a heading, and reads as one element.** It carried no
  `.isHeader` trait, and VoiceOver read its eyebrow, title and subtitle as three
  separate items (the eyebrow spelled out in the capitals it's drawn with). The
  text column is now one heading element labelled with the eyebrow, the title
  and the subtitle in reading order, spoken as they were written; the action
  stays a button of its own. A custom `TitleStyle` reads the same way, whatever
  it draws. No pixels move.

## [1.6.0] - 2026-09-17

### Added

- **`TooltipStyle`** (`.tooltipStyle(_:)`) draws the bubble of all three
  `.tooltip(…)` forms: the surface, the text's type and colour, padding, corner
  and arrow. The configuration carries the raw `text` (empty for the rich form),
  the unpainted `content` (the rich slot or the plain text), the `edge`, `align`,
  `maxWidth`, `style` and `color` arguments (plus `tint`, the colour the stock
  bubble fills with), `arrowShape` already turned for the layout direction,
  `isMotionEnabled`, and a `dismiss` action for a close button the style draws.
  ThemeKit keeps the presentation, placement, fade, outside-tap dismissal, the
  self-managed form's VoiceOver hint and the arrow's RTL turn, and the style
  also reaches `InputLabel.infoTooltip(_:)`. Set it after the `.tooltip(…)` call
  or on an ancestor. The arrow is now public as `TooltipArrowShape(edge:)`, so a
  style can fill or stroke ThemeKit's own path; it never mirrors on its own, on
  any deployment target. With no style set, tooltips, popconfirms and popovers
  draw the same bubble as in 1.5.0.

### Fixed

- **A tooltip sits beside its anchor again.** Its placement guide was set on
  conditional content (`if isPresented` inside the overlay, a `switch` over the
  edge), which SwiftUI drops, so the bubble lined up with the anchor's own edge
  and covered it. The guides are now unconditional, on a stack that holds the
  bubble. Popconfirm and popover use the same pattern and are unchanged here.

## [1.5.0] - 2026-09-16

### Added

- **Consumer chrome styles — your design system's paint on ThemeKit components.**
  A host design system that wraps a ThemeKit component (its own view's `body` *is*
  the ThemeKit component) can now draw that component's chrome with its own
  tokens, text styles and icon font. ThemeKit keeps the behaviour, content model,
  slots, accessibility, RTL and state; a style protocol draws the rest. Ten
  components gain one, all with the same shape as `ChipStyle`: a
  `<Name>Configuration` with public read-only fields, a
  `makeBody(configuration:)` requirement, a `Sendable` `Default<Name>` /
  `.default` that draws the stock look, and a `View` modifier read from the
  environment.

  ```swift
  struct HostBadge: View {                      // the host's component
      let text: String
      var body: some View { Badge(text).badgeStyle(.info).leading { HostGlyph(.tag) } }
  }

  struct HostBadgeChrome: BadgeChromeStyle {
      func makeBody(configuration: BadgeChromeStyleConfiguration) -> some View {
          HostBadgeChromeBody(configuration: configuration)
      }
  }

  private struct HostBadgeChromeBody: View {
      let configuration: BadgeChromeStyleConfiguration
      @Environment(\.theme) private var theme
      var body: some View {
          HStack(spacing: Theme.SpacingKey.xs.value) {
              configuration.leading
              Text(configuration.text).textStyle(.labelSm700)
          }
          .foregroundStyle(theme.resolve(configuration.tone.semantic).onSolid)
          .padding(.horizontal, Theme.SpacingKey.sm.value)
          .background(theme.custom.color(.fareBadge) ?? theme.resolve(configuration.tone.semantic).solid,
                      in: RoundedRectangle(cornerRadius: Theme.RadiusRole.selector.value))
      }
  }

  RootView().badgeChromeStyle(HostBadgeChrome())   // every Badge below, ThemeKit's own included
  ```

  With no style set, every component renders exactly what it did in 1.4.0,
  except for the fixes listed under **Fixed** — every existing snapshot
  reference still passes. Setting `.default` explicitly draws the same look
  through the style, so a custom style can hand some cases back to it. The style
  also reaches the copies ThemeKit composes inside other components (dialog
  buttons, the price tags in cards, list separators, loading states), so one line
  at the root carries a host's brand everywhere. Configurations carry raw text
  and unpainted content, resolved state and already-resolved motion; styles
  resolve colours from `@Environment(\.theme)`, so per-subtree `.theme(_:)` and
  `theme.custom` tokens both apply. Where a 1.x enum already owns the
  `<Component>Style` name (`ThemeButtonStyle`, `BadgeStyle`, `CalloutStyle`,
  `RadioButtonStyle`) the protocol is a `…ChromeStyle`. See
  [ADR-0009](docs/ADR-0009-consumer-chrome-styles.md).

- **`ButtonChromeStyle`** (`.buttonChromeStyle(_:)`) draws `ThemeButton`'s
  padding, frame, fill, border, shape, foreground and focus ring around the
  arranged label. The configuration carries the label, the raw `title`, the live
  `isPressed`, `isEnabled`, `isLoading`, `isFocused`, `isIconOnly`,
  `isFullWidth`, the variant, color, shape, size and density, and
  `isMotionEnabled`. The button keeps the tap guard while loading, haptics, focus
  and its VoiceOver label, value and identifier. The label carries no font of its
  own on this path, so a `.textStyle(_:)` in the style re-fonts the title; the
  `icon(leading:trailing:)` glyphs arrive pre-sized, so a host hands in its own
  glyphs through `.prefix { }` / `.suffix { }` / `.label { }`. Preset buttons
  (`PrimaryButton` and friends) don't use `ThemeButton` and keep their look.

- **`ThemeButton` slots and spacing.** `.label { }` replaces only the title text —
  prefix, suffix and the inline spinner keep their places, and the title stays the
  VoiceOver label. `.loadingIndicator { }` replaces the loading spinner, both
  where it replaces the label and beside it (`spinnerPlacement(_:)`). `.spacing(_:)`
  sets the gap between the row's items as a `Theme.SpacingKey` (default `.xs`).
  (`.indicator { }` on a button is still the corner overlay
  `View.indicator(_:content:)`.)

  ```swift
  ThemeButton("Pay 42.00") { pay() }
      .label { Text("Pay \(Text("42.00").bold())") }
      .loadingIndicator { Spinner().style(.dots) }
      .spacing(.sm)
  ```

- **`BadgeChromeStyle`** (`.badgeChromeStyle(_:)`) draws `Badge`'s type, icon
  sizes, padding, height, fill, border, corner and lift. The configuration hands
  over the raw text, the leading/trailing content (and the SF Symbol names behind
  it), the tone, variant, size, shape, semantic gradient, highlight, and the
  enabled and pressed state. The badge keeps its action button and press
  feedback; without an action, the styled badge reads as one VoiceOver element.
  `BadgeStyle.semantic` is now public, so a style paints with the tone's
  `SemanticColor` ladder.

- **`Badge.leading { }` / `.trailing { }`** — any view before or after the text (a
  host glyph, a dot, a count). A slot replaces that side's `icon(_:)` /
  `trailingIcon(_:)` shorthand and inherits the badge's foreground.

- **`CountBadge` and `CountBadgeStyle`.** The count bubble is now a public view you
  can place anywhere: `CountBadge(5)` (locale-formatted), `CountBadge("+1")`, or
  `CountBadge { Image(systemName: "checkmark") }`, with `.accent(_:)`,
  `.overflowCount(_:)`, `.showsZero(_:)` and `.halo(_:)`. `View.countBadge(_:)` is
  now built on it, so `.countBadgeStyle(_:)` restyles those overlays too. The
  configuration carries the content (`.text` or `.glyph`), the raw count, the
  accent, the halo flag, the enabled state and the environment's control size.

- **`IconTileStyle`** (`.iconTileStyle(_:)`) draws `IconTile`'s glyph size and
  colour, tile size, fill and outline. `IconTile(glyph:)` puts any view in the tile
  (an icon-font glyph, an asset image), and `.tileShape(_:)` picks `.rounded` or
  `.circle` (`IconTileShape`). The configuration carries both the requested size and
  the size the stock chrome draws — the 24 pt floor now applies only to the stock
  chrome, so a style may honour smaller tiles.

- **`PriceTagStyle`** (`.priceTagStyle(_:)`) lays out and paints `PriceTag`: the
  price, state word, struck original, prefix, unit, discount badge and slots, each
  as raw text with the component's rules already applied. The tag keeps the
  content model, the discount maths and one VoiceOver element with its spoken
  label. The configuration also carries the enabled state, and
  `configuration.spacing(_:)` scales a style's gaps with the component density.
  `animatesValue` arrives resolved against Reduce Motion only — as in 1.4.0, it
  doesn't follow `microAnimations(_:)`; a later minor release will gate it on
  that switch too.

- **Host-formatted prices.** `PriceTag(verbatim:)` shows a price exactly as given
  (no formatting, no discount maths); `.original(verbatim:)` and
  `.discountBadge(_: String?)` take the struck price and the offer as host text.
  The numeric and verbatim forms replace each other — the last call wins.
  `.leading { }` adds a slot before the price, and `.prefix(_:)` accepts `nil` to
  remove the prefix. VoiceOver reads a verbatim original as "original price …",
  a new localization key (`original price %@`) for apps that override ThemeKit's
  strings.

  ```swift
  PriceTag(verbatim: "EUR 1.299")
      .original(verbatim: "EUR 1.899")
      .discountBadge("-15%")
  ```

- **`RadioButtonChromeStyle`** (`.radioButtonChromeStyle(_:)`) draws
  `RadioButton`'s indicator, label and description and how they sit together. The
  configuration carries the plain label, the `.label { }` slot, the description,
  selection, enabled, live pressed and read-only state, the type, radio style,
  validation kind, accent, control size, placement, alignment, gap and the
  resolved selection animation. The radio keeps select-vs-toggle, read-only, the
  disabled gate, its accessibility and the validation messages. Under a custom
  style, `RadioGroup` renders each option as a full `RadioButton` row the style
  draws (read by VoiceOver like a built-in row: label and selected trait), and
  the style draws the disabled look. Setting `.default` explicitly restores the
  built-in path; a custom style that hands a radio to `.default` keeps the
  built-in press dim and disabled fade.

- **`RadioButton.description(_:)`** — supporting text under the label, drawn with
  `HelperText` and read by VoiceOver as the control's hint (`Checkbox` parity).

- **`SkeletonStyle`** (`.skeletonStyle(_:)`) paints loading placeholders —
  `Skeleton`, `.skeleton(_:)`, `SkeletonGroup` and the loading states of `Card`,
  `ListView`, `Stat`, `Avatar`, `RemoteImage` and `AnimatedImage`. The
  configuration carries the shape, the variant, the highlight tint and
  `isAnimated` (already `false` for `.none`, `microAnimations(false)` and Reduce
  Motion). ThemeKit rebuilds the style's view when motion inputs change, so a style
  can start its loop in `onAppear`. `SkeletonShape.anyShape` is now public — the
  exact outline the stock fill uses.

- **`DividerStyle`** (`.dividerStyle(_:)`) paints `DividerView` — line colour,
  thickness, dash pattern and the title's type — and the separators ThemeKit
  components draw with it. The configuration carries the raw title, the stock
  title view, the axis, the dashed flag, the size tier and the title alignment. A
  bare divider stays hidden from VoiceOver and a titled one reads its title once,
  however the style draws it.

- **`CalloutChromeStyle`** (`.calloutChromeStyle(_:)`) draws `Callout`'s row
  layout, type, colour, icon, padding and surface. The configuration carries the
  raw text and links, the unpainted content with links already routed (also as an
  `AttributedString`, so a style can repaint the link runs), the leading
  indicator (and its SF Symbol name), the trailing slot, the wired action and
  dismiss buttons with their raw inputs, the tone, surface, alignment, width,
  status label and enabled state. `.default` draws linked text through
  `InlineText`, as the stock callout does, so an `InlineTextStyle` reaches it.

- **`Callout.alignment(_:)`, `.fullWidth(_:)` and `.statusLabel(_:)`.** Align the
  icon, text and accessories (`.firstTextBaseline` by default; `.center` for a
  larger icon), stretch the callout to the offered width, and name the leading
  indicator for VoiceOver — including a custom `leading { }` view.

- **`InlineTextStyle`** (`.inlineTextStyle(_:)`) paints `InlineText` and the linked
  text ThemeKit composes (helper text, labels, validation messages, banners,
  callouts, toasts). The configuration carries the raw text and links, the
  unpainted content, an `AttributedString` whose link runs still route taps, the
  slots, the type style, base colour and link colour the stock look uses, and the
  enabled state.
  `InlineText.leading { }` / `.trailing { }` add a glyph or badge on the text's
  first baseline.

- `ChipStyleConfiguration.title` — a `Chip`'s title as plain text, for a style that
  composes its own label.

### Fixed

- **`Skeleton` honours `microAnimations`.** The shimmer and pulse checked only
  Reduce Motion, so `.microAnimations(false)` left placeholders moving. A loop that
  started in `onAppear` also kept running (or never started) when the variant or
  the motion settings changed later; the placeholder now restarts from its first
  frame when they change.
- **A `ChipStyle` can set the title's font.** `Chip` applied its title text style
  to the title itself, so a style's `.font(_:)` / `.textStyle(_:)` never won. Now
  a font the style sets around its content reaches the title (and any slot
  without a font of its own); with none, the title keeps the chip's text style.
  The built-in styles set no font, so plain chips — slots included — look
  exactly as before. (A style that sets exactly the font already around the chip
  counts as setting none.)
- **`Theme.ResolvedTextStyle` has a public initializer**, so an app can build its
  own text styles and register them with `registerCustomTokens(_:)`.
- **A `Callout`'s linked text keeps the tone colour.** With `.links(_:)`, the
  non-link text fell back to the secondary text colour instead of the variant's
  accent. The neutral tone looks the same as before.
- **`DividerView`'s dashed line mirrors under RTL**, so the dash pattern starts at
  the leading edge. Solid lines are unchanged.

## [1.4.0] - 2026-09-11

### Added

- **Consumer-defined tokens (`custom.` namespace).** A host app's design system
  almost always carries tokens ThemeKit has no key for — a campaign badge fill, a
  bespoke card corner. Those can't join the generated key enums (which stay
  brand-agnostic), so a theme JSON may now declare them under the reserved
  `Theme.customTokenPrefix` namespace and read them back through `theme.custom`.

  ```json
  { "name": "custom.fare-badge", "hex": "ff5722" }
  ```
  ```swift
  extension Theme.CustomToken { static let fareBadge: Self = "fare-badge" }
  theme.custom.color(.fareBadge) ?? theme.background(.bgHero)
  ```

  `Theme.CustomToken` is a `RawRepresentable` / `ExpressibleByStringLiteral` name
  holding the *bare* token, so call sites keep dot-syntax and autocomplete instead
  of repeating string literals. `theme.custom` also enumerates what the active
  theme declares (`custom.colors`, `.radii`, `.spacings`, `.textStyles`,
  `.shadows`) — assert against it at launch or in CI rather than discovering a
  typo as a silently rendered fallback. A consumer text style now anchors to the
  Dynamic Type band its point size implies, so it scales like a built-in style of
  the same size instead of defaulting to `.body`. In DEBUG, a theme token that
  matches no key and isn't in the namespace is logged rather than silently dropped.

  Each accessor prepends the prefix itself, so a *lookup* can only land in the
  consumer's namespace — the generated keys and the `package`-level component
  tokens behind `spacing(token:)` are unreachable through these accessors. (The
  theme file itself remains an open *write* surface, as it always has been: a
  theme may still name an internal token such as `card-padding` directly.)
  Purely additive — existing themes and the typed accessors are untouched, and an
  undefined token returns `nil` so the caller picks its own fallback.

- **Host-owned tokens that survive a theme change — `registerCustomTokens(_:)`.**
  Declaring `custom.` tokens in a theme file binds them to that theme: every
  `apply(_:)`, `ThemePreset.apply()` or CSS swap regenerates the token set and drops
  them. A registered `Theme.CustomTokenSet` is re-applied after every theme
  application instead, so the app's own tokens outlive the theme the user picks.

  ```swift
  extension Theme.CustomToken { static let fareBadge: Self = "fare-badge" }

  Theme.shared.registerCustomTokens(.init(
      colors:     [.fareBadge: Color(hex: "ff5722")],
      darkColors: [.fareBadge: Color(hex: "c63f14")]
  ))
  ```

  A theme file's tokens belong to the theme and change with it; a registered token
  belongs to the app and doesn't — so where both name the same token, the registered
  value wins. `darkColors` gives a registered color its dark variant, re-picked on
  every scheme change. This makes the namespace reachable from every entry point:
  `apply(ThemeConfig)`, `ThemePreset.apply()`, `setTheme(css:)`, `loadTheme(named:)`
  and `setTheme(jsonData:)`. Tokens declared in a theme file still reach the theme
  through `setTheme(jsonData:dark:)` and CSS; the config path regenerates from scalars.

- **Consumer tokens from CSS.** A CSS theme may declare them too, under
  `--custom-color-*`, `--custom-radius-*` and `--custom-spacing-*`:

  ```css
  :root { --custom-color-fare-badge: #ff5722; --custom-radius-card-hero: 1.25rem; }
  .dark { --custom-color-fare-badge: #c63f14; }
  ```

  The kind sits in the var name rather than being inferred from the value, so a
  radius can't be mistaken for a spacing. A dark block restates only what differs —
  the rest inherits from `:root`, like the radius roles and the component spacings.
  `tools/import_css_theme.py` mirrors this and the golden parity tests cover the
  namespace. ThemeKit's CSS surface carries no typography or shadows, so neither does
  its consumer side; use a theme JSON or `registerCustomTokens(_:)` for those.

- `ThemeGenerator` now **appends** override keys the generated set doesn't contain,
  for colors and radius. Previously only spacing did, so a demand-minted color or
  radius token was silently dropped while the equivalent spacing token worked.

### Fixed

- **`setColorScheme(dark:)` no longer discards a theme loaded from data.**
  `setTheme(jsonData:)` never set `baseThemeName` or `isDark`, so a later scheme
  switch fell through to `loadTheme(named:)` with a stale name — silently replacing
  the consumer's theme with ThemeKit's bundled one, or tripping `assertionFailure`
  when the name matched no bundled file. The JSON is now retained (`currentJSON`),
  `baseThemeName` reports ``Theme/dataThemeName``, and a scheme switch re-applies it,
  re-picking the dark side of any registered tokens. `setTheme(jsonData:dark:)` takes
  the scheme when the payload is the dark variant.

- `Theme.ResolvedTextStyle` and `Theme.ResolvedShadowLayer` are now `Equatable` and
  `Sendable`.

## [1.3.0] - 2026-07-21

### ⚠️ Migration required — observation pattern change (iOS 15.6 floor, ADR-0007)

ThemeKit is migrating its deployment floor from iOS 17 to **iOS 15.6** (macOS stays 14).
The iOS-17-only Observation framework does not back-deploy, so the observation spine moved
from `@Observable` to `ObservableObject`/`@Published`. Two consumer-visible changes, both
mechanical:

1. **Compile-time (one line per site):** reading a presenter through the object-form
   environment no longer compiles. Replace `@Environment(Type.self)` with
   `@EnvironmentObject`:

   | Before (compile error now) | After |
   |---|---|
   | `@Environment(SheetPresenter.self) var sheet: SheetPresenter` | `@EnvironmentObject var sheet: SheetPresenter` |
   | `@Environment(DrawerPresenter.self) var drawer: DrawerPresenter` | `@EnvironmentObject var drawer: DrawerPresenter` |
   | `@Environment(FeedbackPresenter.self) var feedback: FeedbackPresenter` | `@EnvironmentObject var feedback: FeedbackPresenter` |

   The hosts (`.sheetHost()`, `.drawerHost()`, `.feedbackHost()`) now inject via
   `.environmentObject(_:)` — no change needed there.

2. **SILENT runtime change — check every owned instance:** a consumer holding one of
   these objects in `@State` **still compiles but stops updating views**. Replace
   `@State` with `@StateObject` wherever you own a `SheetPresenter`, `DrawerPresenter`,
   `FeedbackPresenter`, `TourController`, `UploadController`, or `FormValidator`:

   ```swift
   // BEFORE — compiles after the update, but the tour/form UI silently stops reacting:
   @State private var tour = TourController()
   @State private var form = FormValidator<Field>([.email: [.required(), .email()]])
   // AFTER:
   @StateObject private var tour = TourController()
   @StateObject private var form = FormValidator<Field>([.email: [.required(), .email()]])
   ```

   Grep your codebase for `@State` next to these six types — it is the sharpest edge of
   this release because nothing flags it at compile time.

   Unchanged: `@Environment(\.theme)` / `@ThemeContext`, `.themeKit()`,
   `.theme(_:)` per-subtree overrides, `.themeKitLocalized()`, and every component API.
   Injecting a theme object-form (`.environment(Theme.shared)`) must become keypath-form
   (`.environment(\.theme, Theme.shared)` — or just use `.theme(_:)` / `.themeKit()`).

### Changed
- **`FlowLayout` is a measured view, not a `Layout`** (ADR-0007 §D2/§D4, plan §3a —
  the `Layout` protocol is iOS 16). Every documented call shape still compiles
  unchanged: `FlowLayout(spacing:lineSpacing:alignment:) { … }` and the
  `layoutDirection:` overload now take the trailing closure as a `@ViewBuilder` init
  parameter instead of `Layout.callAsFunction`. **Breaking only if** you used
  `FlowLayout` *as a `Layout` value* — e.g. `AnyLayout(FlowLayout())` or calling
  `sizeThatFits`/`placeSubviews` directly — which was never a documented pattern;
  wrap content directly instead. Behavior note: the flow now spans the proposed
  width instead of hugging its rows (row `alignment` still positions rows within
  that span), and `Masonry`/`Flex` (internal layouts) follow the same measured
  technique. Recorded in `.api-breakage-allowlist.txt`.
- **Core observation spine → `ObservableObject`** (`Theme`, `ThemeKitStrings.Revision`,
  the five presenters, `FormValidator`) per ADR-0007 §D3 — the `.id(revision)` rebuild
  contract, per-subtree `.theme(_:)` first-paint, and the live language switch are
  unchanged (covered by the existing theme-swap / two-brand / language-switch tests).
- **`ColorContrast` sRGB components** now resolve through the platform bridge
  (`UIColor`/`NSColor`) instead of iOS-17 `Color.resolve(in:)` — identical output for
  token colors (pinned by `ContentContrastTests`).
- **`ThemeKitStrings`** internal lock moved off `OSAllocatedUnfairLock` (iOS 16+) to an
  `NSLock`-backed equivalent; locale language/direction parsing moved off the iOS-16
  `Locale.Language` API — same behavior on all supported OS versions.
- **Minimum deployment target lowered: iOS 17 → iOS 15.6** (macOS stays 14). Additive for
  existing 17+ consumers — the support matrix only widens. **Exception:** the optional
  **`ThemeKitCalendar` add-on requires iOS 17+** (its `Almanac` / `HorizonCalendar` dependency
  declares an iOS-17 floor, and SwiftPM cannot elevate one target's platform above the package
  floor) — do not enable the `Calendar` trait if you deploy below iOS 17; the dependency-free
  core and every other add-on/edition support 15.6.
- **Charts (`BarChart` / `LineChart` / `AreaChart` / `DonutChart`) reimplemented on `Canvas` /
  `Path`** (the `Charts` framework is iOS 16+). Public inits, modifiers and `ChartModels` types
  are unchanged; **render-visible** — the four charts are re-drawn (new snapshot baselines
  committed; review before release). Further single-path reimplementations behind unchanged
  public APIs: `GaugeView` (native `Gauge` → token-fed ring/bar), `BoardingPass` detail (`Grid`
  → paired rows), `ViewThatFits` → an `AdaptiveFit` helper, custom `Layout` (`FlowLayout` above,
  `Masonry` / `Flex`) → measured layouts, `LocationCard` map, `KanbanBoard` drag-drop, and the
  ticket-notch / seatback shapes → arc geometry. New Core `Shape` polyfills `ThemeAnyShape` /
  `ThemeUnevenRoundedRect`. Pure-polish iOS-16/17 API gracefully degrades (each with a named,
  directly-tested legacy branch): sheet `presentationDetents` / background / corner, `ShareLink`
  (UIKit share-sheet fallback), `.symbolEffect`, scroll-target snapping, `.onKeyPress`.
- **Incidental API-surface removal:** dropping `import Charts` removes Swift Charts' own `Array`
  conformances (`ScaleDomain` / `ScaleRange` / `PositionScaleRange`) from ThemeKit's re-exported
  surface — never ThemeKit-declared, no consumer-facing loss (allowlisted).

## [1.2.0] - 2026-07-20

### Removed (BREAKING)
- **`ComponentDefaults` is now accent-only — its dead `radius` and `elevation` fields were removed.** No component ever consumed `componentDefaults.radius` / `.elevation` (only `.accent` is live), so `.componentDefaults(radius:elevation:accent:)` is now `.componentDefaults(accent:)` and `ComponentDefaults.init` / the struct's stored properties drop `radius`/`elevation`. **Migration:** drop the `radius:` / `elevation:` arguments (they were no-ops); for a subtree radius use `.dialogCornerRadius(_:)` (dialogs) or the per-component `.radius(_:)` modifier (Card).
- **The flight / booking component family moved out of the neutral `ThemeKit` catalog into the `ThemeKitTravel` edition** — ~21 components (`FlightCard`, `FlightListItem`(+`Style`), `FlightResultRow`, `FlightTicketCard`, `FareSummary`, `FareFamilyCard`, `SeatMap`(+`SeatMapModels`), `SeatCell`, `SeatLegend`, `BoardingPass`, `FlightRoute`, `LayoverRow`, `FlightStatusBadge`, `DatePriceStrip`, `TripTypeToggle`, `RecentSearchRow`, `PassengerRow`, `FilterBar`, `StickyBookingBar`, `AncillaryCard`) plus the `FlightLeg`/`FlightFare`/`FareLine`/`FlightStatus` models. **Migration:** add `import ThemeKitTravel` alongside `import ThemeKit` wherever you use these types — no code changes otherwise (same names, same APIs). *(`FareFeatureRow` and its `FareFeature`/`FareFeatureStatus` models stay **neutral** — they back both fare perks and non-flight amenity lists like `RoomCard`; `TicketStub` and `Steps` also stay neutral.)*

### Changed (public style system)
- **The card- and bar-style delegation machinery is now public** so edition (and consumer) components can re-skin through it: `AnyCardStyle`, `CardStyleConfiguration.init`, `\.cardStyle`; `AnyBarStyle`, `BarStyleConfiguration.init`, `BarChromeOverrides`, `\.barChromeOverrides`, `\.barStyle`; and the `SlotContent` slot wrapper. Additive — the previously-internal types simply became `public`.

### Added
- **`View.dialogCornerRadius(_: Theme.RadiusRole)` modifier** (+ the `\.dialogCornerRadius` environment value) — sets the corner-radius role for every `.dialog(…)` and `AlertDialog` card in a subtree; the modifier-based twin of `Card.radius(_:)`. Defaults to `.box`; pass `.field` / `.selector` for tighter chrome. Additive (`diagnose-api-breaking-changes` clean).
- **`MediaScrim.onContent` / `.onContentSecondary`** on-media foreground contrast colors (the sanctioned no-raw-`Color` exemption), plus **token-bound `Checkbox.customInner(_: SemanticColor)` and `SeatMap.tierColors(_: [SeatTier: SemanticColor])` modifier overloads** (the raw-`Color` forms are `@available(*, deprecated…)` deprecated-forward). Clears body-level raw whites from ImageCollage / VideoPlayerView / ScrubGallery / on-image PageHeader / LoyaltyCard; specular highlights (TiltCard / BorderBeam / MeterStyle) moved to named in-view constants. Audit P0.3 · [ADR-0002](docs/ADR-0002-on-media-and-specular-color.md) · **API-safe** (`diagnose-api-breaking-changes` clean). Note: a shorthand `.tierColors([.x: .purple])` literal now resolves to `SemanticColor.purple` (theme token) rather than `Color.purple` (systemPurple) — source-compatible, slight pixel shift; pass a `Color` explicitly to keep the old hue.
- **`FormatDefaults` environment + `.formatDefaults(currencyCode:)` modifier** (neutral `ThemeKit`) — sets a subtree-wide default ISO-4217 currency for every price-bearing component, so the currency is provided once at the root instead of per call site.
- **`SemanticColor` now conforms to `Sendable`**, and **`CardBrand` now conforms to `Sendable, CaseIterable, Codable`** — additive conformances (no signature change) so `Sendable` value types (e.g. edition environment defaults) can carry a `SemanticColor`, and `CardBrand`-bearing models can be `Codable`.

### Changed
- **Dialog & AlertDialog cards now take their corner radius from the `radius-box` role (16) instead of a hardcoded 32 / 24.** Every `.dialog(…)` and `AlertDialog` card is now `.box`-rounded, resolved through the active theme — so themed dialogs converge on their own `radius-box` (e.g. Ocean's 48). **Source-compatible** but **render-visible**: corners tighten. To keep the old 32pt, set `radius-box: 32` in your theme; use `.dialogCornerRadius(.field/.selector)` for tighter per-subtree chrome.
- **Price components now resolve their currency from the environment** instead of a hardcoded `"TRY"`/`"USD"` default. The resolution chain is: explicit `currencyCode:` argument › `.formatDefaults(currencyCode:)` › the environment `\.locale`'s currency › `"USD"` terminal fallback. **Source-compatible** (existing signatures unchanged; added omitted-argument overloads), but **render-visible**: a call site that omitted `currencyCode:` and relied on silently getting `TRY`/`USD` will now show the environment-resolved currency. Pin it explicitly with `.formatDefaults(currencyCode: "TRY")` at your root, or pass an explicit code per call. Affects ~23 components (PriceTag, FareSummary, FlightCard, RoomCard, DestinationCard, InstallmentPicker, …).
- **`ThemeKitTravel`** library product — the opt-in flight/booking **domain edition** (composition over forking: it wraps the neutral `ThemeKit` catalog rather than re-implementing it). This first drop is the packaging foundation — the SPM target/product plus the edition's own String Catalog (`String(themeKitTravel:)`); the booking-flow components land in follow-ups. **No package trait and no re-export** (mirroring `ThemeKitCalendar`): add `ThemeKitTravel` to a target and write `import ThemeKitTravel` alongside `import ThemeKit` to opt in — a consumer who doesn't compiles nothing from it and downloads the same package. Part of the [#229](https://github.com/isamercan/ThemeKit/issues/229) modular direction (ADR: `THEMEKITTRAVEL_ARCHITECTURE.md`).

### Fixed
- **Audit polish (API-safe, 1.x)** — `FlowLayout` now mirrors under RTL (via an **additive** `layoutDirection` init overload — the original init is preserved, so no API break) and its 5 call sites pass the ambient direction, completing the RTL story; added `.axis(_:)` copy-on-write modifiers to `ButtonGroup`/`Join` (the `axis:` init arg is kept for compatibility); locale-formatted the remaining device-locale numerics (QuantityStepper value, SheetHeader progress percent, Chips/ListRow star ratings) and localized `DestinationCard`'s favourite toggle. No public signature removed or changed (`diagnose-api-breaking-changes` clean).
- **Dark-mode preview coverage — Atoms + Molecules + Organisms** (audit P2, preview-only) — ~44 atom, ~86 molecule and ~63 organism `#Preview`s adopt the `PreviewMatrix` helper, so each now renders its states across **light + dark** columns (previously only a handful had any dark case). No component or API change. The three-layer sweep is complete (support files + native-.sheet BottomSheet excluded, with reasons).
- **Right-to-left (RTL) layout correctness** (audit P1, API-safe) — components that use absolute geometry now mirror under `layoutDirection == .rightToLeft`: Slider / RangeSlider (thumb, fill, drag-math), Timeline / Steps (rail & connector offsets), PagingCarousel & Diff (paging/divider + drag), Masonry / Flex (`layoutDirection` threaded into the custom `Layout`), Tooltip (arrow `.flipsForRightToLeftLayoutDirection` + offset), Transfer (`chevron.forward/backward`), LoyaltyCard (`Canvas` fill), RollingNumber (digit row pinned LTR so numbers never reverse), Indicator (corner nudge). Adds VoiceOver `accessibilityAdjustableAction`s to Diff, PagingCarousel and Splitter, and an RTL `#Preview` to each changed component. (Known follow-up: the shared public `FlowLayout` still needs `layoutDirection` threaded through its API.)
- **Accessibility, localization & locale formatting across ~50 components** (audit P1, API-safe) — icon-only controls now carry `accessibilityLabel`s (state-aware for togglers; decorative glyphs `accessibilityHidden`); interactive rows expose `.isButton`/`.isSelected`; user-facing + a11y strings are wrapped in `String(themeKit:)`; price/number/percent components format through the captured `@Environment(\.locale)`. Also fixes a real `LocalizedStringKey`→consumer-main-bundle mis-resolution in `GuestSelector`/`FlightRoute`/`FlightCard` (stop/summary text now resolves against the package catalog) and a Turkish brand leak in a `SheetHeader` preview. No signature changes.
- **Brand-neutrality & i18n leaks in the neutral catalog** — removed the last hardcoded `"TRY"` currency defaults (now `"USD"`, with the `.formatDefaults` / `\.locale` env chain still resolving omitted call sites), plus the `"etstur"` brand name and Turkish-language strings (`"/ ay"`, `"Türkiye"`, `"Esenboğa Havalimanı"`, `"İstanbul"`, …) from public-API defaults, previews and doc comments. **Source-compatible** — no signature changes; `swift package diagnose-api-breaking-changes` reports clean. Rationale and full component audit in `THEMEKIT_COMPONENT_AUDIT.md`; design decisions in `docs/ADR-0001` / `docs/ADR-0002`.

## [1.1.0] - 2026-07-10

**New `ThemeKitCore` product — the token-only theme layer.** The theme engine,
design tokens, and `@Environment(\.theme)` now ship as a standalone
`ThemeKitCore` library you can adopt on its own, without the 204-component
catalog. The full `ThemeKit` product depends on it and `@_exported import`s it,
so **existing `import ThemeKit` code is unchanged** — `Theme`, `SemanticColor`,
`Theme.SpacingKey` and friends still resolve exactly as before.

First step of the modularization from the architecture review
([#229](https://github.com/isamercan/ThemeKit/issues/229)): a narrow, value-based
core for apps that only want theming, with the opinionated domain organisms to
move into later editions.

### Added
- **`ThemeKitCore`** library product — `Theme`, tokens (`SemanticColor`, `Theme.SpacingKey`, `Theme.RadiusRole`, typography), `@Environment(\.theme)`, `.themeKit()`, presets, and the theme generator, with **zero components and zero third-party dependencies**. Adopt with `import ThemeKitCore`.

### Changed
- **`ThemeKit` now re-exports `ThemeKitCore`** (`@_exported import`), so a plain `import ThemeKit` surfaces every token and theme symbol unchanged — no source changes for existing consumers.
- The theme engine, `Localizable.xcstrings`, and the theme JSON now live in the `ThemeKitCore` target's resource bundle.

### Migration (only if affected)
- Fully-qualified references to engine symbols — e.g. `ThemeKit.Theme`, `ThemeKit.SemanticColor` — must drop the qualifier or use `ThemeKitCore.Theme`. Unqualified use (`Theme(…)`, `SemanticColor.primary`, `.textStyle(…)`) is unaffected.

## [1.0.0] - 2026-07-09

**The 1.0 stability milestone.** ThemeKit reaches **204 components** (50 atoms ·
81 molecules · 73 organisms) with a dependency-free core, a full accessibility
pass, and a stable public API. This is the first release under strict
[Semantic Versioning](https://semver.org/) — from here, breaking changes bump the
**major**. Shipping a real `1.0.0` tag also fixes Xcode's "Up to Next Major"
resolution, which previously could not settle on a pre-1.0 version
([#223](https://github.com/isamercan/ThemeKit/issues/223)).

### Added
- **HeroUI Native parity — four waves of new and upgraded components:**
  - **Wave 1 — form fields** ([#220](https://github.com/isamercan/ThemeKit/pull/220)): TextInput, SearchBar, OTPInput, InputLabel.
  - **Wave 2 — selection & controls** ([#221](https://github.com/isamercan/ThemeKit/pull/221)): Dropdown, Select, Tag, sliders and related controls.
  - **Wave 3 — overlay & feedback** ([#222](https://github.com/isamercan/ThemeKit/pull/222)): Dialog, BottomSheet, popovers, toasts.
  - **Wave 4 — navigation & display** ([#225](https://github.com/isamercan/ThemeKit/pull/225)): Tabs, Accordion, Card, Avatar and more.
  - Plus the initial **HeroUI Native audit** — 6 new components and a gap-analysis document ([#216](https://github.com/isamercan/ThemeKit/pull/216)).
- **Component gallery** now flags freshly shipped components with a **"New"** badge and adds a dedicated Showcase pod ([#226](https://github.com/isamercan/ThemeKit/pull/226)).

### Accessibility
- Two audit rounds added accessibility labels to icon-only controls and corrected sort / disclosure / selected traits across the library ([#218](https://github.com/isamercan/ThemeKit/pull/218), [#219](https://github.com/isamercan/ThemeKit/pull/219)).

### Changed
- **The optional add-ons are now behind opt-in [SwiftPM package traits](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0450-swiftpm-package-traits.md)**, so the core is dependency-free at *resolution* time, not just link time. A plain `.package(url: "…ThemeKit.git")` now resolves **zero** third-party packages — Lottie, Almanac and HorizonCalendar are no longer fetched unless you ask for them ([#224](https://github.com/isamercan/ThemeKit/issues/224)).
  - Enable an add-on's dependency with the matching trait: `traits: ["Lottie"]` and/or `traits: ["Calendar"]` on the package dependency (or the **Traits** checkboxes in Xcode).
  - Add-on sources are `#if canImport(…)` guarded, so with a trait off the module compiles to an empty module rather than failing to build.

### Breaking
- **Consumers already using `ThemeKitLottie` or `ThemeKitCalendar` must enable the corresponding trait** (`Lottie` / `Calendar`) — otherwise the add-on module resolves empty and its symbols disappear. The core `ThemeKit` product is unaffected. Traits require **Swift 6.1+** tooling on the consuming side.

## [0.19.0] - 2026-07-09

The **Ant Design overview parity** release: swept ant.design/components against the
library and built every genuine gap, plus a wave of Ant-parity upgrades to existing
components. All additive and backward-compatible.

### Added
- **New Ant-parity components:**
  - **Watermark** — a `.watermark(_:)` modifier tiling a faint, rotated label across a view (Canvas-drawn, theme-tinted).
  - **Flex** — a flexbox container with main-axis `justify` (start / center / end / space-between / -around / -evenly) and cross-axis `align`, via a custom `Layout`. **Space** stays the simpler even-gap primitive.
  - **AnchorNav** — a scroll-spy link rail with a moving hero indicator (Ant `Anchor`; renamed to avoid SwiftUI's `Anchor<Value>`).
  - **Splitter** — two panes with a draggable, clamped divider.
  - **Affix** — pins content to the top/bottom of a scroll container once it passes an offset (`.target(_:)` for a named container).
  - **Cascader** — pick a value from a multi-level option tree, one column per level.
  - **Transfer** — move items between a source and a target list via checkboxes + arrows.
  - **Mentions** — a multi-line input where typing `@` opens a filterable suggestion list.
  - **Masonry** — a Pinterest-style grid; items flow into the shortest column (custom `Layout`).
  - **TreeView** — a standalone hierarchical tree with expand/collapse + optional cascade checkboxes (Ant `Tree`; reuses `TreeNode`).
  - **ColumnsGrid** — an equal-column grid with a token gutter, fixed or responsive-adaptive (Ant `Grid`).
  - **Space** — even spacing between inline/stacked children (direction / size / align / wrap).
- **PageHeader** rewritten as a style-driven organism with 13 style variants, plus a reusable **SearchSummary** molecule.
- **CheckableTag** — Ant's checkable tag (toggles a bound `Bool`).

### Changed
- **SegmentedControl** — `.selectionStyle(.tinted)` (soft joined toggle) + `.dividers()` + `.tinted(_ color:)` base color; fuller Ant Segmented parity.
- **Tag** — `.color(_ SemanticColor)` for the broader palette, `.bordered()`, and the new `CheckableTag`.
- **ResultView** — `.icon { }` / `.content { }` / `.extra { }` slots + `.subtitle(_)` (Ant Result parity).
- **BorderBeam** — `outset` + `reverse` (Ant BorderBeam parity).
- **FilterBar** — Ant "Filter Section" chip + leading styles; native icon+label collapse on scroll.
- **DatePriceStrip** — `.strip()` horizontal timeline; **RecentSearchRow** — `.pill()` mini-search-bar variant.
- Docs refreshed to **185 components**; README hero banner + GitHub Pages regenerated, with usage snippets for the new components.

## [0.18.2] - 2026-07-08

### Fixed
- **FlightListItem `.tray`** container now matches the Figma spec: a tinted
  card-surface behind the white card (was a near-white neutral that blended in)
  and the correct concentric radii — 24pt outer tray, 20pt inner card.
  - The tinted surface is **derived, not a new global token**: white blended
    halfway with the theme's tinted page surface (`bgElevatorPrimary`) via the
    new `Color.blended(with:by:)` helper, so it re-skins under ocean/sunset/dark.
    An explicit `.surface(_:)` still overrides it.
- **FlightListItem.surface(_:)** is now optional per style: `surfaceKey` defaults
  to `nil` and each style resolves its own natural surface
  (`configuration.surface(default:)`) — cards use base-100, `.tray` its tint.

### Added
- `Color.blended(with:by:)` — sRGB blend of two colors (0…1), for deriving
  intermediate surfaces from existing theme tokens without adding new ones.

## [0.18.1] - 2026-07-08

### Fixed
- **FlightListItem `.tray`** now matches the Figma spec pixel-for-pixel. Two
  flexibility upgrades on the underlying atoms/molecules made it possible
  without bespoke drawing:
  - `FlightRoute.track(.inline)` — the design-system track: full-width
    hairlines flanking the duration, stops label beneath in tertiary,
    outer-aligned 16pt time columns (stock `.path` look unchanged; time
    strings now honor the environment locale).
  - `PriceTag.originalBelow()` — stacks the struck compare-at price below the
    amount (the spec's vertical price block).

## [0.18.0] - 2026-07-08

### Added
- **FlightListItem `.tray` style** — implemented from the design-system Figma
  spec: a white flight card nested on a soft tray surface, with the actions on
  the tray (details text-link · per-person price with compare-at strikethrough ·
  circular go button). Composed entirely from library atoms/molecules
  (`FlightRoute`, `PriceTag`, `TextLink`, `ThemeButton`, `DividerView`, `Icon`,
  `Badge`). New supporting data on the component: `baggage(_:checked:)` and
  `onDetails(_:perform:)` (available to every style via the configuration).

## [0.17.0] - 2026-07-08

### Added
- **FlightListItem** (organism) — a style-driven flight search-result list item.
  The component owns the typed data (legs, fares, price, deal signals, schedule);
  the entire layout is delegated to a new **`FlightListItemStyle`** protocol —
  the most data-rich style hook in the library. Eight built-in styles cover the
  industry's list-item archetypes (researched across Skyscanner, Google Flights,
  Kayak, Hopper, Delta/THY, Kiwi, Expedia):
  `.compact`, `.timeline` (default), `.fareBoard`, `.deal`, `.ticket`,
  `.journey` (expandable, `expanded(_:)`-drivable), `.slices`, `.timetable`.
  Plus a **FlightFare** model for fare-family shopping and modifiers for
  deal signals (`deal(_:tone:)`, `trend(_:)`), schedules (`departures(_:note:)`)
  and slices (`sliceLabels(_:)`).

## [0.16.0] - 2026-07-07

### Changed — flexibility wave 6: naming sweep, raw-type cleanup, grade-1 floor lift

Closes the flexibility programme (see `docs/flexibility-faz3-report.md`).

- **`accent(_:)` is the one colour verb.** New `accent(SemanticColor?)` on Icon,
  InlineText, RollingNumber, ProgressBar (fill), Avatar/AvatarGroup, CalendarView,
  ScoreBadge, ShareButton, FareFeatureRow, TextRotate, SortTab, Counter,
  Breadcrumbs, ThemeController, ListSectionHeader, FloatingActionButton,
  SmartSuggestion, CalendarView. Raw-`Color` colour modifiers (`color`, `fillColor`,
  `ringColor`, `badgeColor`, `colors`, `tint`, `selectionColor`) are deprecated —
  still functional. Badge deliberately keeps `badgeStyle` as its semantic gate.
- **Geometry tokens:** `cornerRadius(RadiusRole)` / `spacing(SpacingKey)` /
  `peek(SpacingKey)` overloads on AnimatedImage, RemoteImage, ImageCollage,
  FilterBar, PagingCarousel, PriceTrendChart; raw CGFloat knobs stay (documented).
- **Aliases:** `Chip.expands` / `Coupon.block` deprecated-renamed to `fullWidth`.
- **Grade-1 floor lift:** Breadcrumbs, FilterGroup, ScoreBadge, TextRotate,
  FareFeatureRow, ShareButton, CalendarView, ThemeController, ThemePicker, SortTab,
  Counter (new `CounterSize`), ListSectionHeader (+`trailing{}` slot) all gain
  copy-on-write modifier layers. HeroSurface evaluated — Hero's `background{}`
  builder already covers it.
- **Housekeeping:** Carousel/VideoPlayerView modifiers normalised onto the standard
  `copy(_:)` helper.

## [0.15.0] - 2026-07-07

### Added — flexibility wave 5: presenter content slots + container state slots

- **`ToastStyle`** (new protocol; `.default` / `.capsule`): `AlertToast` bridges via
  `isDefault` — `feedbackHost` toasts inherit the hook. `.toast(isPresented:
  autoDismiss:content:)` presents fully custom toasts through the same
  presentation modifier.
- **Presenters:** `Dialog` gains a free-form card overload; `Feedback` gains
  `toast{}` / `notify{}` builder overloads; `Tour` gains `tourHost(stepCard:)`
  with a public `TourStepContext` (step/index/count + next/prev/skip).
  `BottomSheet` / `Drawer` were already ViewBuilder-slotted. CardStyle adoption
  deliberately skipped for floating presenter chrome (documented in-file).
- **Containers:** `ListView` and `DataTable` gain `.empty{}` / `.loadingView{}`
  (DataTable also `.header{}` / `.footer{}` outside the column strip); `Gallery`
  gains `.empty{}`.
- **`CardStack`** gets its modifier layer: `.maxVisible`, token-typed
  `.peekOffset`, `.rotation` (fanned-deck scatter). No swipe axis — the deck has
  no gesture behaviour to bind; empty-deck negative padding clamped.

## [0.14.0] - 2026-07-07

### Changed — flexibility wave 4: chip, bar and meter families bridge into their archetype styles

- **Chips (`ChipStyle`):** `ImageChip` / `CompactChip` / `ChoseChip` / `FilterChip` /
  `MapPriceMarker` keep their non-capsule chroma pixel-identical while the default
  style is ambient (`AnyChipStyle.isDefault` bridge) and hand content to
  `makeBody` when a custom `.chipStyle(_:)` is set. `ChipGroup` unchanged.
- **Bars (`BarStyle`):** `Footer` delegates fully; `PageHeader`, `NavigationBar`
  and `StickyBookingBar` bridge (legacy chrome — chrome-less / capsule + shadow /
  overlay hairline — cannot be expressed by `DefaultBarStyle`, so it stays
  byte-identical until a custom style is set). `NavigationBar` gains a per-item
  `.item{}` builder; `BarChromeOverrides` gains a `showsShadow` channel.
- **Meters (`MeterStyle`):** `RadialProgress` adopts via a new built-in
  `RadialMeterStyle` (`.radial`; ring geometry extracted verbatim, dashboard/size/
  lineWidth as style parameters) and hands over fully to custom `.meterStyle`.
  `Steps` gains a per-step `.marker{}` builder (percent ring + a11y preserved).
  `GaugeView` documented exception (native `Gauge`).
- **Katman-2 exceptions (evaluated, untouched):** `FilterBar`, `SortSummaryBar`
  (no bar chrome — bare rows), `Sidebar` (vertical rail), `SegmentedTabBar`,
  `SegmentedControl`, `TripTypeToggle` (track+selection control chroma);
  `Badge`/`Tag` family stays Katman-2 — their variant system is the style axis,
  they carry no selection state.

## [0.13.0] - 2026-07-07

### Changed — flexibility wave 3: the form family routes its chrome through `FieldStyle`

15 field components now delegate their box chrome (fill, border, corner) to the
environment `FieldStyle`; `.fieldStyle(_:)` re-skins the whole form without forking:

- **Select family:** `Select` folds into FieldStyle when no custom `SelectStyle` is
  injected (legacy path byte-identical otherwise); `SelectStyle`, its built-ins and
  `.selectStyle(_:)` are **deprecated** but functional. `SelectBox`, `MultiSelect`,
  `TreeSelect` delegate their trigger chrome (open → `isFocused`).
- **Date/number:** `DateField`, `TimeField` (open popover → `isFocused`),
  `InputNumber`, `FieldButton` (field-look shell; fill normalises to `bgWhite`).
- **Specialised:** `OTPInput` (per-digit cells; active cell = `isFocused`, warnings
  now tint the border), `PaymentCardField` (real per-row focus — focused rows show
  the hero border), `FileInput`, `ColorField`, `MultiLineTextInput`.
- **Search:** `SearchBar` (fill normalises `bgElevatorPrimary` → `bgWhite`, gains a
  focus border), `Autocomplete`; `SearchField` keeps its five legacy chrome modifiers
  as a byte-identical override path and defers to FieldStyle only when none is set.
- **Exceptions:** `GuestSelector` (no field box), `CurrencyPicker` (inherits via
  `SearchBar`).

**Behaviour notes:** disabled fields now uniformly use the muted `bgSecondaryLight`
fill; error/warning beats the open/focus border and thickens to 1.5pt; corner radii
move to the `.field` role token (same fallback size in bundled themes). Demo
showcase gained a "Form family" section.

## [0.12.0] - 2026-07-07

### Changed — flexibility wave 2: the card family routes its shells through `CardStyle`

16 card components now delegate their outer shell (surface fill, corner clipping,
border, shadow) to the environment `CardStyle` — `surface()/cornerRadius()/elevation()`
feed the `CardStyleConfiguration`, and `.cardStyle(_:)` can swap in a completely
different shell without forking:

- **Flight:** `FlightCard`, `FlightResultRow`.
- **Media:** `RoomCard`, `DestinationCard` (+`.overlay{}`), `LocationCard`
  (+`.media{}` replacing the map region, +`.overlay{}`), `AncillaryCard`.
- **Content:** `ReviewCard`, `NotificationCard` (+`.leading{}`), `PriceAlertCard`,
  `BlogCard` (opt-in shell via `surface/cornerRadius/elevation`, +`.overlay{}`).
- **Selectable:** `FareFamilyCard`, `RadioCard`, `CheckboxCard`, `DatePriceCard`,
  `RoomCard`/`AncillaryCard` — selection now flows through
  `CardStyleConfiguration.isSelected` (selected borders normalise to the style's
  1.5pt `borderHero` `strokeBorder`).
- **Partial/exceptions (documented in-file):** `LoyaltyCard` (gradient front is the
  component's identity; flat back face delegated), `MapCallout` (pointer triangle and
  accent border stay component-drawn), `TicketStub`, `Coupon`, `FlightTicketCard`,
  `BoardingPass` (notched/dashed ticket shells cannot be expressed as a flat surface),
  `RatingSummary` (no shell), `KeyValueTable` (bordered shell delegated, +`surface(_:)`).

**Behaviour notes:** hairline borders follow `Card` semantics (drawn at `.none`
elevation; shadowed shells drop it), `stroke` → `strokeBorder` sub-pixel
normalisation, and selected borders use the `borderHero` token instead of per-card
accent strokes. Demo showcase gained a "Card family" section — one custom style
reskinning several different cards.

## [0.11.0] - 2026-07-07

### Added — flexibility wave 1: archetype style protocols + 6 pilots

First wave of the slot/config/style architecture (see `docs/flexibility-audit-faz1.md`).
Four new archetype style protocols, each mirroring the `CardStyle` idiom
(Configuration + `AnyX` erasure + environment key + `.xStyle(_:)` + `where Self ==`
statics), with the default style extracted pixel-identical from the pilot component:

- **`ListRowStyle`** (`.default` / `.inset`) — pilot `ListRow`, which also gains
  `.leading{}` / `.trailing{}` ViewBuilder slots (the `ListRowTrailing` enum stays).
- **`FieldStyle`** (`.default` / `.underlined`) — pilot `TextInput`, which gains
  `.leading{}` / `.trailing{}` slots; all 21 existing modifiers unchanged.
- **`ChipStyle`** (`.tonal` / `.solid`) — pilot `Chip`; the `ChipSelectionStyle`
  enum shorthand now routes through the same `makeBody` gate as environment styles.
  `Chip.interactive(_:)` deprecated in favour of `.disabled(_:)` (still works).
- **`BarStyle`** (`.default` / `.floating`) — pilot `SheetHeader`, which gains
  `.leading{}`; `surface()`/`showsDivider()` keep working via internal overrides.
- **`MeterStyle`** (`.linear` / `.striped`) — pilot `ProgressBar`; data (fraction,
  fill, track) stays in the component, geometry moves to the style; `steps` is now
  a configuration field handled by the style.
- **`CardStyleConfiguration`** additively gains `isSelected` / `isPressed` /
  `surfaceKey` / `radius`; `DefaultCardStyle` reads surface+radius from it and draws
  a hero border when selected. Pilot `HotelResultCard` routes its shell through
  `.cardStyle` and gains `.media{}` / `.overlay{}` slots.

**Behaviour notes:** defaults are pixel-identical except (1) `HotelResultCard` at
`.soft`/`.elevated` now follows `Card`'s border semantics (shadow only; hairline at
`.none`), and (2) an `exists(false)`+selected `Chip`'s border drops to the disabled
palette (no callers).

**Demo** — new "Flexibility Showcase" gallery page: every pilot shown three ways
(default / slots filled / re-skinned via a custom style defined in the demo target —
the fork-free proof).

## [0.10.0] - 2026-07-07

### Fixed — audit sprint 1: P0 cleanup (all additive, no call-site breaks)

Closes the P0 findings of the non-daisyUI component audit (travel suite, media atoms,
app-shell organisms, form extras).

**Dead API wired**
- `MapCallout.accent(_:)` now tints the border + CTA chevron; `RecentSearchRow.accent(_:)`
  now brand-tints the leading icon tile. (Both stored the value but never read it.)

**Token overloads for raw-`Color` APIs** (originals kept)
- `PriceHistogram.accent(SemanticColor)`, `AmenityGrid.tint(SemanticColor)`,
  `EmptyState.iconForeground(Theme.ForegroundColorKey)` / `.iconBackground(Theme.BackgroundColorKey)` —
  demos no longer unwrap `Theme.shared` by hand.

**Accessibility**
- `NavigationBar` — items take an optional `label`, expose it (or the symbol's base name)
  to VoiceOver, and report `.isSelected`.
- `RollingNumber` — reads the value instead of the 0-9 digit skeleton.
- `ProgressIndicator` — one element: label "Progress", value "N of M" (localized).
- `Steps` — one element per step (title + description, state as value, button trait when
  tappable, `.isSelected` on the active step).
- Chips — `ImageChip`/`CompactChip`/`ChoseChip` now expose button + selected traits
  (they were plain tap gestures); `Chip` reports `.isSelected`; `FilterChip`'s close
  button is labelled "Remove".
- `PriceAlertCard` — the container `.combine` no longer flattens the live Toggle; the
  Toggle is the card's single, fully-labelled VoiceOver element.

**Correctness**
- `GaugeView` — value is clamped into `range`, and the readout is the position within
  the range (no more "7 200%" on non-0…1 ranges).
- `VideoPlayerView` — full macOS parity: the stateful inline player (autoplay, loop,
  mute, progress, overlays, active-gating) now runs on both platforms; only the AVKit
  host view is platform-conditional (`AVPlayerView` on macOS).
- `Steps.small()` — no longer a no-op; compact titles on both axes (and the horizontal
  default title style is now `labelBase600`, matching the vertical axis).

**Localization** — 4 new step-state accessibility keys (en + tr).

### Changed — base-100 component surfaces (daisyUI colour-model alignment)

Card-like components now default to the page's blank surface token **`bgWhite`**
(daisyUI `base-100`) instead of the elevation tint `bgElevatorPrimary`; the tint is
reserved for secondary/nested surfaces (table header strips, zebra rows, selector
fills, device chrome).

- Default flipped on the 11 components that already had `.surface(_:)`:
  `PaymentCardField`, `AgentPriceRow`, `AncillaryCard`, `BoardingPass`,
  `FlightTicketCard`, `HotelResultCard`, `MapCallout`, `PriceAlertCard`, `RoomCard`,
  `StickyBookingBar`, `TicketStub`.
- 11 components with a hardcoded surface gained `.surface(_:)` (default `bgWhite`):
  `ReviewCard`, `FlightCard`, `FlightResultRow`, `LoyaltyCard`, `LocationCard`,
  `DestinationCard`, `FareFamilyCard`, `SheetHeader`, `Footer`, `FilterList`,
  `RecentSearchRow` (bordered variant).
- `Card` (via `DefaultCardStyle`) and `DataTable` rows were already base-100; DataTable's
  header strip + zebra stripes keep the tint deliberately.
- **Migration:** this is a visual default change — `.surface(.bgElevatorPrimary)`
  restores the previous look per component. Snapshots need re-recording.

## [0.9.0] - 2026-07-07

### Added — daisyUI parity sweep (9 new components, 12 upgraded)

Closes the audit against daisyUI's component catalog (61 components, 8 categories).

**New components**
- `Aura` (atom) — breathing glow halo; standalone blob or `.aura(_:radius:intensity:)` modifier.
- `TiltCard` (atom) — touch-adapted hover-3D card; `.tilt3D(maxAngle:shine:radius:)` drag tilt with spring-back and optional specular shine.
- `CodeBlock` (atom) — terminal-style code mockup; `CodeLine` prefixes, per-line semantic highlights, `.copyable()`.
- `ScrubGallery` (molecule) — touch-adapted hover gallery; finger-scrub flips pages, RTL-aware, segment indicator.
- `Dropdown` (molecule) — token-bound anchored action menu; `DropdownItem` roles (incl. `.destructive`), `.divider`, `.edge(_:)` placement, outside-tap dismiss.
- `BrowserFrame` / `WindowFrame` / `PhoneFrame` (organisms) — daisyUI Mockup category: browser chrome, OS window chrome, phone bezel (`.notch(.island/.notch/.none)`) around any content.
- Declarative validation for `TextInput` — `.validate([.required(), .email()], on: .live/.editingEnd/.submit)` + `.onValidation`; rides the existing `ValidationRule` engine and `infoMessages` styling ("reward early, punish late").

**Upgraded (all additive, defaults unchanged)**
- `Spinner` — `SpinnerStyle`: `.ring/.dots/.bars/.ball/.infinity` + `.accent(SemanticColor)` (daisyUI Loading parity).
- `Kbd` — `KbdSize` `.xs/.sm/.md/.lg`.
- `ChatBubble`, `RadialProgress`, `TextLink`, `Checkbox`, `RadioButton`, `ThemeToggle` — `.accent(SemanticColor)` with auto-contrasting foregrounds.
- `Tooltip` — `color: SemanticColor?` tint on both overloads.
- `MultiLineTextInput` — `.size(TextInputSize)` height presets + `.countStyle(_:)` counter parity with TextInput.
- `SegmentedTabBar` — `.pill` style (daisyUI tabs-box): sliding filled pill via `matchedGeometryEffect`.

**Demo** — 9 new gallery entries; 11 usage cards refreshed with the new axes.
**Localization** — 5 new accessibility keys (en + tr).

## [0.8.0] - 2026-07-04

### Changed — travel component flexibility pass (14 components, no breaking changes)

A UX-audited upgrade of the 0.7.0 travel suite (vs. HIG, Dynamic Type & SwiftUI-animation
best practices). Everything is **additive** — existing initialisers and modifiers are
unchanged, so no call site needs migrating.

**Foundation**
- `ComponentDensity` environment (`.componentDensity(.compact/.regular/.spacious)`) — one
  axis tightens/relaxes a whole subtree's spacing.

**Cross-cutting**
- Fixed-height controls now use `scaledControlHeight` / Dynamic-Type clamps (never clip).
- `SeatMap` seats are **44pt** (the HIG minimum touch target), up from 34.
- Reduce-Motion-aware animation throughout (numeric-text prices, spring selections, timer pulse).
- `.redacted(.placeholder)` skeleton loading honoured across the cards.

**Per component**
- `PriceTag` — value semantics (`.free`/`.soldOut`/`.from`), `.animatesValue`, trailing slot.
- `PointsBadge` — scaled height + icon, `.animatesValue`, trailing slot.
- `CountdownTimer` — formats (`.boxed`/`.inline`/`.text`), `.urgentBelow()` escalation + last-10s pulse, `.onExpired` slot.
- `GuestSelector` — `.maxTotal` cabin-capacity cap, `.onChange`.
- `AmenityGrid` — `.limit` progressive disclosure, `.highlighted`.
- `PriceHistogram` — live range readout + `.resultCount`, bound labels, animated bars.
- `InstallmentSelector` — `.recommended` badge, `.surcharge` (interest), spring selection.
- `CurrencyPicker` — `.searchable`, derived country flags, `.recents` section.
- `FlightCard` — custom `.footer` slot, `.favorite($)`, `.scarcity`, `.fareBrand`.
- `FareSummary` — per-line `.info` + `.onInfo`, `.footer` slot, animated total.
- `ReviewCard` — `.stars`, expandable text, tappable photos (`.onPhotoTap`), `.actions` slot.
- `LoyaltyCard` — `.logo` slot, animated points balance.
- `SeatMap` — column/row rulers (`.showsLabels`), new `SeatLegend` (`.legend`).
- `LocationCard` — `.pois` extra pins, `.directions` (opens Apple Maps) / `.onDirections`.

### Added — new atoms & completed deferrals

New CoreImage atoms (still **zero dependencies**):
- `QRCode` — scannable QR (`CIQRCodeGenerator`).
- `Barcode` — Code 128 (`CICode128BarcodeGenerator`) with an optional caption.

Previously-deferred features, now shipped (all additive):
- `LoyaltyCard` — `.flippable()` to a back face with `.membership(.qr / .barcode)`.
- `FlightCard` — `FlightLeg` + `FlightCard(legs:)` multi-leg itineraries (outbound + return,
  per-leg airline & layover); the single-leg path is unchanged.
- `SeatMap` — `.passengers([Passenger], assignment:)` seat-to-traveller assignment (initials +
  active-passenger tabs, `selection` kept in sync) and `.zoomable()` pinch-zoom.
- `LocationCard` — `.snapshot()` renders a static `MKMapSnapshotter` image (cheap in long lists).

Still zero new dependencies; ThemeKit + Demo build clean.

## [0.7.0] - 2026-07-03

### Added — travel component suite (14 components)

Domain components for flight / hotel / car booking, all **token-bound** and
**modifier-based** per the R1–R7 contract (init carries content/bindings; every
appearance axis is a chainable modifier). Registered in the Demo gallery; strings
default to English.

**Atoms**
- `PriceTag` — currency + struck-through original + per-unit suffix + auto discount badge.
- `PointsBadge` — loyalty points/miles pill (earn / redeem / balance).
- `CountdownTimer` — live HH:MM:SS boxes (`TimelineView`), `.urgent` palette, `onFinish`.

**Molecules**
- `GuestSelector` — rooms & guests (adults/children/infants) from `QuantityStepper`, with a `GuestSelection` summary.
- `AmenityGrid` — icon+label amenities, token-tinted, configurable columns.
- `PriceHistogram` — price-distribution bars over a `RangeSlider` (in-range = accent).
- `InstallmentSelector` — instalment plans (per-month + total), interest-free tag (TR taksit).
- `CurrencyPicker` — symbol/code/name rows with a ticked selection; ships `Currency.common`.

**Organisms**
- `FlightCard` — airline · times + airport codes · flight-path line (duration/stops) · price + Select.
- `FareSummary` — itemised fare lines (item/discount/total); total is a hero `PriceTag`.
- `ReviewCard` — single review: `Avatar` + author + date + `ScoreBadge` + text + photo strip.
- `LoyaltyCard` — tier · member · points on a brand gradient + progress to the next tier.
- `SeatMap` — cabin seat grid with aisles, occupied/premium states, multi-select + `maxSelection`.
- `LocationCard` — MapKit map preview + pin + address/distance (lat/lon convenience init).

All reuse existing atoms where natural (PriceTag, Badge, ScoreBadge, Avatar, RangeSlider,
QuantityStepper). MapKit is a system framework, so `LocationCard` stays in the zero-dependency core.

## [0.6.0] - 2026-07-03

### Added — `ThemeKitCalendar`: a token-bound date-range calendar (opt-in add-on)

A new opt-in product wraps [Almanac](https://github.com/isamercan/Almanac) (a SwiftUI
date-range calendar on HorizonCalendar) and drives its colours from ThemeKit tokens —
so the calendar re-skins with the active preset and per-subtree `.theme(_:)` injection,
like every other component.

- **`DateRangePicker`** — a `View` wrapping Almanac's range picker with `.range` /
  `.hotel` / `.rentACar` framing; reads `@Environment(\.theme)` and applies the
  token-derived style automatically. Named to avoid `Foundation.Calendar` and echo
  SwiftUI's `DatePicker`.
- **The bridge** — `CalendarTheme(themeKit:)` / `CalendarStyle.themeKit(_:)` map Almanac's
  ten semantic colour slots to ThemeKit tokens (`ink→text(.textPrimary)`,
  `surface→background(.bgElevatorPrimary)`, `inBetweenFill→palette(.primary100)`, …).
  `.themeKitCalendarStyle(_:)` applies it to any Almanac calendar view.
- **Zero-dep core preserved** — Almanac is a **conditional, iOS-only** dependency of the
  `ThemeKitCalendar` target (`.when(platforms: [.iOS])`); the sources are `#if os(iOS)`
  guarded, so the core stays dependency-free and the package still builds on macOS.
- Adds `Tests/ThemeKitCalendarTests` (iOS lane); `@_exported import Almanac` so one
  `import ThemeKitCalendar` is enough.

## [0.5.0] - 2026-07-02

The modifier refactor (R1–R7) completes: a full-library sweep converts the **58
remaining components** so every public component now follows the same contract —
`init` carries only content, bindings, required data, and primary callbacks;
every appearance/state axis is a chainable, order-free modifier routed through a
single copy-on-write helper. Old inits are removed (clean break, pre-1.0), each
recorded in `.api-breakage-allowlist.txt`.

### ⚠️ Breaking
- **Button family** (`PrimaryButton`/`SecondaryButton`/`OutlineButton`/`GhostButton`,
  9→2 params ×2 inits; `LinkButton` 4→2): `size:`→`.size(_:)`, `block:`→`.fullWidth(_:)`,
  `helperText:`→`.helperText(_:)`, `textStyle:`→`.titleTextStyle(_:)`,
  `confirmsSuccess:`→`.confirmsSuccess(_:)`, `accessibilityID:`→`.a11yID(_:)`,
  `isLoading: Binding<Bool>`→`.loading(_ on: Bool = true)` (the binding was only read).
- **`TextInput` flat init removed** (26 params → `TextInput(_ label:text:)`); the
  `TextInputModel`-based init remains the supported second entry point. New modifiers:
  `.placeholder .icon(leading:trailing:) .addons(before:after:) .secure .clearable
  .maxLength(_:hardLimit:) .showsCount(_:style:) .size .formatter .helperText .errorText
  .warningText .infoMessages .externalFocus .keyboard(_:contentType:submit:capitalization:)
  .autocorrectionDisabled .onCommit` (renamed from `onSubmit:` — avoids native `.onSubmit`).
- **Select family**: `Select` (11→4 ×2), `SelectBox`, `MultiSelect`, `Autocomplete` (×2),
  `SearchBar` (8→1/2 — callbacks moved to `.onSearch/.onSelect/.onCommit`, chrome to
  `.placeholder/.suggestions/.recent(_:onClear:)`).
- **Groups & form controls**: `CheckboxGroup` (`.selectAll/.infoMessages/.optionEnabled`),
  `RadioGroup`, `RadioButtonGroup` (`.groupStyle/.fullWidth/.optionEnabled`), `ToggleGroup`
  (`.optionDescription`), `Checkbox`/`RadioButton` (`.infoMessages`), `ColorField`
  (`.supportsOpacity`), `Fieldset` (`.helper`), `Slider`/`RangeSlider`/`QuantityStepper`
  (`step:`→`.step(_:)`).
- **Chips**: `ChoseChip` (title now positional-first), `CompactChip`, `FilterChip`
  (`.shape/.closable`), `ChipGroup` (`selectionStyle:`→`.chipStyle(_:)`).
- **Organisms**: `Card` (9→3: `.subtitle/.elevation/.contentPadding/.extraAction/.loading`),
  `ListView`, `DataTable`, `NotificationCard` (`type:`→`.variant(_:)`), `ResultView`
  (`.primaryAction/.secondaryAction`), `Hero` (`.subtitle/.cta/.dark`), `BlogCard`,
  `MenuCard`, `PageHeader`, `Gallery`, `PagingCarousel`, `RatingSummary`
  (`.reviews(count:onTap:)`), `RadioCard`/`CheckboxCard` (`.description`), `KeyValueTable`,
  `Diff` (`aspectRatio:`→`.aspect(_:)` — avoids native `.aspectRatio`), `UploadList`,
  `Accordion` (`leadingSystemImage:`→`.icon(_:)`), `AccordionGroup` (`.mode`).
- **Atoms**: `Title`, `InlineText` (`style:`→`.inlineStyle(_:)`), `Icon`
  (`.size/.color` — ~94 call sites migrated), `Spinner`, `Skeleton`
  (`.size(width:height:)`), `ProgressBar` (`.showsPercentage/.status`), `Rating`
  (`.layout/.countLabel`), `Ribbon` (`.color`), `AvatarGroup`
  (`.size/.maxVisible/.fillColor`), `AnimatedImage`, `TextLink` (`.underline`).
- **ThemeKitLottie**: `LottieEmptyState` (inits keyed on the media source, EmptyState-style;
  `.loop/.animationHeight/.message/.primaryAction`), `LottieIllustration` (`.loop`).

All call sites in the library, Demo app, gallery usage snippets, tests, screenshot/GIF
generators, and DocC samples migrated in the same change; defaults are preserved, so
rendering is unchanged.

## [0.4.0] - 2026-06-30

The modifier-based component refactor (COMPONENT_REFACTOR_RULES R1–R7): bloated
inits collapse to `content + action`; every appearance/state axis becomes a
chainable, order-free modifier from a shared vocabulary. Rolling out
component-by-component.

### Added
- **`TimeField`** — a dedicated time-of-day field: 12/24-hour `hourCycle`,
  `minuteInterval` snapping, optional `range`, clearable, leading icon, validation
  messages. The time-first companion to `DateField` (which also does time via
  `.components(.time)`).
- **`Sidebar`** — a token-bound vertical navigation organism: titled sections,
  per-item SF Symbol + badge, accent-tinted selection, and `header`/`footer`
  slots. Complements the bottom `NavigationBar` for macOS / iPad / regular-width
  layouts.

### ⚠️ Breaking
- **`InfoBanner` init reduced to `InfoBanner(_:title:links:)`.** The `message`
  content, the optional `title`, and the inline-`links` data stay in init; the 6
  appearance/state/callback parameters moved to modifiers: `type:`→`.variant(_:)`,
  `showIcon:`→`.showsIcon(_ on: Bool = true)`, `banner:`→`.fullWidth(_ on: Bool = true)`,
  the `actionTitle:`/`onAction:` pair→`.action(_:onAction:)`, `onDismiss:`→`.onDismiss(_:)`.
  Migration:
  `InfoBanner("Saved", type: .success, banner: true, onDismiss: { … })`
  → `InfoBanner("Saved").variant(.success).fullWidth().onDismiss { … }`.
- **`ThemeToggle` init reduced to `ThemeToggle(isOn:)`.** Only the `isOn` binding
  stays in init; the 3 appearance/state parameters moved to modifiers:
  `isLoading:`→`.loading(_ on: Bool = true)`, and the paired
  `onSystemImage:`/`offSystemImage:` knob glyphs→`.symbols(on:off:)`. Migration:
  `ThemeToggle(isOn: $on, isLoading: true, onSystemImage: "checkmark", offSystemImage: "xmark")`
  → `ThemeToggle(isOn: $on).loading().symbols(on: "checkmark", off: "xmark")`.
- **`SegmentedControl` init reduced to `SegmentedControl(_:selection:)`.** Both
  overloads (`[SegmentItem]` and `[String]`) keep only their items data + the
  `selection` binding; the 2 appearance parameters moved to modifiers:
  `block:`→`.fullWidth(_ on: Bool = true)` (default `true`, preserving the old
  default), `size:`→`.size(_:)`. The per-item `SegmentItem.isEnabled` remains
  item data. Migration:
  `SegmentedControl(items, selection: $i, block: false, size: .large)`
  → `SegmentedControl(items, selection: $i).fullWidth(false).size(.large)`.
- **`Coupon` init reduced to `Coupon(code:label:onCopy:)`.** The code, the label
  copy and the `onCopy` callback stay in init; the 1 appearance parameter moved to
  a modifier: `style:`→`.couponStyle(_:)` (renamed to avoid the generic `style`
  clash + match `BadgeStyle`). Migration:
  `Coupon(code: "UXMUQ", style: .filled, onCopy: { … })`
  → `Coupon(code: "UXMUQ", onCopy: { … }).couponStyle(.filled)`.
- **`ImageChip` (the `Chips` family chip) init reduced to
  `ImageChip(isSelected:url:)`.** The `isSelected` binding and the `url` data stay
  in init; `size:`→`.size(_:)`. The component-level `isEnabled:` parameter is
  **removed (R3)** in favor of native `@Environment(\.isEnabled)` + `.disabled(_:)`.
  Migration:
  `ImageChip(isSelected: $on, url: u, size: .large, isEnabled: ok)`
  → `ImageChip(isSelected: $on, url: u).size(.large).disabled(!ok)`.
- **`StatusDot` init reduced to `StatusDot(_ kind:label:)`.** The status kind and
  the (content) label stay in init; the 2 appearance/state parameters moved to
  modifiers: `size:`→`.size(_:)`, `pulse:`→`.pulse(_:)`. Migration:
  `StatusDot(.online, size: 14, label: "Online", pulse: true)`
  → `StatusDot(.online, label: "Online").size(14).pulse()`.
- **`RollingNumber` init reduced to `RollingNumber(_ value:)`.** The value stays
  in init; the 3 appearance parameters moved to modifiers: `size:`→`.size(_:)`,
  `weight:`→`.weight(_:)`, `color:`→`.color(_:)`. Migration:
  `RollingNumber(1284, size: 40, weight: .semibold, color: c)`
  → `RollingNumber(1284).size(40).weight(.semibold).color(c)`.
- **`InputLabel` init reduced to `InputLabel(_ text:)`.** The label text stays in
  init; the 3 appearance/state parameters moved to modifiers: `isRequired:`→
  `.required(_:)` (trailing asterisk), `hasInfo:`→`.hasInfo(_:)` (info glyph),
  `hasError:`→`.hasError(_:)` (error-color treatment). Migration:
  `InputLabel("Email", isRequired: true, hasInfo: true)`
  → `InputLabel("Email").required().hasInfo()`.
- **`Chip` init reduced to `Chip(_ title:isSelected:)`.** The title and the
  `isSelected` binding stay in init; the 2 appearance parameters moved to
  modifiers: `size:`→`.size(_:)`, `selectionStyle:`→`.chipStyle(_:)` (renamed to
  avoid the generic `selectionStyle` clash + match `BadgeStyle`). The existing
  `.icon/.rating/.exists/.interactive/.expands` modifiers now route through the
  shared copy-on-write helper. Migration:
  `Chip("Recommended", isSelected: $on, size: .large, selectionStyle: .solid)`
  → `Chip("Recommended", isSelected: $on).size(.large).chipStyle(.solid)`.
- **`Upload` init reduced to `Upload(prompt:files:onPick:onRemove:onRetry:)`.**
  The prompt copy, the files data array and the pick/remove/retry callbacks stay
  in init; the 2 config parameters moved to modifiers: `buttonTitle:`→
  `.buttonTitle(_:)`, `maxCount:`→`.maxCount(_:)`. (`UploadList` is unchanged.)
  Migration:
  `Upload(prompt: p, buttonTitle: "Add photo", files: f, maxCount: 3, onPick: …, onRemove: …)`
  → `Upload(prompt: p, files: f, onPick: …, onRemove: …).buttonTitle("Add photo").maxCount(3)`.
- **`RadioCard` / `CheckboxCard` drop their `isEnabled:` init parameter (R3).**
  The disabled state is now native: `@Environment(\.isEnabled)` + the standard
  `.disabled(_:)` modifier (which cascades to the card's button). Inits are now
  `RadioCard(_ title:description:isSelected:action:)` and
  `CheckboxCard(_ title:description:isChecked:action:)`. Migration:
  `RadioCard("Express", isSelected: x, isEnabled: y) { … }`
  → `RadioCard("Express", isSelected: x) { … }.disabled(!y)`.
- **`SegmentedTabBar` init reduced to `SegmentedTabBar(_ items:selection:onClose:onAdd:)`.**
  Both overloads (`[TabItem]` and `[String]`) keep the items data, the `selection`
  binding and the optional close/add callbacks in init; the 2 appearance
  parameters moved to modifiers: `scrollable:`→`.scrollable(_ on:)`,
  `style:`→`.tabStyle(_:)` (renamed to avoid the generic `style` clash + match
  `BadgeStyle`). The per-item `TabItem.isEnabled` is unchanged. Migration:
  `SegmentedTabBar(tabs, selection: $i, scrollable: true, style: .card)`
  → `SegmentedTabBar(tabs, selection: $i).scrollable().tabStyle(.card)`.
- **`ImageCollage` init reduced to `ImageCollage(_ urls:onTap:)`.** The image URLs
  and the per-tile tap callback stay in init; the 3 layout/appearance parameters
  moved to modifiers: `height:`→`.height(_:)`, `spacing:`→`.spacing(_:)`,
  `cornerRadius:`→`.cornerRadius(_:)`. Migration:
  `ImageCollage(urls, height: 220, cornerRadius: 8) { open($0) }`
  → `ImageCollage(urls) { open($0) }.height(220).cornerRadius(8)`.
- **`ChatBubble` init reduced to `ChatBubble(_ text:author:time:)`.** The message
  text, author and timestamp (all content) stay in init; the 2 appearance
  parameters moved to modifiers: `side:`→`.side(_:)`,
  `avatarSystemImage:`→`.icon(_:)`. Migration:
  `ChatBubble("Hi!", side: .outgoing, time: "09:24", avatarSystemImage: "person.fill")`
  → `ChatBubble("Hi!", time: "09:24").side(.outgoing).icon("person.fill")`.
- **`Steps` init reduced to `Steps(_ steps:onSelect:)`.** The steps data array and
  the tap-to-navigate callback stay in init; the 3 appearance/layout parameters
  moved to modifiers: `axis:`→`.axis(_:)`, `small:`→`.small(_ on:)`,
  `progressDot:`→`.progressDot(_ on:)`. (`Steps.Step` is unchanged.) Migration:
  `Steps(steps, axis: .vertical, progressDot: true) { active = $0 }`
  → `Steps(steps) { active = $0 }.axis(.vertical).progressDot()`.
- **`Tag` init reduced to `Tag(_ text:onRemove:)`.** The text and the optional
  removal callback stay in init; the 3 appearance parameters moved to modifiers:
  `leadingSystemImage:`→`.icon(_:)`, `style:`→`.tagStyle(_:)` (renamed to avoid the
  generic `style` clash + match `BadgeStyle`), `variant:`→`.variant(_:)`. Migration:
  `Tag("Sold out", leadingSystemImage: "xmark", style: .error, variant: .solid, onRemove: { })`
  → `Tag("Sold out", onRemove: { }).icon("xmark").tagStyle(.error).variant(.solid)`.
- **`Swap` init reduced to `Swap(isOn:)`.** The `isOn` binding stays in init; the
  two glyphs and the appearance/state parameters moved to modifiers:
  `on:`/`off:`→`.symbols(on:off:)` (grouped), `size:`→`.size(_:)`,
  `rotate:`→`.rotate(_ on:)`. (`.a11yID(_:)` is unchanged — now routed through the
  shared copy-on-write helper.) Migration:
  `Swap(isOn: $on, on: "xmark", off: "line.3.horizontal", size: 32)`
  → `Swap(isOn: $on).symbols(on: "xmark", off: "line.3.horizontal").size(32)`.
- **`RemoteImage` init reduced to `RemoteImage(_ url:)`.** The two data overloads
  `RemoteImage(_ url:, ratio: String)` and `RemoteImage(_ url:, ratio:
  RemoteImageRatio)` are preserved (they carry a genuine aspect-ratio source); the
  4 appearance parameters moved to modifiers: `aspectRatio:`→`.ratio(_:)` (renamed
  to avoid clashing with SwiftUI's native `.aspectRatio`), `contentMode:`→
  `.contentMode(_:)`, `cornerRadius:`→`.cornerRadius(_:)`, `circle:`→`.circle(_
  on:)`. Migration:
  `RemoteImage(url, aspectRatio: 1, cornerRadius: 8, circle: true)`
  → `RemoteImage(url).ratio(1).cornerRadius(8).circle()`;
  `RemoteImage(url, ratio: "16:9", cornerRadius: 12)`
  → `RemoteImage(url, ratio: "16:9").cornerRadius(12)`;
  `RemoteImage(url, contentMode: .fit)` → `RemoteImage(url).contentMode(.fit)`.
- **`GaugeView` init reduced to `GaugeView(value:in:label:)`.** The value, its
  range and the optional caption stay in init; the 2 appearance/state parameters
  moved to modifiers: `style:`→`.gaugeStyle(_:)` (renamed to avoid the generic
  `style` clash + match `GaugeView.Style`), `showsValue:`→`.showsValue(_ on:)`.
  Migration:
  `GaugeView(value: 0.4, label: "Disk", style: .linear, showsValue: false)`
  → `GaugeView(value: 0.4, label: "Disk").gaugeStyle(.linear).showsValue(false)`.
- **`DividerView` init reduced to `DividerView(_ title:)`.** The optional inline
  title stays in init; the 4 appearance/state parameters moved to modifiers:
  `size:`→`.size(_:)`, `axis:`→`.axis(_:)`, `dashed:`→`.dashed(_ on:)`,
  `titleAlign:`→`.titleAlign(_:)`. Migration:
  `DividerView(dashed: true, title: "OR", titleAlign: .center)`
  → `DividerView("OR").dashed().titleAlign(.center)`;
  `DividerView(size: .small)` → `DividerView().size(.small)`;
  `DividerView(axis: .vertical)` → `DividerView().axis(.vertical)`.
- **`Timeline` init reduced to `Timeline(_ items:)`.** The 4 layout/state
  parameters moved to modifiers: `axis:`→`.axis(_:)`, `mode:`→`.mode(_:)`,
  `reverse:`→`.reversed(_ on:)`, `pending:`→`.pending(_:)`. Migration:
  `Timeline(items, axis: .horizontal, mode: .alternate, reverse: true, pending: "Awaiting…")`
  → `Timeline(items).axis(.horizontal).mode(.alternate).reversed().pending("Awaiting…")`.
  (`Timeline.Item` is unchanged.)
- **`PromoBanner` init reduced to `PromoBanner(_ title:action:)`.** The 4 other
  parameters moved to modifiers: `subtitle:`→`.subtitle(_:)`,
  `systemImage:`→`.icon(_:)`, `ctaTitle:`→`.ctaTitle(_:)` (renders only when
  paired with the init `action`), `tint:`→`.color(_:)` (renamed to the standard
  color vocabulary). Migration:
  `PromoBanner(title: "Early booking", subtitle: "Save 30%", systemImage: "sun.max.fill", ctaTitle: "Explore", tint: .dark, action: { open() })`
  → `PromoBanner("Early booking", action: { open() }).subtitle("Save 30%").icon("sun.max.fill").ctaTitle("Explore").color(.dark)`.
- **`FloatingActionButton` init reduced to
  `FloatingActionButton(systemImage:actions:action:)`.** The content glyph, the
  speed-dial `actions:` data array and the primary `action:` (no-speed-dial mode)
  stay in init; the 3 appearance params moved to modifiers:
  `shape:`→`.shape(_:)`, `color:`→`.color(_:)`, `badge:`→`.badge(_:)`. Migration:
  `FloatingActionButton(systemImage: "bell.fill", shape: .square, color: .error, badge: 3, action: { open() })`
  → `FloatingActionButton(systemImage: "bell.fill", action: { open() }).shape(.square).color(.error).badge(3)`.
  (`FABAction` is unchanged.)
- **`Callout` init reduced to `Callout(_ text:)`.** The 6 other parameters moved
  to modifiers: `type:`→`.variant(_:)`, `style:`→`.calloutStyle(_:)` (renamed to
  avoid the generic `style` clash + match `CalloutStyle`),
  `showIcon:`→`.showsIcon(_ on:)`, `actionTitle:`/`onAction:`→
  `.action(_ title:onAction:)` (grouped), `onClose:`→`.onClose(_:)`. Migration:
  `Callout("Saved", type: .success, style: .soft, actionTitle: "Undo", onAction: { undo() })`
  → `Callout("Saved").variant(.success).calloutStyle(.soft).action("Undo") { undo() }`.
- **`OTPInput` init reduced to `OTPInput(code:onComplete:)`.** The 6 other
  parameters moved to modifiers: `digitCount:`→`.digitCount(_:)`,
  `isSecure:`→`.secure(_ on:)`, `errorText:`→`.errorText(_:)`,
  `infoMessages:`→`.infoMessages(_:)`, and `resendInterval:`/`onResend:`→
  `.resend(interval:onResend:)` (grouped). Migration:
  `OTPInput(code: $code, digitCount: 6, isSecure: true, onComplete: { verify($0) }, resendInterval: 30, onResend: { resend() })`
  → `OTPInput(code: $code) { verify($0) }.digitCount(6).secure().resend(interval: 30) { resend() }`.
- **`FileInput` init reduced to `FileInput(_ label:onPick:)`.** The 5 other
  parameters moved to modifiers: `fileName:`→`.fileName(_:)` (the bound display
  value), `buttonTitle:`→`.buttonTitle(_:)`, `placeholder:`→`.placeholder(_:)`,
  `infoMessages:`→`.infoMessages(_:)`, `onClear:`→`.onClear(_:)`. Migration:
  `FileInput(label: "Passport", fileName: name, onPick: { pick() }, onClear: { clear() })`
  → `FileInput("Passport") { pick() }.fileName(name).onClear { clear() }`.
- **`AlertToast` init reduced to `AlertToast(_ title:)`.** The 6 other
  parameters moved to modifiers: `message:`→`.message(_:)`,
  `type:`→`.variant(_:)`, `systemImage:`→`.icon(_:)`,
  `isLoading:`→`.loading(_ on:)`, `action:`→`.action(_:)`,
  `onClose:`→`.onClose(_:)`. Migration:
  `AlertToast("Saved", type: .success, onClose: { })`
  → `AlertToast("Saved").variant(.success).onClose { }`.
- **`Badge` init reduced to `Badge(_ text:action:)`.** The 4 remaining
  appearance params moved to modifiers: `style:`→`.badgeStyle(_:)` (renamed to
  avoid the generic `style` clash + match `BadgeStyle`),
  `variant:`→`.variant(_:)`, `size:`→`.size(_:)`,
  `leadingSystemImage:`→`.icon(_:)`. The pre-existing modifiers
  (`.badgeShape/.trailingIcon/.badgeColor/.gradient/.highlighted`) were rerouted
  through the shared `copy(_:)` helper (R2). Migration:
  `Badge("Sold out", style: .error, variant: .solid, leadingSystemImage: "xmark")`
  → `Badge("Sold out").badgeStyle(.error).variant(.solid).icon("xmark")`.
- **`Avatar` init reduced to `Avatar(_ content:)`.** Both inits (size-tier and
  numeric `dimension:`) removed. The config params moved to modifiers:
  `size:`→`.size(_:)`, `dimension:`→`.dimension(_:)`,
  `background:`→`.fillColor(_:)` (renamed to avoid clashing with SwiftUI's
  `.background`), `shape:`→`.shape(_:)`,
  `presence:`/`presencePulse:`→`.presence(_ kind:pulse:)` (grouped). Migration:
  `Avatar(.initials("AB"), size: .lg, background: .dark, shape: .square)`
  → `Avatar(.initials("AB")).size(.lg).fillColor(.dark).shape(.square)`.
  (`AvatarGroup` is unchanged.)
- **`ThemeButton` init reduced to `ThemeButton(_ title:action:)`.** All
  appearance/state parameters moved to modifiers:
  `color:` → `.color(_:)`, `variant:` → `.variant(_:)`, `size:` → `.size(_:)`,
  `shape:` → `.shape(_:)`, `block:` → `.fullWidth(_:)`,
  `isLoading: Binding<Bool>` → `.loading(_ on:)`,
  `systemImage:`/`iconPosition:` → `.icon(leading:trailing:)`,
  `accessibilityID:` → `.a11yID(_:)`, and
  `isEnabled: Binding<Bool>` → native `.disabled(_:)` (R3). The
  `ButtonIconPosition` enum is removed (encode position via `.icon`'s
  `leading:`/`trailing:` slots). Migration:
  `ThemeButton("Save", color: .accent, variant: .soft, block: true) { save() }`
  → `ThemeButton("Save") { save() }.color(.accent).variant(.soft).fullWidth()`.
- **`ListRow` init reduced to `ListRow(_ title:action:)`.** The 12 other
  parameters moved to modifiers: `subtitle:`→`.subtitle(_:)`,
  `number:`→`.number(_:)`, `size:`→`.size(_:)`,
  `leadingSystemImage:`→`.icon(_:)`, `leadingImageURL:`→`.leadingImage(_:)`,
  `leadingSelection:`→`.leadingSelection(_:)`, `alertCount:`→`.alertCount(_:)`,
  `badge:`→`.badge(_:)`, `meta:`→`.meta(_:)`, `infos:`→`.infos(_:)`,
  `isSelected:`→`.selected(_:)`, `multilineTitle:`→`.multilineTitle(_:)`,
  `infoAction:`→`.onInfo(_:)`, `trailing:`→`.trailing(_:)`.
- **`DateField` init reduced to `DateField(_ label:date:)`.** The 8 other
  parameters moved to modifiers: `placeholder:`→`.placeholder(_:)`,
  `range:`→`.range(_:)`, `style:`→`.style(_:)`, `locale:`→`.locale(_:)`,
  `components:`→`.components(_:)`, `infoMessages:`→`.infoMessages(_:)`,
  `allowClear:`→`.clearable(_ on:)`, `leadingSystemImage:`→`.icon(_:)`.
  (`accessibilityID:`→`.a11yID(_:)` and native `.disabled(_:)` already applied.)
  Migration:
  `DateField(label: "Check-in", date: $d, style: .long, allowClear: true, leadingSystemImage: "calendar")`
  → `DateField("Check-in", date: $d).style(.long).clearable().icon("calendar")`.
- **`TreeSelect` init reduced to `TreeSelect(_ label:nodes:selection:initiallyExpanded:)`.**
  The 5 config parameters moved to modifiers: `placeholder:`→`.placeholder(_:)`,
  `cascade:`→`.cascade(_ on:)`, `searchable:`→`.searchable(_ on:)`,
  `isLoading:`→`.loading(_ on:)`, `isNodeEnabled:`→`.nodeEnabled(_:)`.
  (`nodes`/`selection`/`initiallyExpanded` stay in init — required data, binding,
  and `@State` seed.) Migration:
  `TreeSelect(label: "Cities", nodes: tree, selection: $set, cascade: true, searchable: true)`
  → `TreeSelect("Cities", nodes: tree, selection: $set).cascade().searchable()`.
- **`RadialProgress` init reduced to `RadialProgress(_ value:)`.** The 7
  appearance parameters moved to modifiers: `size:`→`.size(_:)`,
  `lineWidth:`→`.lineWidth(_:)`, `showLabel:`→`.showsLabel(_ on:)`,
  `status:`→`.status(_:)`, `dashboard:`→`.dashboard(_ on:)`,
  `tint:`→`.ringColor(_:)` (renamed to avoid clashing with SwiftUI's `.tint`),
  `accessibilityLabel:`→`.a11yLabel(_:)` (renamed to avoid clashing with
  SwiftUI's `.accessibilityLabel`). Migration:
  `RadialProgress(value: 0.7, size: 80, lineWidth: 8, dashboard: true)`
  → `RadialProgress(0.7).size(80).lineWidth(8).dashboard()`.
- **`InputNumber` init reduced to `InputNumber(_ label:value:range:)`.** The 5
  remaining init parameters moved to modifiers: `step:`→`.step(_:)`,
  `unit:`→`.unit(_:)`, `hint:`→`.hint(_:)`, `errorText:`→`.errorText(_:)`,
  `large:`→`.large(_ on:)`. (`.editable/.hasInfo/.onValueChange/.a11yID` were
  already modifiers; they now route through the shared copy-on-write helper.)
  Migration:
  `InputNumber(label: "Max price", value: $n, range: 0...10000, step: 50, unit: "$")`
  → `InputNumber("Max price", value: $n, range: 0...10000).step(50).unit("$")`.
- **`RadioButton` init reduced to `RadioButton(_ label:isSelected:infoMessages:)`.**
  The 5 appearance parameters moved to modifiers: `type:`→`.type(_:)`,
  `style:`→`.radioStyle(_:)`, `padding:`→`.gap(_:)` (renamed to avoid clashing
  with SwiftUI's `.padding`; it's the radio↔label gap),
  `backgroundColor:`→`.fillColor(_:)` (renamed to avoid clashing with SwiftUI's
  `.background`), `verticalAlignment:`→`.alignment(_:)`. (`label`/`isSelected`/
  `infoMessages` stay in init — content, binding, and required validation data;
  size already native `.controlSize(_:)`, `disabled` already native, and
  `.a11yID(_:)` already a modifier.) The `tag:`-based convenience init dropped its
  `style:`/`padding:`/`backgroundColor:` parameters too. Migration:
  `RadioButton("Remember me", isSelected: $on, type: .check, style: .inner, padding: .medium)`
  → `RadioButton("Remember me", isSelected: $on).type(.check).radioStyle(.inner).gap(.medium)`.
- **`Checkbox` init reduced to `Checkbox(_ label:isChecked:infoMessages:)`.** The
  4 appearance parameters moved to modifiers: `customSize:`→`.customSize(_:)`,
  `type:`→`.type(_:)`, `isIndeterminate:`→`.indeterminate(_ on:)`,
  `alignment:`→`.alignment(_:)`. (`label`/`isChecked`/`infoMessages` stay in init —
  content, binding, and required validation data; size already native
  `.controlSize(_:)`, `disabled` already native, and `.a11yID(_:)` already a
  modifier — now rerouted through the shared `copy(_:)` helper.) Migration:
  `Checkbox("Accept", isChecked: $on, type: .inner, isIndeterminate: mixed)`
  → `Checkbox("Accept", isChecked: $on).type(.inner).indeterminate(mixed)`.
- **`MultiLineTextInput` init reduced to `MultiLineTextInput(_ label:text:)`.** The
  5 config parameters moved to modifiers: `placeholder:`→`.placeholder(_:)`,
  `characterLimit:`→`.characterLimit(_:)`, `errorText:`→`.errorText(_:)`,
  `infoMessages:`→`.infoMessages(_:)`, `minHeight:`→`.minHeight(_:)`.
  (`label`/`text` stay in init — content and binding; `disabled` already native,
  and `.a11yID(_:)` already a modifier.) Migration:
  `MultiLineTextInput("Notes", text: $t, placeholder: "…", characterLimit: 200)`
  → `MultiLineTextInput("Notes", text: $t).placeholder("…").characterLimit(200)`.
- **`ProgressIndicator` init reduced to `ProgressIndicator(variant:current:total:)`.**
  The 4 appearance parameters moved to modifiers: `size:`→`.size(_:)`,
  `videoProgress:`→`.videoProgress(_:)`, `stepText:`→`.stepText(_:)`,
  `cornerRadius:`→`.cornerRadius(_ on:)`. (`variant`/`current`/`total` stay in init —
  the core kind plus required data.) Migration:
  `ProgressIndicator(variant: .video, current: 3, total: 5, videoProgress: 0.5, stepText: .slash)`
  → `ProgressIndicator(variant: .video, current: 3, total: 5).videoProgress(0.5).stepText(.slash)`.
- **`Stat` init reduced to `Stat(title:value:)`** (both the `String` and `Int`
  value overloads). The 6 other parameters moved to modifiers:
  `prefix:`→`.prefix(_:)`, `suffix:`→`.suffix(_:)`, `isLoading:`→`.loading(_ on:)`,
  `description:`→`.description(_:)`, `systemImage:`→`.icon(_:)`,
  `trend:`→`.trend(_:)`. (`.statStyle(_:)` layout is unchanged.) Migration:
  `Stat(title: "Bookings", value: "1,284", systemImage: "ticket", trend: .up("+12%"))`
  → `Stat(title: "Bookings", value: "1,284").icon("ticket").trend(.up("+12%"))`.
- **`EmptyState` inits reduced to the media + `title`.** The three inits now key
  on the media variant — `EmptyState(_ title:)` (SF Symbol), `EmptyState(image:title:)`,
  `EmptyState(animatedURL:title:)` — and the other parameters moved to modifiers:
  `systemImage:`→`.icon(_:)`, `message:`→`.message(_:)`,
  `imageMaxHeight:`→`.imageMaxHeight(_:)`, `iconForeground:`→`.iconForeground(_:)`,
  `iconBackground:`→`.iconBackground(_:)`, `iconCircleSize:`→`.iconCircleSize(_:)`,
  `buttonTitle:`/`action:`→`.primaryAction(_ title:action:)`,
  `secondaryTitle:`/`onSecondary:`→`.secondaryAction(_ title:action:)`. Migration:
  `EmptyState(systemImage: "tray", title: "Empty", message: "…", buttonTitle: "Retry", action: { })`
  → `EmptyState("Empty").icon("tray").message("…").primaryAction("Retry") { }`.

## [0.2.0] - 2026-06-28

The theming release: per-subtree theming, a full singleton→environment migration, the
`ButtonStyle`-shaped style protocols, a micro-animation system, Ant Design feature
parity across the catalog, and the supporting docs/CI/test layer. Also a rename.

### ⚠️ Breaking
- **Renamed the package `GlobalUIComponents` → `ThemeKit`** and rebranded the
  `Global`-prefixed public API to `ThemeKit`. Update the SPM dependency, the product
  name in your target, and `import GlobalUIComponents` → `import ThemeKit`.

### Added
- **Per-subtree theming** — `EnvironmentValues.theme` (defaulting to `Theme.shared`,
  crash-proof) and a `.theme(_:)` modifier. Inject any `Theme` into a subtree and
  every component inside re-skins to it, with no `Theme.shared` mutation. Bundled
  themes (`ocean`, `sunset`) and on-device generation (`applyGenerated(primaryHex:)`).
- **Style protocols** (the `ButtonStyle` idiom) — `.cardStyle(_:)` (surface),
  `.statStyle(_:)` (layout) and `.selectStyle(_:)` (field chrome), each with stock +
  example styles; appearance is supplied by a style without editing the component.
- **Micro-animation system** — subtle motion on selection/input, overlays, value/data
  and navigation, toggleable **theme-wide and per-component**, and always yielding to
  Reduce Motion.
- **Ant Design feature parity** across the catalog, including: Tooltip placement +
  color variants + self-trigger, Popconfirm 4-way placement + async confirm, async
  AutoComplete with loading/empty states, Upload progress/retry/`maxCount`, Timeline
  modes + reverse, Slider marks + `onChangeEnd` + adjustable VoiceOver, InputNumber
  editable entry/step/unit, TreeSelect loading/disabled/empty, Breadcrumb `maxItems`
  collapse, Avatar presence dot, Statistic animated value, Table pagination, Segmented
  block/size/disabled, Radio/Checkbox group disabled, Alert closable/action/icon,
  Empty secondary action, Tag semantic colors, and more.
- **`PreviewMatrix`** — a preview scaffold laying a component's states out as rows ×
  appearance columns (light/dark, opt-in XL Dynamic Type / RTL).
- **Theme Injection demo** in the gallery (live theme picker) with `-openDemo` /
  `-injectTheme` launch arguments for screenshot automation.
- **Component gallery** in the README — 87 rendered screenshots plus animated GIF
  previews for the overlay components.

### Changed
- **Singleton → environment migration complete** — every component now reads its
  palette from `@Environment(\.theme)` instead of `Theme.shared`: view bodies (580
  reads), private/sub-directory views, enum color resolvers (now `func(_ theme:)`),
  overlay host `ViewModifier`s, and extension-method statics (via wrapper views).
  **Zero `Theme.shared` color reads remain in components.** Non-breaking and
  pixel-identical (the environment defaults to `Theme.shared`).
- `Hero`'s convenience background now defaults to a theme-aware `HeroSurface` view
  instead of a `Theme.shared` color value (source-compatible via type inference).
- Per-symbol DocC `///` documentation added to 86 component view structs.

### Performance
- `LazyVStack` row stacks in `ListView` and `DataTable` (lazy row realization).

### Fixed
- Screenshot generator renders `TextField`-based components correctly (no yellow
  placeholder) via a hosted offscreen window path.
- `record-gif` script no longer misreads a trailing ellipsis as part of `$DEVICE`.

### Internal
- `$0` local CI (`make ci` + pre-push hook) and a cost-resilient GitHub Actions
  pipeline; build-only DocC for the private repo.
- Architecture audit + execution roadmap (`docs/AUDIT.md`) — assessed at Level 4 and
  driven to **Level 5 (reference-grade)**.
- Regression test asserting `.theme(_:)` injection actually re-skins components and
  leaves `Theme.shared` untouched.

## [0.1.1] - 2026-06-25
- Early token + component foundation (pre-rename, as `GlobalUIComponents`).

## [0.1.0] - 2026-06-25
- Initial tagged release.

[Unreleased]: https://github.com/isamercan/ThemeKit/compare/v1.13.0...HEAD
[1.13.0]: https://github.com/isamercan/ThemeKit/compare/v1.12.0...v1.13.0
[1.12.0]: https://github.com/isamercan/ThemeKit/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/isamercan/ThemeKit/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/isamercan/ThemeKit/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/isamercan/ThemeKit/compare/v1.8.1...v1.9.0
[1.8.1]: https://github.com/isamercan/ThemeKit/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/isamercan/ThemeKit/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/isamercan/ThemeKit/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/isamercan/ThemeKit/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/isamercan/ThemeKit/releases/tag/v1.5.0
[1.4.0]: https://github.com/isamercan/ThemeKit/releases/tag/v1.4.0
[1.3.0]: https://github.com/isamercan/ThemeKit/releases/tag/v1.3.0
[1.2.0]: https://github.com/isamercan/ThemeKit/releases/tag/v1.2.0
[1.1.0]: https://github.com/isamercan/ThemeKit/releases/tag/v1.1.0
[1.0.0]: https://github.com/isamercan/ThemeKit/releases/tag/v1.0.0
[0.2.0]: https://github.com/isamercan/ThemeKit/releases/tag/v0.2.0
[0.1.1]: https://github.com/isamercan/ThemeKit/releases/tag/v0.1.1
[0.1.0]: https://github.com/isamercan/ThemeKit/releases/tag/v0.1.0
