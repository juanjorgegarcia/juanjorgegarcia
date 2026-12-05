# Hi, I'm Juan

**I build LLM systems, take them to production, and measure whether they work.**

Computer engineer from Brazil. At Insper I got a TurtleBot, with classmates, to [follow things around and dance](https://www.youtube.com/watch?v=3w2kP3w7UkA). Then five years at BTG Pactual, on the software its energy team used to handle electricity contracts and the data behind energy prices. Since June 2026, on my own.

Most of what I build starts from a question I can't leave alone.

Away from the keyboard, I run and train calisthenics. I love getting lost in other universes, in books, films or games, which is how I ended up with more Path of Exile builds than I can justify.

---

## kataware 片割れ

*Which of these thoughts are mine, how do they connect, and when did they change?*

<img src="assets/kataware-river.png" width="100%" alt="Kataware's River view with fictional data: subjects as coloured bands over two years, each swell labelled with a line the person wrote">

It reads your conversations with AI and your journal entries and keeps **the lines you worked out yourself**, each traced to your exact words. Those lines are filed under subjects in a thesaurus (ISO 25964, with facets) and joined by typed links, so you can see what connects to what, follow a subject over time, and spot when you changed your mind or keep asking the same question.

Each model gets the job it is good at: an LLM distils, local embeddings match a Portuguese line to its English neighbour, and [Jev](https://typesafe.ai) answers narrow yes/no questions with a probability, so the code knows when it can't tell. I didn't stop there: a small entailment model running on-device answered the same kind of question **in 9 ms instead of 355**, and did as well or better on my first, synthetic test. On real lines the two disagree often enough that a blind test comes next.

<details>
<summary>More screenshots</summary>

<img src="assets/kataware-changes-of-mind.png" width="100%" alt="Kataware Changes of mind, fictional data: two lines by the same person, then and now, and a question asking what changed between them">

<img src="assets/kataware-subjects.png" width="100%" alt="Kataware Subjects, fictional data: each subject with the person's latest line on it, and the earlier line it turned from">

<img src="assets/kataware-map.png" width="100%" alt="Kataware Map on my own notes, August 2023 to December 2026: dozens of subjects as nodes sized by how much I wrote, grouped by facet, with lines between related subjects">

*The map above is from my own notes; the other screens use a fictional person.*

</details>

`TypeScript` `Bun` `React` · *private, pre-alpha · 1,700+ tests · screens use a fictional person, except the map*

## konsensu

*When several models review the same code, do they really agree, or does my metric say so?*

<a href="https://github.com/juanjorgegarcia/konsensu"><img src="assets/konsensu.png" width="100%" alt="konsensu: one diff goes to 13+ model families; the merge rate goes from 0.0% to 60.1% as only the matching rule changes"></a>

I sent the same code review to 13+ LLM families. "Agreement" moved from **0% to 60%** on a published benchmark's data by changing only the rule that matches findings. My own headline result fell with it, so I retracted it and published why.

`TypeScript` `Bun` `Python` · [code](https://github.com/juanjorgegarcia/konsensu) · [DOI](https://doi.org/10.5281/zenodo.24618274)

## jjpoe

*What is my build really doing, what should I buy next, and what is my stash worth?*

A desktop companion for Path of Exile 1 and 2. It runs Path of Building headless (LuaJIT) to compute what each candidate item really changes in damage and survivability, separates the build sheet's optimistic numbers from the honest ones, checks what a swap breaks (resistances, life, spirit), and ranks upgrades by gain per live trade price. Around that: stash wealth tracking and market data from poe.ninja and the trade site.

<img src="assets/jjpoe-diagnose.png" width="100%" alt="jjpoe Diagnose panel: the build sheet says 465,257 DPS, the honest number is 414,221; each config flag is marked enabled, assumed, capped or phantom with its DPS and EHP effect">

<details>
<summary>More screenshots</summary>

<img src="assets/jjpoe-upgrades.png" width="100%" alt="jjpoe upgrade ranking, demo candidates for a ring slot: each item's price and its real change in DPS, EHP, max hit and movement speed, ranked by gain per divine">

</details>

`Python` `FastAPI` `React` `Electron` `LuaJIT` · *private, in development*

## kuroboto

Answers Claude Code's permission prompts from my phone, with a log I can audit later.

`TypeScript` · [code](https://github.com/juanjorgegarcia/kuroboto)

---

## Before this, at BTG Pactual (2021–2026)

- **Anyone builds, we make it safe to depend on.** A non-engineer had built an AI app that 100+ people used, as a dev build on one server with SQLite. As our team's proof of concept, I rebuilt it for the bank's platform and got it running on the production cluster. Security received it with my own review already open as a pull request, and the reporting **built itself as I worked**: plan, progress, and the why of every step.
- **Electricity contracts, from proposal to payment.** Screens, services, automatic emails, and most of the infrastructure underneath.
- **The data behind energy prices.** Moved a rainfall, market and grid data platform out of a single environment, and rewrote 20+ of its functions as services.

Python, TypeScript, React, Next.js, PostgreSQL, AWS, Kubernetes, Docker, Datadog, Pulumi. I use AI coding agents every day, and I read, test and own what I ship.

**Got something that works in the demo and worries you in production?** [Message me on LinkedIn](https://www.linkedin.com/in/juan-jorge-garcia).
