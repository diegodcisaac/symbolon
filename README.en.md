<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Sýmbolon and the sentence: AI compares what a brand says it is with what it publishes and shows the differences. On the right, Chocolat the bear sits holding the two halves of a broken clay disc, with a red ribbon on the floor">
</picture>

# Sýmbolon: what a brand says and what it publishes

**Compare what your brand says it is with what it publishes, see where the two don't match, and decide what to do.**

[Versão em português](README.md)

> **Language note.** The skill and its examples are written in Brazilian Portuguese. It replies in the language you write in. It has not been tested in English.

The guide says one thing. The site, the posts and the replies to customers drift into another, and nobody decided it. Paste both into a conversation. The AI shows only the differences, with a quote from each side, and helps you choose: change the piece, update the agreement, or accept the difference and write down why. No guide? One sentence about the brand is enough to start.

## Why Sýmbolon

In ancient Greece, two people would break a bone or a coin and each keep a half. Joining the halves later proved the agreement. Here, one half is what the brand agreed to be, and the other is what is live. The link with brands is our reading.

## What it does not do

- It does not treat a difference as a mistake. Sometimes the guide is out of date.
- It does not score the brand.
- It does not know whether the brand keeps its promise. It reads what was published.
- It does not change anything on its own.

<img src="assets/chocolat-cena.jpg" alt="Chocolat sits holding a clay disc with its two halves joined and tied with a red ribbon. On the left, five broken colored discs on the floor">

Examples, in Portuguese: [a gym with no guide](skills/symbolon/exemplos/academia-sem-guia.md) and [restored furniture, with a guide](skills/symbolon/exemplos/moveis-com-guia.md).

## Install

In the Claude app, compress the folder `skills/symbolon` and upload it. See the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

In Claude Code:

```
/plugin marketplace add diegodcisaac/symbolon
/plugin install symbolon@symbolon
```

In other agents, with [Node.js](https://nodejs.org) 22.20 or newer:

```bash
npx skills add diegodcisaac/symbolon -g
```

## Credits, author and licence

The method comes from Google's [egm-drift-report](https://github.com/google/elephant-goldfish-model/blob/b60338cdfbccfd2783ada25473513f3b2a20ac5f/skills/egm-drift-report/SKILL.md), which checks code against its design documents. Details in [CREDITOS.md](CREDITOS.md) (Portuguese). Made by [Diego Isaac](https://diegoisaac.com.br), a brand strategist exploring AI, with the help of Chocolat, the personal AI assistant you see in the pictures. [MIT](LICENSE), with the adapted part under [Apache 2.0](skills/symbolon/licencas/apache-2.0.txt).
