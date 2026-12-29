# AtlasScript v1 · Midas Atlas

Midas Atlas grafiklerinde özel indikatör yazmak, Pine Script kodunu uyarlamak ve hataları açıklamak için bir Agent Skill. Türkçe veya İngilizce isteğini yaz, üretilen kodu Atlas editöründe dene.

An independent Agent Skill for writing, porting and debugging Midas Atlas indicators. It includes a [language reference and examples](skills/atlas-script/references/atlas-v1.md) and a [review checklist](skills/atlas-script/SKILL.md). It has no account connection or trading tools. Verify generated scripts in the Atlas editor.

## Kurulum / Installation

**Codex** — Run in a terminal.

```sh
codex plugin marketplace add eymnyld/atlas-script
codex plugin add atlas-script@atlas-tools
```

**Claude Code** — Run inside Claude Code.

```text
/plugin marketplace add eymnyld/atlas-script
/plugin install atlas-script@atlas-tools
```

**Agent Skills** — Copy the entire [atlas-script](skills/atlas-script) folder into your agent's skills directory. Keep the references folder alongside SKILL.md.

## Örnekler / Examples

> $atlas-script Midas Atlas için 9 ve 21 EMA çiz. Hızlı ortalama yavaş ortalamayı yukarı kestiğinde mumun altına bir ok koy.

> Debug the conditional call error in my AtlasScript. Preserve the plot titles and explain what happens on the first bar.

A minimal overlay you can paste into Atlas:

```js
//@version=1
indicator("EMA 21", { overlay: true });
const lengthEMA = input.int(21, "Period", { min: 1, max: 500 });
const averageEMA = ta.ema(close, lengthEMA);
plot(averageEMA, "EMA");
```

Community project, unaffiliated with Midas.
