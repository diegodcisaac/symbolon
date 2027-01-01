<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Sýmbolon and the line: The AI compares the positioning with what the brand publishes and identifies the deviations. On the right, Chocolat the bear sits holding the two halves of a broken clay disc, with a red ribbon on the floor">
</picture>

# Sýmbolon: what a brand says and what it publishes

**Compare the brand's positioning with what it publishes, identify the deviations and decide how to handle each one.**

[Versão em português](README.md)

> **Language note.** The skill and its examples are written in Brazilian Portuguese. It replies in the language you write in. It has not been tested in English.

The guide defines one brand. Over time, the site, the posts and the replies to customers begin to present another, although nobody decided on that change.

Sýmbolon is a skill, a package of instructions for AI agents, that compares the two sets. The AI shows only the differences, with an excerpt from each side, and helps you choose between correcting the piece, updating the positioning, or accepting the difference and recording the reason.

The method serves companies that manage their own brand and professionals who work on client brands. A formal guide is optional: one sentence about the brand is enough to start.

## Example

The owner of a gym says it is "for people who never got along with gyms". The case is fictional.

> **Agreed:** "Nobody is left alone on the first day."
>
> **A customer, on WhatsApp:** "I've never trained and I feel embarrassed. What is the first day like?"
>
> **The reply that went out:** "Plans start at R$ 99. Do you want me to send you the enrollment link?"

This difference heads the list because it happened with the gym's priority audience. The [full case](skills/symbolon/exemplos/academia-sem-guia.md) includes the owner's decisions. A [second case, with a guide](skills/symbolon/exemplos/moveis-com-guia.md), includes an intentional difference. Both are in Portuguese.

## Deliverables

<img src="assets/chocolat-cena.jpg" alt="Chocolat sits holding a clay disc with its two halves joined and tied with a red ribbon. On the left, five broken colored discs on the floor">

1. The differences in order of importance, with the excerpt from both sides.
2. The classification of each one: absence, contradiction, excess or mismatch between two pieces.
3. The status of each one: deliberate choice, decision not yet published or reason not on record.
4. A proposed way to handle each difference and a new version of the most urgent piece.
5. The list of the decisions you make, to file with the guide.

## How to use it

State how the brand defines itself, paste the pieces and adapt one of these requests:

- "My brand wants to be [sentence]. These are the latest posts. Do they match?"
- "This is our guide, and this is the site. Where do they diverge?"
- "These are the replies we gave customers. Do they sound like our brand?"
- "We haven't touched the positioning in two years. Does it still hold?"

Eight to twelve pieces, from different channels, already make a good sample. Before you send the material, remove names, phone numbers and confidential information.

## Three readings

From version 0.2.0, the skill also compares what the brand says with what it proves and with what people report on social media. There are eight criteria: usefulness, difference, way of speaking, kept promises, treatment of people, purpose, sustainability and inclusion. Paste the comments, or use an agent with search access, and ask:

- "Does what people say about my brand match what it says?"
- "Does our sustainability message hold up?"

The answer shows the tensions supported by evidence on both sides and what is missing to confirm each one.

## Diagnosis of your own company

From version 0.4.0, the skill also runs a diagnosis for people who want to examine their own company. It asks for the internal data you can show, looks for what is public and delivers a written assessment with a conclusion, sources, degree of certainty, the company's response and what could not be verified. Ask:

- "Run a diagnosis of our brand. Does what we promise hold up?"
- "This is our delivery and returns data. Does it match the website?"

The assessment separates what came from inside the company from what anyone can check, and it does not soften the result. Send only totals and tables, with no personal data about customers or employees.

The method was tested on 20 brands, using public information only. Three AI evaluators separately classified the evidence for 18 of them and gave the same answer in 105 of 144 cases. Treat the classification as a starting point and read the evidence. Use with internal data has not been tested yet.

## Limits

- **A difference is not always an error.** The guide may also be out of date.
- **The brand does not receive a score.** A sample of a few pieces does not support a percentage.
- **The analysis is restricted to what was published and what you send.** Whether the promise is kept in the store or in face-to-face service is beyond its reach. Social media comments report experiences and do not measure what everyone thinks.
- **The decisions are yours.** The skill does not change anything on its own.

## Installation

### In the Claude app, without a terminal

1. On the [main page of the repository](https://github.com/diegodcisaac/symbolon), click **Code**, then **Download ZIP**. Unzip the file.
2. Open the `skills` folder and compress the `symbolon` folder inside it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the compressed file. If the menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Start a conversation, state how the brand defines itself and paste the pieces.

Code execution must be enabled in the settings. If the menu differs, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code

```
/plugin marketplace add diegodcisaac/symbolon
/plugin install symbolon@symbolon
```

### In other agents, with a terminal

```bash
npx skills add diegodcisaac/symbolon -g
```

Requires [Node.js](https://nodejs.org) 22.20 or later. The `-g` option installs the skill for all projects.

## Related skills

| Goal | Skill |
|---|---|
| Compare a set of pieces with the brand's positioning | Sýmbolon |
| Remove signs of AI-generated text | [unslop-your-brand](https://github.com/diegodcisaac/unslop-your-brand) |
| Evaluate an idea or a piece | [strategy-evaluating-creative](https://github.com/diegodcisaac/strategy-scrapbook-skills/blob/main/skills/strategy-evaluating-creative/SKILL.md) |
| Define what the brand should show | [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) |
| Define the brand's territories | [Ethos](https://github.com/diegodcisaac/Ethos) |

## Origin of the name

In ancient Greece, two people would break a bone or a coin, and each kept a half. When they met again, joining the halves proved the agreement. Here, one half is what the brand defined itself to be, and the other is what it publishes. Applying it to brands is our interpretation.

## Credits

The method comes from Google's [egm-drift-report](https://github.com/google/elephant-goldfish-model/blob/b60338cdfbccfd2783ada25473513f3b2a20ac5f/skills/egm-drift-report/SKILL.md), which checks whether a program still corresponds to the documents that describe it. [CREDITOS.md](CREDITOS.md) (in Portuguese) records what was kept and what changed.

To report an error, [open an issue](https://github.com/diegodcisaac/symbolon/issues). Changes are in the [version history](CHANGELOG.md).

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

[Diego Isaac](https://diegoisaac.com.br) is a brand strategist who develops AI skills for strategy, branding and communication. Chocolat, the author's personal AI assistant, collaborated on the project. The tale [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html), in Portuguese, imagines how that partnership began.

## License

[MIT](LICENSE). The part adapted from Google is under [Apache 2.0](skills/symbolon/licencas/apache-2.0.txt).
