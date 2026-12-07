<p align="center"><img src="https://raw.githubusercontent.com/lumantir/.github/main/assets/olho.gif" width="110" alt="Lumantir"></p>

<h1 align="center">Lumantir for Claude</h1>
<p align="center"><b>The whole world, live, inside Claude.</b><br>We compute the future.</p>

---

## What it is

Lumantir watches the planet in real time: ships at sea, aircraft in the sky, armed conflicts, markets, disasters, the internet going dark, outbreaks, the weather. One map, as it happens.

This plugin plugs Claude straight into it. Ask in plain words and Claude answers with what is happening **right now**, with the number, the time of the reading and where it is heading.

## What you can ask

- *"How many ships are waiting outside the Strait of Hormuz right now?"*
- *"What if the Panama Canal closed for two weeks? Who feels it first?"*
- *"Is there more or less war this month than last month?"*
- *"Should I worry about the dollar this month?"*
- *"What just happened in the world in the last 24 hours?"*
- *"Which countries lost internet today?"*

## Commands

| Command | What it does |
|---|---|
| `/lumantir:briefing` | The day in 5 short answers: risk, hottest conflicts, markets, what to watch and the track record. Add a language code, like `pt`, for another language. |
| `/lumantir:watch <region>` | What to watch right now in a region, such as `hormuz`, `black sea` or `Taiwan`: war, sky, sea and live events. |
| `/lumantir:worry <topic>` | "Should I worry about this?" A straight Yes, No or Not yet, with the odds, the date and what would change the answer. |

## What Claude can see through it

- **Sea**: ships by area, ports and straits, ships stopped or waiting.
- **Sky**: aircraft in the air and aircraft in emergency.
- **Conflicts**: where fighting is rising or falling, by country.
- **Markets**: where stocks, currencies, oil, gold and bitcoin are likely to be in 1 month, 3 months and 1 year, with the chance.
- **Events**: new or worsening disasters, countries offline, outbreaks, numbers out of the ordinary.
- **What if?**: close a strait, a port or a canal and see which countries feel it and how much.
- **Track record**: every forecast is stamped and checked later, so you can see how often it was right.

## Install

```
/plugin marketplace add lumantir/claude-plugin
/plugin install lumantir@lumantir
```

When installing, paste your Lumantir key (`lum_...`), available at [lumantir.com/en/agent](https://lumantir.com/en/agent/).

Using the Claude app instead of Claude Code? Add a custom connector with `https://lumantir.com/mcp`.

---

<p align="center">
<a href="https://lumantir.com">lumantir.com</a> · <a href="https://x.com/Lumantir">X</a> · <a href="https://www.instagram.com/lumantirtech">Instagram</a> · <a href="https://www.youtube.com/@lumantir">YouTube</a><br>
<a href="https://lumantir.com/en/privacy">Privacy</a> · <a href="https://lumantir.com/en/agent/#termos">Terms</a> · <a href="mailto:contact@lumantir.com">contact@lumantir.com</a>
</p>
