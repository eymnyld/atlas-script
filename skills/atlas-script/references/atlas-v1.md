# AtlasScript v1

> AtlasScript is the language for custom indicators on Atlas charts. It is plain JavaScript plus a Pine Script-like built-in library (`ta`, `math`, `input`, outputs, `na`). The whole script runs once per bar, from the oldest bar to the newest; there is no `main`, `onTick`, setup step, `import` or `export`. A script reads price data and draws lines, histograms, horizontal levels, filled areas, background colors, its own candles, icons and text, shows dashboard grids, and can recolor the chart's price bars. It can also create drawing objects (lines, boxes and labels at chart points) that live across bars, keep lists in `array`, and compute whole columns at once with `once` and `vec`. This file is the complete language reference.

## Hard rules

1. The first non-empty line is exactly `//@version=1`, alone on its line (no space after `//`, no trailing comment).
2. These calls run on every bar, in the same order, never inside `if`, ternary branches, variable-length loops or sometimes-called functions: `indicator()` (optional, first call, once), every `input.*`, `timeseries()`, `state()`, `once()`, `ta.*` function, `math.sum`, `request.security`, `plot`, `hline`, `fill`, `background`, `plotcandle`, `barcolor`, `icon`, `text`. Violations stop the script with `koşullu çağrı, bar N`. Compute everything, then choose: `const a = ta.sma(close, 10); const b = ta.ema(close, 10); const ma = useEma ? b : a;`. Exception: drawings and collections (`chart.point.*`, `line.*`, `box.*`, `text.new`, `text.delete`, `text.all`, their methods, `array.*`, `grid.new`) may be called anywhere, including inside `if` and loops. Inside the function given to `once(fn)` or `state(() => init)`, none of the listed calls may be made.
3. At least one `plot`, `hline`, `icon`, `text`, `background`, `plotcandle` or `barcolor`, a grid, or a line, box or label (with text) that still exists after the last bar. `fill` only fills between plots / levels and doesn't count on its own.
4. The empty value is `na`. `NaN` and `Infinity` can't be written at all (even `typeof NaN` throws `NaN kullanılamıyor, boş değer için na kullanın`). Test emptiness with `na(x)`, never `x === na`.
5. Options arguments are objects with only the documented keys. Unknown keys throw; a key whose value is `undefined` (for example a typo like `shape.arow_up`) throws `<api>: <key> tanımsız`. Leave a key out to get its default.
6. Colors are `color.*` palette members or `color.new(member, transp)`. Hex strings like `"#22c55e"` throw. `background` and `barcolor` take the color as their first, required argument.
7. Enum-like options take built-in members, never strings: `plotstyle.*` (plot), `hline.style_*` and `display.*` (hline), `shape.*` (icon), `style.*` (text and labels), `location.*` and `size.*` (icon, text and labels), `line.style_*` and `extend.*` (lines), `box.style_*` (boxes), `order.*` (array sorting).
8. Built-ins (`close`, `ta`, `plot`, `color`, `na`, `bar`, `syminfo`, `timeframe`, `date`, `runtime`, `chart`, `line`, `box`, `once`, `vec`, `array`, `grid`, `position`, `align` ...) are read-only. Never use names starting with `__`. Fields of points, lines, boxes and labels are read-only too: change them with `set_*` (drawings) or `with_*` (points).
9. Titles and options of output calls are read on bar 0 and fixed for the call. Only these change per bar: `plot` value and color, `fill` color, `background` color, `plotcandle` open / high / low / close and `color` / `wickcolor` / `bordercolor`, `barcolor` color, `icon` condition, `text` value. Lines, boxes and labels can change everything at any time with their `set_*` methods. Keep titles and options independent of inputs: if one depends on an input, changing that input rebuilds the indicator and resets the user's customised styles, scale and pane.
10. To stop a script with a user-facing error, call `runtime.error(message)`. JavaScript `throw`, `try` / `catch` / `finally`, `async` / `await`, `yield` / `function*`, `new`, `class` / `extends` / `super`, `this`, `with`, `debugger`, `import` / `export` and all `*Error` constructors are rejected.

## Execution model

- `let` / `const` reset every bar. Use `state(init)` for values remembered across bars.
- Price series: `open`, `high`, `low`, `close`, `volume`, `time` (bar open time, ms), `hl2`, `hlc3`, `ohlc4`. Read-only. In arithmetic and `<` / `>` / `<=` / `>=` they are the current bar's value; `close[n]` is `n` bars back (`na` if missing). Each has a read-only `name` (`close.name === "close"`). Series are objects, so strict equality and truthiness need conversion first: `+close === 100`, `if (+x)`. Number formatting works directly, see Number methods.
- `timeseries(value?)`: slot-bound numeric history per bar with `[n]` lookback (`na` before bar 0, never sees future bars). Pass an expression directly (`const body = timeseries(close - open)`) or omit `value` to start the current bar as `na`, read history (`s[1]`, `s[k]`), and write the current bar with `s.set(v)` or `s[0] = v` (last write wins; `.set` / `[0] =` allowed inside conditions; unset bars stay `na`). Write before passing to `ta.*` or outputs (they read at call time). Assigning any index other than `[0]` throws `Serilerde yalnızca [0] yazılabilir`. Non-numbers, `na` and infinite values are stored as empty; booleans as 1 / 0. Chart points, drawings and `array`s can't be stored (`... sayıya çevrilemez`); a `vec` is stored as its current-bar value.
- `state(init)`: persistent value, `init` used on bar 0 only. Members: `.value`, `.set(v)`; a numeric state works in arithmetic (`count + 1`). A series passed to `state` / `.set` stores its current number. Can hold strings, booleans, arrays, objects, chart points, drawings and `array`s: read those with `.value` (used directly, a non-numeric state counts as empty). History of a state: `timeseries(myState)`. `.set` may be called inside conditions.
- `state(() => init)`: lazy start. The function runs only on bar 0 and its result is the initial value; use it for objects that must not be rebuilt every bar: `state(() => array.new())`, `state(() => text.new(...))`. `state(na)` is the usual start for a drawing created later.
- `once(fn)`: runs `fn` (no parameters) a single time on bar 0 and returns that same result on every bar. Inputs already have their values; `bar.index` is 0. Use it for whole-history work with `vec` and lookup tables. See `once` below.
- Drawings (lines, boxes, labels) are not per-bar outputs: create them only when needed; they live until deleted or pushed out by the limit. Only the drawings that still exist after the last bar are shown, in their final state.
- The script reruns on new prices, symbol or interval change, history load and settings change. Limits per run: about 3 seconds for all bars, 64 MB memory, up to 20,000 bars, up to 64 KB of code.

## Number methods

Series (price series, `ta.*`, `timeseries`, `request.security` results), numeric `state` and `vec` values have three methods that return a string for the current bar's value:

- `toFixed(digits?)`, `toPrecision(digits?)`: same arguments and rounding as on JavaScript numbers (`rsi.toFixed(1)`).
- `toMintick()`: rounded to the symbol's tick size and shown with that many decimals, like Pine's `format.mintick` (`close.toMintick()` is `"12.50"` for a 0.01 tick).

