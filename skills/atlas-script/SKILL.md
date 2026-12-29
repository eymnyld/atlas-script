---
name: atlas-script
description: Write, debug or port custom indicators to AtlasScript v1 for Midas Atlas charts. Use for AtlasScript, Midas Atlas indikatörleri, koşullu çağrı errors and Pine Script conversions targeting Atlas.
---

# AtlasScript v1

Respond in the user's language. For code requests return one complete JavaScript block ready for the Atlas editor. For reviews explain the failing rule and show the corrected code. Keep the user's settings, titles and visual placement unless a change is needed.

1. Identify the series, lookback, pane, signal timing and visible output. State consequential assumptions. When porting, flag unsupported behavior instead of inventing equivalents.
2. Read the relevant sections of [Atlas v1 reference](references/atlas-v1.md) before choosing signatures, options and limits. Start with Canonical template for overlays or Example: oscillator for a separate pane.
3. Write the version line, indicator, inputs, calculations and outputs in that order. Check the first bar, missing history, zero denominators and whether the current bar can change the signal.
4. Apply the checklist below. Distinguish static review from execution in Atlas.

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