A missing value (`na`, non-finite, a `state` that doesn't hold a number, a `vec` of another length) returns `""`. Plain numbers (`math.*` results, `array` elements, `x[n]` history, arithmetic results) keep JavaScript's methods and have no `toMintick`; keep the value in a `timeseries` to use it.

## na and nz

- `na` as a value: `cond ? close : na`. Arithmetic keeps it empty (`na + 1`, `math.abs(na)`); comparisons with it are `false`.
- `na(x)` is `true` for `na`, `null`, `undefined`, `ta.*` warm-up values, `close[n]` before the first bar and invalid results like `0 / 0`.
- `nz(x, replacement = 0)` replaces an empty value.
- `null` and `undefined` are accepted wherever `na` is, but write `na`.
- `na` also acts as an empty drawing, an empty `array` and (as `chart.point.na`) an empty point; see the sections below.
- Inside a string, an empty number is written as `NaN`: check with `na(x)` before building text.

## Available JavaScript

`let`, `const`, arrow functions, `if` / `else`, `switch`, `for`, `for...of`, `for...in`, `while`, `do...while`, `break`, `continue`, ternary, `??`, `?.`, `&&`, `||`, spread, destructuring, template literals, arithmetic and comparison operators, number / string / boolean / `undefined` literals, arrays, plain objects.

Built-ins: `Object` (`keys`, `values`, `entries`, `assign`, `freeze` ...), `Array` (`isArray`, `from`, `of`, and all array methods: `map`, `filter`, `reduce`, `some`, `every`, `find`, `includes`, `slice`, `sort`, `join` ...), string methods on string values (`toUpperCase`, `slice`, `padStart`, `split`, `includes`, `trim`, `replace` with a string pattern ...), number methods on plain numbers (`toFixed`, `toString(radix)`, `toPrecision`; series, numeric `state` and `vec` values have their own, see Number methods), `undefined`.

`Number` partly: `Number(x)`, `Number.isInteger`, `Number.isSafeInteger`, `Number.MAX_SAFE_INTEGER`, `Number.MIN_SAFE_INTEGER`, `Number.EPSILON`, `Number.MAX_VALUE`, `Number.MIN_VALUE`. Not present: `Number.NaN`, `Number.isNaN`, `Number.isFinite`, `Number.parseFloat`, `Number.parseInt`, infinity constants; `(0).constructor` throws.

Prefer arrow functions; plain `function` declarations currently work but may be restricted later. `throw`, `try` / `catch` / `finally`, `async` / `await`, `yield` / `function*`, `new`, `class` / `extends` / `super`, `this`, `with`, `debugger`, `import` / `export` and all `*Error` constructors are blocked (use `runtime.error(message)` to abort with an error; member access like `color.new` / `line.new` / `array.new` is allowed). Conversions: `+v` or `Number(v)`, `"" + v`, `!!v`.

## indicator(title, { shorttitle?, overlay?, max_lines_count?, max_boxes_count?, max_texts_count? })

- `title`: 1–80 characters. `shorttitle`: up to 40. `overlay`: `true` draws on the price chart, `false` (default) in a separate pane.
- `max_lines_count`, `max_boxes_count`, `max_texts_count`: how many lines, boxes and `text.new` labels are kept, whole numbers 1–500, default 50 each. Creating one more deletes the oldest of that kind. Out of range: `indicator: max_lines_count 1-500 arası tam sayı olmalı`.
- Optional. If used: first call, once.

## input.*

Shape: `input.<type>(defaultValue, title, options?)`. Title 1–80 characters, distinct per input. At most 100 inputs.

| Function | Returns | Options |
| --- | --- | --- |
| `input.int(def, title, { min?, max?, step? })` | whole number (truncated toward zero, clamped to min/max) | `min`, `max`, `step` |
| `input.float(def, title, { min?, max?, step? })` | number (clamped) | `min`, `max`, `step` |
| `input.bool(def, title)` | boolean | none |
| `input.string(def, title, { options? })` | string; with `options` a dropdown | `options`: up to 32 strings of up to 64 characters; default should be one of them |
| `input.source(def, title)` | price series: `open`, `high`, `low`, `close`, `volume`, `hl2`, `hlc3`, `ohlc4` (not `time`) | none |
| `input.timeframe(def, title)` | timeframe value (not a string) for `request.security`; `def` is a `timeframe.*` member; dropdown of 11 timeframes plus same as chart | none |
| `input.symbol(def, title)` | string; `def` is `"chart"` (follows the chart's `syminfo.ticker`) or an uppercase ticker `US:AAPL`, `BIST:THYAO`, `BTC/USD`; opens the instrument picker | none |

There is no `input.enum`, `input.color` or `input.session`; use `input.string` with `options` for choices. A saved value no longer in `options` falls back to the default. Inputs can be used anywhere, including as an `hline` price or a `color.new` transparency.

## Outputs overview

| Output | Draws | Empty on a bar when | Per-bar color |
| --- | --- | --- | --- |
| `plot` | line or histogram | value is `na` | yes (`na` color hides the bar) |
| `hline` | horizontal line at a fixed price | never; use `display: display.none` to add it hidden | no |
| `fill` | area between two plots / levels | color is `na` | yes |
| `background` | full-height pane color behind a bar | color is `na` | yes |
| `plotcandle` | candles from your own OHLC | any of the four values or the body color is `na` | yes (body, wick, border) |
| `barcolor` | new color for the main chart's price bars | color is `na` (bar keeps its normal color) | yes |
| `icon` | icon on bars where a condition is set | `na`, `false`, `0` | no |
| `text` | text on bars, can change per bar | `na`, `""` | no |

Show output only sometimes by passing the empty value, never by wrapping the call in `if`: `plot(c ? x : na)`, `fill(a, b, c ? color.green : na)`, `background(c ? color.new(color.green, 85) : na)`, `barcolor(c ? color.yellow : na)`, `plotcandle(o, h, l, cl, "C", { color: c ? color.blue : na })`, `icon(c, ...)`, `text(c ? "Buy" : na, ...)`.

Drawings are the opposite: `line.new`, `box.new` and `text.new` are called only when something happens, usually inside `if`. They are not outputs, don't count toward the 100 output calls and have their own limits (`max_lines_count` ...).

## plot(value, title?, { color?, linewidth?, style? }) -> plot handle

- `value`: number or series for the current bar; `na` (or a non-finite result) leaves a gap. `0` is drawn.
- `title`: default `"Plot"`, 1–80 characters.
- `color`: `color.*` or `color.new(...)`, default `color.brand`. May change on every bar: `{ color: close > open ? color.green : color.red }`. For lines (including `plotstyle.stepline`), the segment ending at a bar takes that bar's color; for histograms each bar has its own color; `na` hides that segment / bar. Constant colors are editable in settings; per-bar colors are not.
- `linewidth`: 1–4, default 1. `style`: `plotstyle.solid` (default), `plotstyle.dashed`, `plotstyle.dotted`, `plotstyle.histogram` (bars from zero), `plotstyle.stepline` (horizontal step line). Both fixed per plot.
- Returns a handle for `fill`. The handle is not a number; use the value for comparisons.
- Each plot counts toward the shared limit of 100 output calls. Plots appear on the price chart or in a pane depending on `indicator({ overlay })`.

## hline(price, title?, { color?, linestyle?, linewidth?, editable?, display? }) -> level handle

- `price`: finite number, identical on every bar (literal or input). A per-bar value such as `close` throws `hline: price her barda aynı olmalı, bar N`; `na` throws `hline: price sonlu bir sayı olmalı`.
- `title`: default `"Seviye 1"`, `"Seviye 2"` ..., 1–80 characters.
- `color`: `color.*` or `color.new(...)`, default `color.slate`, fixed.
- `linestyle`: `hline.style_solid`, `hline.style_dashed` (default), `hline.style_dotted`.
- `linewidth`: 1–4, default 1.
- `editable`: boolean, default `true`. Editable levels appear under **Seviyeler** in the indicator settings (price, color, width, style, visibility); `false` hides the level from settings.
- `display`: `display.all` (default) or `display.none` (added hidden; the user can show it in settings).
- Returns a handle for `fill`. Counts toward the shared output limit.

## fill(a, b, color?, title?, { fillgaps?, showLast?, editable? })

- `a`, `b`: handles returned by `plot()` / `hline()`, any combination (plot-plot, level-level, plot-level). Must differ, be the same on every bar, and come from calls made earlier in the script. Anything else throws `fill: ilk argüman plot() veya hline() sonucu olmalı` (or `ikinci argüman`).
- `color`: `color.*` or `color.new(...)`, default `color.new(color.brand, 80)`. May change on every bar; `na` leaves that bar unfilled. The area between a bar and the previous one takes this bar's color; where the color changes and the lines cross, it switches at the crossing. Use `color.new` for transparency; an opaque fill hides what is behind it.
- `title`: default `"Fill"`. `fillgaps`: default `false` (break where either side is empty), `true` joins across gaps. `showLast`: whole number ≥ 1, fill only the last N bars. `editable`: default `true`; `false` hides it from settings.
- Fills are drawn behind the indicator's lines (and in front of backgrounds), follow level price edits in settings, still draw when a plot / level is hidden, don't affect the price scale and show no legend value. A constant-color fill has an editable color (the script's transparency stays); a per-bar fill does not.
- Counts toward the shared output limit. Not available: gradient fills, `linefill`.

## background(color, title?, { offset?, showLast?, editable? })

Pine's `bgcolor`, named `background` here (`bgcolor` does not exist).

- `color`: required; `color.*`, `color.new(...)` or `na`. May change on every bar; `na` leaves that bar uncolored. Use high transparency (`color.new(c, 80..95)`); an opaque background hides the candles.
- `title`: default `"Background"`, 1–80 characters.
- `offset`: whole number of bars -500..500, default 0; positive shifts the colors right (later bars), negative left. Typical use: `offset: -rightBars` to move a pivot highlight back onto the pivot bar.
- `showLast`: whole number ≥ 1; only the last N bars are colored.
- `editable`: default `true`; `false` hides it from settings.
- Colors the full pane height behind each bar: the price chart with `overlay: true`, the indicator's pane otherwise. Drawn behind fills and lines; later `background` calls on top of earlier ones. No legend value, doesn't affect the price scale. A constant color is editable in settings (transparency kept); a per-bar color is not.
- Counts as an output on its own and toward the shared output limit.

## plotcandle(open, high, low, close, title?, { color?, wickcolor?, bordercolor?, showLast? })

- `open`, `high`, `low`, `close`: numbers or series. If any is `na` on a bar, that bar has no candle. The drawn high / low are the max / min of the four values.
- `title`: default `"Candles"`, 1–80 characters.
- `color`: body, default `color.blue`. May change on every bar; `na` hides that bar's candle.
- `wickcolor`: default the body color; per bar, `na` falls back to the body color.
- `bordercolor`: default no border; per bar, `na` means no border on that bar.
- `showLast`: whole number ≥ 1; only the last N bars get a candle.
- Drawn on the price chart with `overlay: true` (on top of the chart's candles), in the indicator's pane otherwise. Candles affect the price scale. No legend value, no settings.
- At most 4 `plotcandle` calls (`plotcandle: en fazla 4 çağrı`); they also count toward the shared output limit. Counts as an output on its own. `plotbar` is not available.

## barcolor(color, title?, { offset?, showLast? })

- `color`: required; `color.*`, `color.new(...)` or `na`. May change on every bar; `na` keeps the bar's normal color.
- `title`: default `"Bar color"`, 1–80 characters.
- `offset`: whole number of bars -500..500, default 0; positive shifts right. Colors shifted past the newest bar are dropped.
- `showLast`: whole number ≥ 1; only the last N bars are recolored.
- Always colors the main chart's price bars (every chart type), even from an `overlay: false` indicator.
- Several calls: on each bar the last call with a non-`na` color wins. Two indicators coloring the same bar: the first one keeps it.
- No `editable` option, no settings, no legend value. Counts as an output on its own and toward the shared output limit.

## icon(condition, title?, { shape?, location?, size?, color?, offsetX?, offsetY? })

- `condition`: `na`, `false`, `0` draw nothing; `true`, other numbers or a series with a value draw an icon. Pass booleans like `ta.crossover(a, b)` directly.
- `title`: default `"Icon"`, 1–80 characters.
- `shape`: `shape.arrow_up`, `shape.arrow_down`, `shape.chevron_up`, `shape.chevron_down`, `shape.circle` (default), `shape.square`, `shape.diamond`, `shape.x`, `shape.plus`, `shape.check`, `shape.flag`, `shape.star`, `shape.zap` (lightning bolt), `shape.trending_up`, `shape.trending_down`, `shape.alert` (warning triangle), `shape.sparkles`, `shape.rocket`, `shape.flame`, `shape.thumbs_up`, `shape.thumbs_down`, `shape.spiral`. All are outline icons except the solid `shape.spiral`.
- `location`, `size` (default `size.sm`), `offsetX`, `offsetY`: see Placement.
- `color`: `color.*` or `color.new(...)`, default `color.brand`, fixed per call (use a second call for another color).
- Each `icon` call counts toward the shared output limit. Icons don't affect the price scale and show no legend value.

## text(value, title?, { location?, size?, style?, color?, offsetX?, offsetY? })

- `value`: a string is drawn as is; numbers and series are drawn as numbers; `na`, `""` (and empty numbers) draw nothing; booleans, objects and arrays throw. At most 80 characters and 4 lines (`\n` breaks lines; no other control characters). Round numbers first: `math.round(x, 2)`, `rsi.toFixed(2)`, `close.toMintick()`.
- `title`: default `"Text"`, 1–80 characters.
- `style`: `style.outline` (default; text in `color` with an outline in the chart background color), `style.text` (plain text), `style.rect`, `style.rounded`, `style.pill` (box filled with `color`; square, rounded or fully rounded corners), `style.bubble` (filled rounded box with a pointer toward the bar: down for `abovebar` / `top`, up for `belowbar` / `bottom`), `style.soft` (tinted box, thin border, text in `color`), `style.outlined` (background-colored box with a `color` border and text). Filled styles pick black or white text automatically. `style.*` is not `plotstyle.*`.
- `color`: `color.*` or `color.new(...)`, default `color.brand`, fixed per call; text color or box fill depending on style.
- `location`, `size` (default `size.md`), `offsetX`, `offsetY`: see Placement. Text uses the chart font; there is no font option.
- Each call keeps only its last 500 bars with text.
- Each `text` call counts toward the shared output limit. Text doesn't affect the price scale and shows no legend value.

## Placement (icon, text and labels)

- `location`: `location.abovebar` (default for `icon` and `text`; above the bar's high), `location.belowbar` (below the low), `location.top`, `location.bottom` (pane edges). In a separate pane (`overlay: false`), `abovebar` / `belowbar` are drawn at the pane top / bottom. `location.price` (at a point's price) exists only for `text.new` labels and is their default; in `icon` / `text` it throws `<api>: geçersiz location.*`. `location.absolute` is not available.
- `size`: `size.sm`, `size.md`, `size.lg`, `size.xl` = icons 12 / 16 / 24 / 32 px, text font 10 / 12 / 14 / 18 px.
- `offsetX` / `offsetY`: whole pixels from -50 to 50, default 0. Positive `offsetX` = right, positive `offsetY` = up, for every location. Pixel offsets, not bar offsets. For text and labels the whole box moves.

## color

Palette: `color.green`, `color.red`, `color.amber`, `color.brand`, `color.gray`, `color.white`, `color.black`, `color.blue`, `color.cyan`, `color.teal`, `color.lime`, `color.yellow`, `color.orange`, `color.purple`, `color.pink`, `color.slate`.

`color.new(base, transp)`: `base` is a palette member or another `color.new` result (its transparency is replaced); `transp` 0 (opaque) to 100 (invisible), rounded to an integer. Accepted by every output.

Defaults: `plot`, `icon`, `text` = `color.brand`; `hline` = `color.slate`; `fill` = `color.new(color.brand, 80)`; `plotcandle` body = `color.blue`, wick = body, no border; `background` and `barcolor` have no default (color required); lines and labels = `color.brand`; box `fill` = `color.new(color.brand, 85)`, box `stroke` = `color.brand`. Per-bar colors and `na` as a color: `plot`, `fill`, `background`, `plotcandle` (all three colors), `barcolor`; not `hline`, `icon`, `text`. Drawing colors change with `set_color` / `set_fill` / `set_stroke`; `na` is accepted only for a box's `fill` and `stroke`. Users can change colors in settings, except for per-bar plots, fills and backgrounds, `plotcandle`, `barcolor` and drawings. Colors are values: `const c = up ? color.green : color.red;`.

## chart.point

A position on the chart: a bar plus a price. Lines, boxes and labels are placed with points. Points can be created anywhere (also inside `if`).

- `chart.point.now(price = close)`: current bar. `chart.point.from_index(index, price)`: bar by `bar.index`. `chart.point.from_time(time, price)`: the bar containing `time` (ms). `chart.point.na`: the empty point.
- `price`: number, series (current value), numeric state or `na` (valid; drawings needing it are not drawn). Missing in `from_index` / `from_time`: `price gerekli`; wrong type: `price sayı olmalı`.
- `index`: whole number from 0 to 500 bars past the newest bar (`index tam sayı olmalı`, `index 0-N arası olmalı`). `bar.index - k` is negative on the first `k` bars: guard it (`bar.index >= k ? ... : chart.point.na`).
- `time` snaps to the containing bar's open time. Before the first bar: `zaman ilk mumdan önce`; more than 500 bars ahead: `zaman en fazla 500 bar ileride olabilir`. Future bars get estimated times (newest time + whole bar lengths, no session gaps).
- Fields (read-only): `index`, `time`, `price`. Assigning throws `Salt okunur alan; değiştirmek için set_* veya with_* kullanın`.
- Points never change; `p.with_price(price)`, `p.with_index(index)`, `p.with_time(time)` return a new point.
- `chart.point.na`: `na(chart.point.na)` is `true`, its fields are `na`, `with_price` on it returns `chart.point.na`. Drawings at it are not drawn.
- A point is not a number: arithmetic or `timeseries(p)` throws `chart.point sayıya çevrilemez; p.price kullanın`.

## Drawings: shared rules (line, box, label)

- Create, change and delete anywhere, including inside `if` and loops; not bound by the call-order rule.
- They live until deleted or pushed out by the limit. After the last bar, the drawings that still exist are drawn in their final state. Points may lie up to 500 bars in the future.
- Keep a drawing you change later in `state`: `const zone = state(na);` then `zone.set(box.new(...))`. `let` / `const` reset every bar.
- Fields are read-only (`myLine.width = 2` throws `Salt okunur alan; ...`). Change with `set_*`; each returns the drawing, so calls chain: `l.set_color(color.red).set_width(2)`. Setters validate like `*.new`.
- Every drawing: `d.copy()` (new drawing, counts toward the limit), `d.delete()` (twice does nothing), `d.deleted` (`true` after delete or removal by the limit), `line.delete(d)` / `box.delete(d)` / `text.delete(d)` (accept `na`), `line.all` / `box.all` / `text.all` (read-only JS array of existing drawings, oldest first).
- Limits: `max_lines_count`, `max_boxes_count`, `max_texts_count` in `indicator()`, 1–500, default 50. One more deletes the oldest of that kind (not an error).
- Empty drawing: `na` and deleted drawings. `set_*` does nothing and returns `na` (chains continue); number / color / text fields are `na`; point fields are `chart.point.na`; `deleted` is `true`; `copy()` is `na`; `delete()` does nothing; `price_at` is `na`.
- Still errors: wrong argument (`set_width("2")`), a method the kind doesn't have, a method detached from its drawing (`<api>: line üzerinde çağrılmalı`), a drawing used as a number (`line sayıya çevrilemez`).
- Not shown: a point is `chart.point.na` or a needed price is `na`; a label's text is empty; deleted.
- Lines change the price scale; boxes and labels don't. No legend value, no settings. Drawn on the price chart with `overlay: true`, otherwise in the indicator's pane.
- Can be stored in `state`, `array`, variables, objects and JS arrays; not in `timeseries`.

## line.new(first, second, { color?, width?, style?, extend? }) -> line

- `first`, `second`: chart points. `color`: `color.*` / `color.new`, default `color.brand`, no `na`. `width`: whole number 1–4, default 1.
- `style`: `line.style_solid` (default), `line.style_dotted`, `line.style_dashed`, `line.style_arrow_left` (arrowhead at `first`), `line.style_arrow_right` (at `second`), `line.style_arrow_both`.
- `extend`: `extend.none` (default), `extend.left` (beyond `first`), `extend.right` (beyond `second`), `extend.both`. Extended lines keep their slope; an extended vertical line spans the pane.
- Fields: `first`, `second`, `color`, `width`, `style`, `extend`, `deleted`. Compare with members: `l.style === line.style_dashed`.
- Setters: `set_first(point)`, `set_second(point)`, `set_color(color)`, `set_width(width)`, `set_style(style)`, `set_extend(extend)`.
- `l.price_at(index)`: price on the line's straight path at a bar index (may lie outside the two points; `extend` doesn't matter). `na` for a vertical, deleted or `na` line. Non-number: `price_at: index sayı olmalı`.
- No `linefill`, no polylines.

## box.new(top_left, bottom_right, { fill?, stroke?, width?, style? }) -> box

- `top_left`: left edge (its bar) and top (its price). `bottom_right`: right edge and bottom.
- `fill`: inside color or `na`, default `color.new(color.brand, 85)`. `stroke`: border color or `na`, default `color.brand`. `width`: border 1–4, default 1. `style`: `box.style_solid` (default), `box.style_dotted`, `box.style_dashed`.
- Fields: `top_left`, `bottom_right`, `left`, `right` (bar indexes), `top`, `bottom` (prices), `fill`, `stroke`, `width`, `style`, `deleted`.
- Setters: `set_top_left(point)`, `set_bottom_right(point)`, `set_left(index)`, `set_right(index)` (same rules as `from_index`), `set_top(price)`, `set_bottom(price)`, `set_fill(color)`, `set_stroke(color)`, `set_width(width)`, `set_style(style)`.
- No text inside boxes: add a label at a point inside the box.

## text.new(point, value?, { location?, size?, style?, color?, offsetX?, offsetY? }) -> label

A label: text at a chart point that can be moved, rewritten and deleted later (Pine's `label.new`). Looks like `text` output.

- `point`: chart point. `value`: string as is; number / series / numeric state as a number (empty number draws nothing); `na`, `""`, `null`, `undefined` or left out: label exists but shows nothing; boolean / object / array: `text.new: metin string olmalı, bar N`. At most 80 characters and 4 lines (`\n`).
- `location`: `location.price` (default; box centered on the price, `style.bubble` sits above it), `location.abovebar` / `location.belowbar` (above the high / below the low of the point's bar; price ignored, so `chart.point.from_index(i, na)` works; nothing on future bars), `location.top`, `location.bottom`. With `location.price`, an `na` price draws nothing.
- `size` default `size.md`; `style` default `style.outline` (all `style.*`); `color` default `color.brand`, no `na`; `offsetX` / `offsetY` -50..50.
- Fields: `point`, `text` (string, `""` when empty), `location`, `style`, `color`, `offsetX`, `offsetY`, `deleted`. No size field.
- Setters: `set_point(point)`, `set_text(value)`, `set_location(location)`, `set_size(size)`, `set_style(style)`, `set_color(color)`, `set_offsetX(x)`, `set_offsetY(y)`.
- `text` vs `text.new`: `text` is called on every bar for the current bar, fixed style, last 500 bars per call, color in settings. `text.new` is called only when needed, on any bar (also future), at a price, changeable, `max_texts_count` labels, no settings, no tooltip.
- Text messages from labels start with `text.new` or `set_text`.

## grid.new(position, rows, options?)

A dashboard: a table fixed to a corner, edge or the middle of the pane (Pine's `table`). One call describes the whole grid and returns nothing. It doesn't scroll with the bars and lets the mouse through.

Call it inside `if (bar.islast)`: only the last grid is shown, and building it on every bar wastes the run time.

- `position`: `position.top_left`, `top_center`, `top_right`, `middle_left`, `middle_center`, `middle_right`, `bottom_left`, `bottom_center`, `bottom_right`.
- `rows`: array of row arrays, built with plain JavaScript arrays and loops. `rows[r][c]` is row r, column c. Short rows are padded with empty cells. `[]` removes the grid at that position.
- A cell is a string, number, series (current value), numeric state, `na` (empty) or an object `{ text, color?, fill?, halign?, valign?, size?, colspan?, rowspan?, width?, height? }`. Numbers and series are formatted as `text` formats them, so round first: `rsi.toFixed(1)`.
- `color`: text color, default the theme text color. `fill`: cell background, default none.
- `halign`: `align.left`, `align.center` (default), `align.right`. `valign`: `align.top`, `align.middle` (default), `align.bottom`. `size`: `size.sm`, `size.md` (default), `size.lg`, `size.xl`.
- `colspan`, `rowspan`: whole numbers, default 1. The cells a merge covers are still written and ignored.
- `width`, `height`: 0–100, percent of the pane; 0 (default) fits the text. A column is as wide as its widest cell asks.
- Options: `fill` (background, default none), `stroke` (outer frame color, default none), `strokeWidth` 1–4, `innerStroke` (lines between cells, default none), `innerWidth` 1–4, `overlay` (default `false`; `true` draws on the price chart from a separate-pane indicator).
- One grid per pane and position in a script: the last call wins. Grids of different indicators at the same place stack. A grid larger than its pane is cut off.
- Limits: 100 rows, 40 columns, 4,000 cells across all grids of a script, cell text 80 characters and 4 lines. Going over is a script error, as are overlapping merges and spans past the last row or column.
- Not an output call: doesn't count toward the 100. A script with only a grid is valid. Not allowed inside `request.security`.

```js
//@version=1
indicator("Dashboard", { overlay: true });

const rsi = ta.rsi(close, 14);
const atr = ta.atr(14);

if (bar.islast)
  grid.new(position.top_right, [
    [{ text: "Signal", colspan: 2 }, ""],
    ["RSI", { text: rsi.toFixed(1), color: rsi > 70 ? color.red : color.green }],
    ["ATR", atr.toMintick()],
  ], { stroke: color.gray, innerStroke: color.new(color.gray, 60) });
```

Pine `table` to `grid`: `table.new(position.x, columns, rows, ...)` plus `table.cell(t, column, row, text, ...)` calls become one `grid.new` with `rows[row][column]` (note the swapped order). `bgcolor` -> `fill`, `frame_color` / `frame_width` -> `stroke` / `strokeWidth`, `border_color` / `border_width` -> `innerStroke` / `innerWidth`; cell `text_color` -> `color`, `bgcolor` -> `fill`, `text_halign` / `text_valign` -> `halign` / `valign`, `text_size` (`size.tiny` / `small` -> `size.sm`, `normal` -> `size.md`, `large` -> `size.lg`, `huge` -> `size.xl`); `table.merge_cells` -> `colspan` / `rowspan`; `table.delete` / `table.clear` -> `grid.new(position, [])`. There are no tooltips or font options.

## once(fn)

- `fn`: function with no parameters (`once: fonksiyon olmalı` otherwise). Runs once on bar 0; its result (number, string, object, JS array, `array`, `vec`, drawing) is returned on every bar.
- `once` itself is called unconditionally, in fixed order, like `state`.
- Inside `fn` (and inside `state(() => init)`), `ta.*`, `math.sum`, every output, `input.*`, `timeseries`, `state` and `once` throw `once içinde ta, plot, state veya input çağrılamaz` (`state içinde ...`). Plain JS, `math.*`, `date.*`, `timeframe.change`, `runtime.error`, `color.new`, `array`, points and drawings work.
- `once` vs `state`: `once` keeps the first result forever and is read directly; `state` holds what you last `.set` and is read with `.value`. Only `once` can create a `vec`.

## array

A list type (Pine's `array`) for lists kept in `state` across bars.

- `array.new(size = 0, initial = na)` (size 0–100,000), `array.from(values)` (JS array, `array`, or `vec`). Keep across bars: `const a = state(() => array.new());`, then use `a.value`. A kept array is the same object every bar; no need to `.set` again.
- Stores: numbers (non-finite becomes `na`), strings, booleans, `na` (`null` / `undefined` too), series / `ta.*` results / vecs as their current number, a state as its current value, points / drawings / other arrays as the object itself. Other values throw `<method>: değer sayı, metin, boolean, na, chart.point, çizim veya array olmalı`.
- Indexes: whole numbers; negative counts from the end (`get(-1)` is the last). `get`, `set`, `remove`, `percentrank` need an existing index (`index aralık dışında`); `insert` also accepts `size`. No `a[i]`.
- Change in place, return the array (chainable): `set(i, v)`, `push(v)`, `unshift(v)`, `insert(i, v)`, `clear()`, `reverse()`, `sort(direction?)`, `set_all(value, from?, to?)` (Pine's `array.fill`), `concat(other)`.
- Remove, return the element: `pop()`, `shift()` (`na` when empty), `remove(i)`.
- Read: `size`, `get(i)`, `includes(v)`, `indexof(v)`, `lastindexof(v)` (`-1` if none), `slice(start?, end?)`, `copy()`, `sort_indices(direction?)`, `join(separator = ",")` (`na` written `na`; only numbers, strings, booleans), `to_array()` (read-only JS array). No `first()` / `last()`: use `get(0)` / `get(-1)`.
- Sorting: `order.ascending` (default) or `order.descending`. Only numbers or only strings; `na` goes last. Errors: `yalnızca sayı veya metin sıralanabilir`, `karışık türler sıralanamaz`.
- Statistics (skip `na`, `na` if nothing left): `sum()`, `avg()`, `min()`, `max()`, `range()`, `median()`, `mode()` (smallest on ties), `variance(biased = true)`, `stdev(biased = true)`, `percentile(p)` (0–100, linear interpolation), `percentrank(i)`. Non-numbers throw `dizi yalnızca sayı içermeli`.
- `na` as an empty array: `size` 0, `includes` `false`, `indexof` / `lastindexof` -1, `join` `""`, `to_array` empty, other methods do nothing and return `na`.
- At most 100,000 elements (`<method>: en fazla 100000 eleman`). Usable anywhere. Not a series: can't go to `plot`, `ta.*`, `timeseries`; plot `a.get(-1)` or `a.avg()`.

## vec

A column of numbers, usually one per bar for the whole chart, computed in one step inside `once`.

- Created only inside `once` (`vec yalnızca once içinde oluşturulabilir`, also inside `state(() => ...)`); reading works anywhere. Immutable: every operation returns a new vec. At most 256 vecs per run (`En fazla 256 vec oluşturulabilir`, every intermediate counts), 100,000 values each.
- Create: `vec.from(source)` (price series `open`, `high`, `low`, `close`, `volume`, `hl2`, `hlc3`, `ohlc4`, `time`, or an `input.source` value; not computed series), `vec.of(values)` (JS array or `array`, booleans 1 / 0, non-numeric `na`), `vec.fill(length, value)`, `vec.range(length)` (0..length-1), `vec.where(condition, a, b)` (`a` where condition is non-zero and not `na`, else `b`). `length` 0–100,000.
- Element-wise with a same-length vec or a number: `add`, `sub`, `mul`, `div`, `gt`, `lt`, `ge`, `le`, `eq` (1 / 0), `neg()`, `abs()`. Errors: `vec uzunlukları eşleşmeli`, `vec veya sayı bekleniyor`.
- Windows (same warm-up as `ta.*`): `v.rolling(n).sum()` / `.mean()` / `.max()` / `.min()` / `.variance(biased = true)` / `.std(biased = true)`, `v.ema(n)`, `v.rma(n)`, `v.cumsum()`, `v.diff(k = 1)`, `v.shift(k = 1)`. `n` ≥ 1; `k` ≥ 0 (negative: `k 0 veya pozitif tam sayı olmalı (geleceğe bakılamaz)`).
- On the current bar a full-length vec acts like a series: in arithmetic, comparisons, `plot`, `ta.*`, `na(v)`, `timeseries(v)`, `state(v)`. Other lengths give `na`. No `v[n]`: use `v.shift(n)` in `once` or `timeseries(v)[n]`. In an `array` or `state` it is stored as its current number. As a string: `vec(N)`.
- Whole-vec reads: `length`, `last`, `at(i)` (negative from the end; `at: index aralık dışında`), `sum()`, `mean()`, `max()`, `min()`, `variance()`, `std()`, `slice(start?, end?)` (creates a vec, only in `once`), `to_array()`. These see every bar, including future ones, so values built from them repaint. Prefer current-bar values and windows for past-only logic.

## Chart context (read-only)

- `bar`: `index` (0 = oldest), `count`, `isfirst`, `islast`, `isconfirmed` (`false` only while the newest bar is forming), `time` (bar open time, ms), `time_close` (bar close time, ms; exact calendar months in `syminfo.timezone` for `"mo"` timeframes, `bar.time + timeframe.inSeconds * 1000` otherwise).
- `syminfo`: `ticker`, `description`, `mintick`, `pricescale` (`round(1 / mintick)`), `timezone` (exchange IANA timezone, e.g. `"America/New_York"`, `"Europe/Istanbul"`, default `"UTC"`).
- `timeframe`: members `chart`, `m1`, `m5`, `m15`, `m30`, `h1`, `h2`, `h4`, `d1`, `w1`, `w2`, `mo1` (timeframe values for `input.timeframe` and `request.security`, not strings), `multiplier` (15 for `15m`), `unit` (`"m"`, `"h"`, `"d"`, `"w"`, `"mo"`), `period` (`"15m"`, `"1d"`), `inSeconds`, `isintraday`, `isdaily`, `isweekly`, `ismonthly`, `change(period, tz?)` (`true` on bar 0 and when a new period starts in `tz ?? syminfo.timezone`; supports `"D"` / `"1D"`, `"W"` / `"1W"` (Monday start), `"M"` / `"1M"`, `"Y"` / `"1Y"`, `"Nm"` (1–1440), `"Nh"` (1–24); callable anywhere).

## request.security(symbol, timeframe, () => expression)

Reads the candles of another symbol or a higher timeframe and evaluates `expression` on them. Returns a read-only series (or an array of series) aligned to chart bars.

- `symbol`: a string, at most 40 characters. `US:AAPL` (US) and `BIST:THYAO` (Turkey) for stocks, ETFs and funds (prefix required, not case-sensitive); `BASE/QUOTE` for crypto (`BTC/USD`, `BTC/TRY`). Options, warrants, futures and indices are not supported. Use `syminfo.ticker` or `input.symbol("chart", ...)` for the chart's own instrument. Unknown ticker: `request.security: bilinmeyen sembol "X"`; failed load: `request.security: "X" verisi yüklenemedi`.
- `timeframe`: a `timeframe.*` member, never a string: `timeframe.chart`, `timeframe.m1`, `m5`, `m15`, `m30`, `h1`, `h2`, `h4`, `d1`, `w1`, `w2`, `mo1`. `timeframe.chart` is the chart's own timeframe. A timeframe lower than the chart's is a script error (`request.security: grafik zaman diliminden düşük zaman dilimi desteklenmiyor (X). ...`) that clears the indicator and shows a legend warning.
- `expression` is a **function** (`() => ta.sma(close, 20)`). A plain argument would be evaluated on the chart's candles first. On bar 0 it runs once per requested candle; later chart bars only look up the aligned result. It returns a number or an array of 1–16 numbers, with the same shape on every candle: `const sma = request.security(sym, tf, () => ta.sma(close, 20));` and `const [h, l] = request.security(sym, tf, () => [high, low]);`.
- Inside the function, `open` ... `time`, `bar`, `timeframe` and `syminfo` describe the requested data. `ta.*`, `math.*`, `timeseries`, `state` and `once` work. `plot` and every other output, drawings (`chart.point`, `line`, `box`, `text.new`), `input.*` and `request.security` throw `request.security içinde X çağrılamaz`. A chart `ta.*` result, `vec`, `state` or `timeseries` created outside and read inside throws `Başka bağlama ait seri/vec/state kullanılamaz`; create it inside. Captured variables keep their bar 0 value.
- Alignment: same timeframe uses the latest requested bar at or before the chart bar (forming bar included). Higher timeframe uses the last closed requested bar on every chart bar except the last, which uses the developing bar (it repaints, like Pine).
- Call it unconditionally, in the same order on every bar (a loop over a fixed list is fine), with the same symbol and timeframe on every bar (`request.security: sembol ve zaman dilimi her barda aynı olmalı, bar N`). Not allowed inside `once(fn)` or `state(() => ...)`.
- Limits: 10 different symbol and timeframe pairs per script (`request.security: en fazla 10 benzersiz sembol/zaman dilimi istenebilir`), 40,000 requested candles per run in total, up to 300 extra warm-up bars before the chart's first candle, 40 different series per chart. Requested series update live.
- Not supported yet: lower timeframes, symbols or timeframes that change per bar, nested requests, different inputs for two copies of the same script on one chart (both show the result from the first visible copy).

## date

Deterministic, timezone-aware timestamp helpers (replaces blocked `Date` / `Intl`; no wall-clock `now()`). Callable anywhere, including inside `if` and `once`. `ts` defaults to `bar.time` (accepts numbers, series like `time[1]`, numeric `state`, or `na`); `tz` defaults to `syminfo.timezone` and supports IANA timezones with DST (`"America/New_York"`, `"Europe/Istanbul"`, …) plus fixed offsets (`"UTC"`, `"GMT"`, `"UTC+3"`, `"UTC-5"`, `"UTC+05:30"`, within `±14:00`). Up to 16 distinct timezones per run (names ≤64 chars).

- `date.parts(ts?, tz?)` -> frozen `{ year, month, day, weekday, hour, minute, second, offset }` (`weekday` 0 = Sun … 6 = Sat; `offset` UTC offset in minutes; returns `na` if `ts` is `na`).
- `date.year(ts?, tz?)`, `date.month(ts?, tz?)`, `date.day(ts?, tz?)`, `date.weekday(ts?, tz?)`, `date.hour(ts?, tz?)`, `date.minute(ts?, tz?)`, `date.second(ts?, tz?)` -> number or `na`.
- `date.in_session(session, ts?, tz?)` -> boolean. `session` is `"HHMM-HHMM"` with optional Pine day filter `":1234567"` (`1` = Sun … `7` = Sat); `start <= t < end` (`2400` allowed as end), supports overnight wrap (e.g. `"2200-0600:23456"`). Returns `false` if `ts` is `na` or `start === end`.
- `date.format(ts, pattern, tz?)` -> string using tokens `YYYY`/`yyyy`, `MM`, `DD`/`dd`, `HH`, `mm`, `ss` (pattern and output ≤80 chars; `""` if `ts` is `na`).

## runtime.error(message)

Halts execution immediately on the current bar and surfaces `message` (with bar index and line number) as a script error. Callable anywhere (inside `if`, top-level, or `once`). `message` must be a string (non-strings throw `runtime.error: mesaj metin olmalı`); control characters are collapsed to spaces, trimmed, and truncated to 2,000 characters; blank strings default to `"Script durduruldu"`.

## ta.*

Each function returns a read-only series (use `[n]`) unless noted. `source` accepts a series, a numeric expression or a full-length `vec`; `length` is a whole number >= 1. Every call follows the call-order rule.

- Built-in series (no call): `ta.tr`, `ta.accdist`, `ta.obv`, `ta.pvt`, `ta.nvi`, `ta.pvi`, `ta.iii`, `ta.wad`, `ta.wvad`.
- Moving averages: `sma(source, length)`, `ema`, `rma`, `wma`, `swma(source)`, `hma`, `alma(source, length, offset, sigma)`, `vwma`, `vwap(source = hlc3, anchor = timeframe.change("D"))` (resets cumulative PV and volume on bar 0 and whenever `anchor` is truthy; `na` while cumulative volume is 0), `linreg(source, length, offset = 0)`.
- Range and statistics: `highest` / `max(source, length)`, `lowest` / `min`, `highestbars`, `lowestbars` (0 or negative offset), `range`, `stdev(source, length, biased = true)`, `variance(..., biased = true)`, `dev`, `median`, `mode`, `percentrank`, `percentile_linear_interpolation(source, length, percentage)`, `percentile_nearest_rank(source, length, percentage)`, `correlation(source1, source2, length)`, `cum(source)`, `change(source, length = 1)`, `mom(source, length = 1)`, `roc(source, length = 1)`.
- Oscillators and volatility: `rsi(source, length)`, `cci`, `cmo`, `cog`, `mfi`, `stoch(source, high, low, length)`, `tsi(source, shortLength, longLength)`, `wpr(length)`, `atr(length)`, `bbw(source, length, mult = 2)`, `kcw(source, length, mult = 1.5, useTrueRange = true)`, `sar(start = 0.02, inc = 0.02, max = 0.2)`.
- Multiple outputs (destructure every bar): `bb(source, length, mult = 2)` -> `[middle, upper, lower]`; `kc(source, length, mult = 1.5, useTrueRange = true)` -> `[middle, upper, lower]`; `macd(source, fast = 12, slow = 26, signal = 9)` -> `[macd, signal, histogram]`; `dmi(length, adxSmoothing = length)` -> `[+DI, -DI, ADX]`; `supertrend(factor = 3, atrLength = 10)` -> `[supertrend, direction]` (direction -1 = uptrend, 1 = downtrend).
- Events returning a plain boolean (no `[n]`): `cross(a, b)`, `crossover(a, b)`, `crossunder(a, b)`, `rising(source, length = 1)`, `falling(source, length = 1)`. Keep their history with `timeseries(cond ? 1 : 0)`.
- Events returning a series: `barssince(condition)`, `valuewhen(condition, source, occurrence = 0)`, `pivothigh(source, leftBars, rightBars)`, `pivotlow(...)` (reported `rightBars` bars after the pivot, `na` otherwise).
- Warm-up: window functions return `na` until `length` valid values exist; `na` inputs are skipped; `ema` / `rma` carry over an `na` bar. `alma`, `linreg`, `swma`, `percentrank`, `percentile_linear_interpolation`, `change`, `mom`, `roc` return `na` if any value in their window is missing.
- Not available: `ta.pivot_point_levels`.

## math.*

Use `math`, not `Math`. Constants: `math.pi`, `math.e`, `math.phi`, `math.rphi`. Functions: `abs`, `sign`, `floor`, `ceil`, `round(x, precision = 0)`, `round_to_mintick(x)`, `sqrt`, `pow(x, y)`, `exp`, `log`, `log10`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `todegrees`, `toradians`, `max(...)` / `min(...)` (`na` if any argument is missing), `avg(...)` (ignores missing), `sum(source, length)` (rolling sum; follows the call-order rule), `random(min = 0, max = 1)` (changes on every run). All except `math.sum` may be used inside conditions.

## Not available

Rejected before execution (syntax keywords): `throw` (use `runtime.error(message)`), `try` / `catch` / `finally`, `async` / `await`, `yield` / `function*`, `new` (use `color.new` / `line.new` / `box.new` / `text.new` / `array.new` / `vec.*`), `class` / `extends` / `super`, `this`, `with`, `debugger`, `import` / `export`.

Throws `X kullanılamıyor`: `Error`, `TypeError`, `RangeError`, `ReferenceError`, `SyntaxError`, `URIError`, `EvalError`, `AggregateError`, `InternalError` (use `runtime.error`), `NaN` (use `na`), `Infinity` (use `Number.MAX_VALUE`), `Math` (use `math`), `isNaN` / `isFinite` (use `na(x)`), `parseInt` / `parseFloat` (use `+value` / `Number(value)`), `Date` / `performance` / `Intl` (use `date.*`, `time`, `bar.time`, `bar.time_close`, `syminfo.timezone`, `timeframe`), `Map`, `Set`, `WeakMap`, `WeakSet`, `WeakRef`, `FinalizationRegistry` (use objects, JS arrays and `array`), `console` / `print` (plot or text the value), `String` / `Boolean` (use `"" + v`, `!!v`), `JSON`, `RegExp`, `Symbol`, `BigInt`, URI helpers, `escape` / `unescape`, `Promise`, `queueMicrotask`, timers, `fetch`, `XMLHttpRequest`, `WebSocket`, `Request`, `Response`, `Headers`, `eval`, `Function`, `fn.constructor`, `(0).constructor`, `globalThis`, `window`, `self`, `document`, `navigator`, `importScripts`, `Proxy`, `Reflect`, `ArrayBuffer`, `SharedArrayBuffer`, `DataView`, `Atomics`, typed arrays (use JS arrays, `array` or `vec`).

Pine names that differ: `bgcolor` -> `background`; `plot.style_stepline` -> `plotstyle.stepline`; `time_close` -> `bar.time_close`; `year` / `month` / `dayofmonth` / `dayofweek` / `hour` / `minute` / `second` -> `date.*`; `time(tf, session)` -> `date.in_session`; `str.tostring(x, format.mintick)` -> `x.toMintick()`, `str.tostring(x, "#.##")` -> `x.toFixed(2)`; `str.format_time` -> `date.format`; `label.new` / `label.delete` / `label.all` / `max_labels_count` -> `text.new` / `text.delete` / `text.all` / `max_texts_count`; `yloc.*` -> `location.price` / `abovebar` / `belowbar` in `text.new`; `line.get_price(l, x)` -> `l.price_at(x)`; `line.get_x1(l)`, `box.get_top(b)` ... -> fields `l.first.index`, `b.top`; `line.set_xy1(l, x, y)` -> `l.set_first(chart.point.from_index(x, y))`; `box.set_bgcolor` / `box.set_border_color` -> `set_fill` / `set_stroke`; `array.fill` -> `set_all`; `array.first` / `array.last` -> `get(0)` / `get(-1)`; `array.new_float` ... -> `array.new(size, initial)`; `var x = ...` -> `const x = state(...)` (or `once` for a one-time calculation).

Not supported yet: `location.absolute` for `icon` / `text` (use a label with `location.price`), per-bar colors for `hline` / `icon` / `text`, hex / `color.rgb` / gradient colors, gradient fills, `linefill`, polylines, label tooltips, text inside boxes, settings for drawings, `matrix`, `map`, `plotchar`, `plotarrow`, `plotbar`, `print`, bar `offset` for `plot` / `plotcandle` / `icon` / `text` (only `background` and `barcolor` have `offset`; labels can sit on any bar), a font option for text and labels, `input.session` / `input.color`, `ta.pivot_point_levels`, timeframes lower than the chart's, requests that change per bar or nest, strategies, orders, alerts.

## Limits

| Limit | Value |
| --- | --- |
| Outputs | at least 1 `plot`, `hline`, `icon`, `text`, `background`, `plotcandle` or `barcolor`, a grid, or a line, box or label (with text) left after the last bar |
| Grids | 100 rows, 40 columns, 4,000 cells across all grids of a script, cell text 80 characters and 4 lines |
| Output calls | 100 in total across `plot`, `hline`, `icon`, `text`, `fill`, `background`, `plotcandle`, `barcolor` |
| `plotcandle` calls | 4 (part of the 100) |
| `offset` (`background`, `barcolor`) | integers -500..500 bars |
| `showLast` (`fill`, `background`, `plotcandle`, `barcolor`) | integer ≥ 1 |
| Text value | 80 characters, 4 lines; last 500 bars per call |
| Inputs | 100; `input.string` options: 32 × 64 characters |
| Titles | 1–80 characters (`shorttitle` 40) |
| `linewidth` | 1–4 |
| Lines / boxes / labels kept | `max_lines_count` / `max_boxes_count` / `max_texts_count`: 1–500, default 50 each |
| Line and box `width` | 1–4 |
| Chart points | bar 0 up to 500 bars after the newest bar |
| `array` | 100,000 elements |
| `vec` | 256 per run, 100,000 values each, only inside `once` |
| `request.security` | 10 different symbol and timeframe pairs per script, 40,000 requested candles per run, array results of 1–16 values |
| Timezones | 16 distinct timezones per run (names ≤64 characters) |
| `date.format` | pattern and output ≤80 characters |
| `runtime.error` | message ≤2,000 characters |
| `offsetX`, `offsetY` | integers -50..50 |
| Transparency | 0–100 (`color.new`) |
| Bars / code / memory | 20,000 bars, 64 KB, 64 MB |
| Run time | about 3 seconds for all bars |

## Common errors

| Error | Fix |
| --- | --- |
| `Script ilk satırda //@version=1 ile başlamalı` | Put `//@version=1` alone on the first line |
| `Script sürümü desteklenmiyor: N (yalnızca 1)` | Use `//@version=1` |
| `En az bir plot, hline, icon, text, background, plotcandle, barcolor, line, box, text.new veya grid.new gerekli` | Add an output, or keep a drawing (label with text) alive |
| `koşullu çağrı, bar N` | Move the call out of the condition; keep the order fixed |
| `once içinde ta, plot, state veya input çağrılamaz` / `state içinde ...` | Call it outside the `once` / lazy `state` function; use vec methods inside `once` |
| `once: fonksiyon olmalı` | `once(() => ...)` |
| `Salt okunur alan; değiştirmek için set_* veya with_* kullanın` | Use `set_*` on drawings, `with_*` on points |
| `indicator() ilk çağrı olmalı` / `indicator() yalnızca bir kez çağrılabilir` | One `indicator` call, first |
| `NaN kullanılamıyor, boş değer için na kullanın` / `Infinity kullanılamıyor` | Use `na` / a large number |
| `Number.constructor kullanılamıyor` / `Function kullanılamıyor` | Don't use `.constructor` |
| `<api>: seçenekler nesne olmalı` | Pass an options object |
| `<api>: bilinmeyen seçenek X` | Fix the option name |
| `<api>: X tanımsız` | Fix the misspelled member or omit the option |
| `<api>: başlık 1-80 karakter` | Title length 1–80 |
| `<api>: color color.* üyesi olmalı` | Use `color.*` / `color.new`, not hex; `na` color only for `plot`, `fill`, `background`, `plotcandle`, `barcolor` and box `fill` / `stroke`; `background` / `barcolor` need a color |
| `color.new: transp 0-100 arası sayı olmalı` | Transparency 0–100 |
| `plot: style plotstyle üyesi olmalı` / `plot: geçersiz style` | Use `plotstyle.*` |
| `plot: linewidth 1-4` / `hline: linewidth 1-4` | Use 1–4 |
| `hline: price sonlu bir sayı olmalı` | Pass a finite number |
| `hline: price her barda aynı olmalı, bar N` | Use a literal or input; `plot` moving values |
| `hline: linestyle hline.style_* üyesi olmalı` / `hline: geçersiz linestyle` | Use `hline.style_*` |
| `hline: display display.* üyesi olmalı` / `hline: geçersiz display` | Use `display.all` / `display.none` |
| `hline: editable boolean olmalı` | Use `true` / `false` |
| `fill: ilk argüman plot() veya hline() sonucu olmalı` (or `ikinci argüman`) | Pass a handle returned by `plot` / `hline`, after that call |
| `fill: iki farklı plot veya hline gerekli` | Two different handles |
| `fill: plot/hline her barda aynı olmalı, bar N` | Same handles every bar |
| `<api>: showLast pozitif tam sayı olmalı` (`fill`, `background`, `plotcandle`, `barcolor`) | Whole number ≥ 1 |
| `<api>: offset -500..500 arası tam sayı olmalı` (`background`, `barcolor`) | Integer -500..500 |
| `background: editable boolean olmalı` | Use `true` / `false` |
| `fill: fillgaps boolean olmalı` / `fill: editable boolean olmalı` | Use `true` / `false` |
| `<api>: shape.* üyesi olmalı` (also `location.*`, `size.*`, `style.*`) | Use the member of that group |
| `<api>: offsetX -50..50 arası tam sayı olmalı` | Integer -50..50 |
| `text: metin string olmalı, bar N` | Pass a string, number or `na` |
| `text: metin en fazla 80 karakter, bar N` / `text: en fazla 4 satır, bar N` | Shorten the text |
| `text: geçersiz karakter, bar N` | Only `\n` as a control character (labels: `text.new: ...` / `set_text: ...`) |
| `icon: geçersiz location.*` / `text: geçersiz location.*` | `location.price` only in `text.new` |
| `<api>: chart.point bekleniyor` | Pass a `chart.point.*` point, not a price or object |
| `<api>: index tam sayı olmalı` / `<api>: index 0-N arası olmalı` | Whole bar index from 0 to 500 past the newest bar; guard `bar.index - k` |
| `<api>: time sayı olmalı` / `zaman ilk mumdan önce` / `zaman en fazla 500 bar ileride olabilir` | Time in ms inside the allowed range |
| `<api>: price gerekli` / `<api>: price sayı olmalı` | Pass a number, series or `na` |
| `chart.point sayıya çevrilemez; p.price kullanın` / `line sayıya çevrilemez` (`box`, `text`, `array`) | Use a field or value, not the object, in arithmetic, `plot`, `timeseries`, `ta.*` |
| `<api>: line üzerinde çağrılmalı` (`box`, `text`, `chart.point`, `array`, `vec`) | Call methods on the object; pass the expected type |
| `<api>: width 1-4 arası tam sayı olmalı` | Line / box width 1–4 |
| `<api>: line.style_* üyesi olmalı`, `box.style_* üyesi olmalı`, `extend.* üyesi olmalı`, `order.* üyesi olmalı` (or `geçersiz ...`) | Use the member of that group |
| `price_at: index sayı olmalı` | Pass a bar index |
| `indicator: max_lines_count 1-500 arası tam sayı olmalı` (`max_boxes_count`, `max_texts_count`) | Whole number 1–500 |
| `array.new: boyut 0 veya pozitif tam sayı olmalı` / `array.from: dizi, array veya vec bekleniyor` | Valid size / source |
| `<api>: değer sayı, metin, boolean, na, chart.point, çizim veya array olmalı` | Store supported values only |
| `<api>: index aralık dışında` | Check `size`; negative counts from the end |
| `<api>: yalnızca sayı veya metin sıralanabilir` / `karışık türler sıralanamaz` / `dizi yalnızca sayı içermeli` | One numeric (or string) type per array |
| `percentile: yüzde 0-100 arası olmalı` / `join: ayraç metin olmalı` / `join: yalnızca sayı, metin veya boolean birleştirilebilir` | Valid arguments |
| `<api>: en fazla 100000 eleman` | Remove old elements as you add |
| `vec yalnızca once içinde oluşturulabilir` | Move vec creation into `once` |
| `vec.from: fiyat serisi bekleniyor (...)` / `vec.of: dizi veya array bekleniyor` | Price series / list |
| `<api>: uzunluk 0-100000 arası tam sayı olmalı` / `length pozitif tam sayı olmalı` / `k 0 veya pozitif tam sayı olmalı (geleceğe bakılamaz)` | Valid lengths; no look-ahead |
| `<api>: vec uzunlukları eşleşmeli` / `vec veya sayı bekleniyor` | Same-length vecs or numbers |
| `En fazla 256 vec oluşturulabilir` | Fewer intermediate vecs |
| `En fazla 100 çıktı (plot, hline, icon, text, fill, background, plotcandle, barcolor)`, `plotcandle: en fazla 4 çağrı`, `En fazla 100 girdi` | Stay within limits |
| `input.source geçersiz kaynak` | Default must be a price series (not `time`) |
| `input.symbol: geçersiz sembol; ...` | Default must be `"chart"`, `US:TICKER`, `BIST:TICKER` or `BASE/QUOTE` |
| `input.timeframe: timeframe.* üyesi olmalı` | Default must be a `timeframe.*` member, not a string |
| `request.security: ifade fonksiyon olmalı` | Pass an arrow function: `() => close` |
| `request.security: timeframe.* üyesi olmalı` | Use `timeframe.d1`, `timeframe.h4` ... not strings |
| `request.security: grafik zaman diliminden düşük zaman dilimi desteklenmiyor (X)` | Request the chart's timeframe or a higher one |
| `request.security içinde X çağrılamaz` | No outputs, `input`, drawings or `request.security` inside the function |
| `Başka bağlama ait seri kullanılamaz` | Don't read chart series, `vec` or `state` inside the function; create them inside |
| `request.security: bilinmeyen sembol "X"` / `"X" verisi yüklenemedi` | Check the ticker (`US:`, `BIST:`, `BASE/QUOTE`); load failures are temporary |
| `ta: geçersiz length, bar N` | Whole number >= 1 |
| `Seri salt okunur` | Don't assign to read-only series; use `timeseries()` for writable history |
| `Serilerde yalnızca [0] yazılabilir` | Write only the current bar of a `timeseries()` with `.set(v)` or `[0] = v` |
| `throw kullanılamıyor; hata vermek için runtime.error(mesaj) kullanın` | Use `runtime.error(message)` |
| `try/catch/finally kullanılamıyor`, `async/await kullanılamıyor`, `yield kullanılamıyor`, `Generator (function*) kullanılamıyor`, `new kullanılamıyor`, `class kullanılamıyor`, `this kullanılamıyor`, `with kullanılamıyor`, `debugger kullanılamıyor`, `import/export kullanılamıyor` | Blocked JavaScript syntax; use plain objects, arrow functions, `*.new()` methods and explicit checks |
| `runtime.error: mesaj metin olmalı` | Pass a string to `runtime.error` |
| `<api>: saat dilimi geçerli metin olmalı` / `geçersiz saat dilimi X` / `en fazla 16 saat dilimi kullanılabilir` | Pass a valid IANA or `UTC±H` timezone (≤16 distinct per run) |
| `<api>: zaman damgası sayı olmalı` | Pass a numeric timestamp (`bar.time`, `time[1]`) or `na` |
| `date.in_session: seans HHMM-HHMM biçiminde olmalı` / `geçersiz seans X` / `geçersiz saat aralığı X` | Use `HHMM-HHMM` with optional `:1234567` |
| `date.format: biçim en fazla 80 karakter metin olmalı` / `çıktı en fazla 80 karakter` | Keep format pattern and result ≤80 characters |
| `timeframe.change: periyot metin olmalı` / `geçersiz periyot X` | Use `"D"`, `"W"`, `"M"`, `"Y"`, `"Nm"` (1–1440) or `"Nh"` (1–24) |
| `X kullanılamıyor` | Feature or `*Error` constructor not available |
| `Script 3 sn içinde tamamlanamadı` | Shorten loops; prefer `ta.*` |

## Canonical template

```js
//@version=1

indicator("Trend Signals", { shorttitle: "TS", overlay: true });

const fastLength = input.int(9, "Fast length", { min: 1, max: 500 });
const slowLength = input.int(21, "Slow length", { min: 2, max: 500 });
const src = input.source(close, "Source");

const fastValue = ta.ema(src, fastLength);
const slowValue = ta.ema(src, slowLength);
const bullish = fastValue > slowValue;
const buy = ta.crossover(fastValue, slowValue);
const sell = ta.crossunder(fastValue, slowValue);

const fast = plot(fastValue, "Fast", { color: bullish ? color.green : color.red, linewidth: 2 });
const slow = plot(slowValue, "Slow", { color: color.gray, style: plotstyle.dashed });
fill(fast, slow, bullish ? color.new(color.green, 85) : color.new(color.red, 85), "Cloud");
icon(buy, "Buy", { shape: shape.arrow_up, location: location.belowbar, color: color.green });
icon(sell, "Sell", { shape: shape.arrow_down, location: location.abovebar, color: color.red });
text(buy ? "" + math.round_to_mintick(close) : na, "Buy price", {
  location: location.belowbar,
  size: size.sm,
  style: style.text,
  color: color.green,
  offsetY: -16,
});
```

## Example: oscillator with levels, zones and labels

```js
//@version=1

indicator("RSI Zones", { shorttitle: "RSI", overlay: false });

const length = input.int(14, "Length", { min: 1 });
const upperLevel = input.int(70, "Overbought", { min: 50, max: 100 });
const lowerLevel = input.int(30, "Oversold", { min: 0, max: 50 });

const rsiValue = ta.rsi(close, length);

const rsi = plot(rsiValue, "RSI", { color: color.purple, linewidth: 2 });
const upper = hline(upperLevel, "Overbought", { color: color.red });
hline(50, "Middle", { linestyle: hline.style_dotted, editable: false });
const lower = hline(lowerLevel, "Oversold", { color: color.green });
fill(upper, lower, color.new(color.purple, 92), "Neutral band");
fill(rsi, upper, rsiValue > upperLevel ? color.new(color.red, 60) : na, "Overbought zone");
text(ta.crossover(rsiValue, lowerLevel) ? "Buy\n" + math.round(rsiValue, 1) : na, "Buy label", {
  location: location.bottom,
  style: style.bubble,
  color: color.green,
});
```

## Example: dropdown input and per-bar histogram colors

```js
//@version=1

indicator("MA Selector", { overlay: false });

const maType = input.string("EMA", "MA type", { options: ["SMA", "EMA", "WMA"] });
const length = input.int(20, "Length", { min: 1 });

const sma = ta.sma(close, length);
const ema = ta.ema(close, length);
const wma = ta.wma(close, length);
const ma = maType === "SMA" ? sma : maType === "WMA" ? wma : ema;
const distance = close - ma;

plot(distance, "Distance", {
  color: distance >= 0 ? color.green : color.new(color.red, 30),
  style: plotstyle.histogram,
});
hline(0, "Zero", { linestyle: hline.style_dotted, editable: false });
```

## Example: background, candles and bar colors

```js
//@version=1

indicator("Trend dashboard", { shorttitle: "TD", overlay: true });

const smoothing = input.int(8, "Smoothing", { min: 1 });
const trendLength = input.int(50, "Trend length", { min: 2 });

const o = ta.ema(open, smoothing);
const h = ta.ema(high, smoothing);
const l = ta.ema(low, smoothing);
const c = ta.ema(close, smoothing);
const trend = ta.ema(close, trendLength);
const up = close > trend;
const flip = ta.cross(close, trend);
const pivotHigh = ta.pivothigh(high, 5, 5);

background(na(trend) ? na : up ? color.new(color.green, 92) : color.new(color.red, 92), "Trend zone");
background(na(pivotHigh) ? na : color.new(color.orange, 75), "Pivot high", { offset: -5, editable: false });
plotcandle(o, h, l, c, "Smoothed", {
  color: c >= o ? color.new(color.green, 30) : color.new(color.red, 30),
  wickcolor: color.gray,
  bordercolor: c >= o ? color.green : color.red,
});
barcolor(flip ? color.yellow : na, "Trend change", { showLast: 500 });
icon(flip && up, "Trend up", { shape: shape.trending_up, location: location.belowbar, color: color.green });
icon(flip && !up, "Trend down", { shape: shape.trending_down, location: location.abovebar, color: color.red });
```

## Example: drawings, arrays and a last-value label

```js
//@version=1

indicator("Swing map", { overlay: true, max_lines_count: 20, max_boxes_count: 10 });

const pivotBars = input.int(5, "Pivot bars", { min: 1, max: 50 });

const ph = ta.pivothigh(high, pivotBars, pivotBars);
const pl = ta.pivotlow(low, pivotBars, pivotBars);
const zoneTop = ta.highest(high, pivotBars * 2 + 1);

const resistance = state(na);
const swingHighs = state(() => array.new());
const tag = state(() => text.new(chart.point.now(), "", { style: style.pill, color: color.blue }));

if (!na(ph)) {
  resistance.value.set_extend(extend.none).set_style(line.style_dotted);
  resistance.set(
    line.new(chart.point.from_index(bar.index - pivotBars, ph), chart.point.now(ph), {
      color: color.red,
      width: 2,
      extend: extend.right,
    })
  );
  swingHighs.value.push(ph);
  if (swingHighs.value.size > 20) swingHighs.value.shift();
}

if (!na(pl))
  box.new(chart.point.from_index(bar.index - pivotBars * 2, zoneTop), chart.point.now(pl), {
    fill: color.new(color.green, 88),
    stroke: color.green,
    style: box.style_dashed,
  });

const level = resistance.value.price_at(bar.index);
icon(ta.crossover(close, level), "Breakout", { shape: shape.arrow_up, location: location.belowbar, color: color.green });
plot(swingHighs.value.median(), "Median swing high", { color: color.orange, style: plotstyle.dotted });
tag.value.set_point(chart.point.from_index(bar.index + 3, close)).set_text("Last " + math.round_to_mintick(close));
```

## Example: whole-history bands with once and vec

```js
//@version=1

indicator("Fast bands", { overlay: true });

const length = input.int(20, "Length", { min: 1 });
const mult = input.float(2, "Multiplier", { step: 0.1 });

const bands = once(() => {
  const c = vec.from(close);
  const mid = c.rolling(length).mean();
  const dev = c.rolling(length).std();
  return { mid, upper: mid.add(dev.mul(mult)), lower: mid.sub(dev.mul(mult)) };
});

plot(bands.mid, "Basis", { color: color.orange });
const upper = plot(bands.upper, "Upper", { color: color.blue });
const lower = plot(bands.lower, "Lower", { color: color.blue });
fill(upper, lower, color.new(color.blue, 92), "Band");
```

## Example: session VWAP, step line and `runtime.error`

```js
//@version=1

indicator("Session VWAP", { shorttitle: "SVWAP", overlay: true });

if (!timeframe.isintraday) {
  runtime.error("Session VWAP requires an intraday chart.");
}

const session = input.string("0930-1600:23456", "Session");
const tz = input.string("America/New_York", "Timezone", {
  options: ["America/New_York", "Europe/Istanbul", "UTC"],
});

const inSession = date.in_session(session, bar.time, tz);
const wasInSession = timeseries(inSession ? 1 : 0);
const sessionStart = inSession && nz(wasInSession[1]) === 0;

const vwap = ta.vwap(hlc3, sessionStart);
const dayOpen = state(na);
if (timeframe.change("D", tz)) dayOpen.set(open);

background(inSession ? color.new(color.blue, 94) : na, "Session");
plot(inSession ? vwap : na, "VWAP", { color: color.cyan, linewidth: 2 });
plot(dayOpen, "Day Open", { color: color.amber, style: plotstyle.stepline });
text(sessionStart ? date.format(bar.time, "HH:mm", tz) : na, "Session open", {
  location: location.bottom,
  size: size.sm,
  color: color.slate,
});
```

## Example: higher-timeframe trend with `request.security`

```js
//@version=1
indicator("Higher timeframe trend", { shorttitle: "HTF", overlay: true });

const sym = input.symbol("chart", "Symbol");
const tf = input.timeframe(timeframe.d1, "Timeframe");
const length = input.int(50, "Length", { min: 1, max: 500 });

// The function runs on the requested candles, not the chart's
const ma = request.security(sym, tf, () => ta.ema(close, length));
const [h, l] = request.security(sym, tf, () => [high, low]);

plot(ma, "HTF EMA", { color: color.blue, linewidth: 2 });
plot(h, "HTF high", { color: color.green });
plot(l, "HTF low", { color: color.red });
```

## Checklist

- [ ] `//@version=1` alone on the first non-empty line
- [ ] `indicator()` at most once, first
- [ ] All `input.*`, `timeseries`, `state`, `once`, `ta.*`, `math.sum`, `request.security`, `plot`, `hline`, `fill`, `background`, `plotcandle`, `barcolor`, `icon`, `text` unconditional, fixed order
- [ ] `timeseries()` values are written (`.set()` / `[0] =`) before being read by `ta.*` or outputs; unset bars stay `na`
- [ ] At least one `plot` / `hline` / `icon` / `text` / `background` / `plotcandle` / `barcolor`, or a line / box / label with text left after the last bar; ≤100 output calls in total, ≤4 `plotcandle`; ≤100 inputs; ≤16 distinct timezones
- [ ] Empty values are `na`; no `NaN` / `Infinity`; checks use `na(x)`
- [ ] `hline` price is a literal or input
- [ ] `fill` gets `plot` / `hline` handles from earlier calls; color conditions compare values, not handles
- [ ] Colors are `color.*` / `color.new`; only `plot`, `fill`, `background`, `plotcandle`, `barcolor` colors vary per bar or take `na`; a box's `fill` / `stroke` may be `na`
- [ ] `background` / `barcolor` `offset` is an integer -500..500 (fixed, not from an input); `showLast` ≥ 1
- [ ] Each option uses its own member group; no strings for enum options; `location.price` only in `text.new`
- [ ] Drawings get chart points; drawings changed later live in `state(na)`; fields changed with `set_*` / `with_*`, never assigned; widths 1–4; `max_*_count` 1–500; points between bar 0 and 500 bars after the newest (guard `bar.index - k`)
- [ ] `vec` only inside `once`; no `ta.*`, outputs, `input`, `timeseries`, `state`, `once` inside `once(fn)` / `state(() => ...)`; whole-vec reads only where repainting is intended
- [ ] Lists kept across bars use `state(() => array.new())`, ≤100,000 elements; `set_all` not `fill`; `get(-1)` not `last()`
- [ ] Offsets are integers -50..50; text ≤80 characters, ≤4 lines
- [ ] Options are objects, only documented keys, no `undefined` values
- [ ] Titles and options don't depend on inputs
- [ ] `math`, not `Math`; `date.*`, not `Date` / `Intl`; `runtime.error(message)`, not `throw` / `Error`; no `try` / `catch`, `new`, `class`, `this`, `async` / `await`, `yield`, `JSON`, `fetch`, `Promise`, `console`, `Map`, `Set`
- [ ] Multi-output `ta.*` destructured; boolean `ta.*` used as conditions
