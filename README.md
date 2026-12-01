# Hi, I'm Juan

**I build LLM systems, take them to production, and measure whether they work.**

I'm a computer engineer from Brazil. I started with robots at Insper, getting a TurtleBot, with classmates, to [follow things around and dance](https://www.youtube.com/watch?v=3w2kP3w7UkA), then spent five years at BTG Pactual, on software its energy team used to create, amend and pay electricity contracts, and on the data behind energy prices, from rainfall per river basin to the grid operator's daily reports.

In June 2026 I left to work on my own. Most of what I build now starts from a question I can't leave alone. *Do these models really agree, or does my metric say so? What did I actually think, and what did the machine think for me? Is this item better, or does it only look better?*

Away from the keyboard, I run and train calisthenics. I love getting lost in other universes, in books, films or games, which is how I ended up with more Path of Exile builds than I can justify.

---

## kataware 片割れ

*"The fragment that completes a pair."*

<img src="assets/kataware-river.png" width="100%" alt="Kataware's River view with fictional data: subjects as coloured bands over two years, each swell labelled with a line the person wrote">

It reads your conversations with AI and your handwritten journal, and keeps **which lines you worked out yourself**, each traced back to a verbatim quote of yours. Finding things again is a job for the machine. Holding on to them isn't, so it never pretends to do that part for you.

Along the way it notices when you changed your mind, questions you keep asking, and threads you left open. It asks about the calls that are yours, and shows you, one at a time, what it did on its own.

A Bun pipeline with LLM distillation and judges, a local server, and a React PWA with an interactive map, recall and a river of your subjects over time. 670+ commits, 1,700+ automated tests.

`TypeScript` `Bun` `React` `PWA` `LLM judges` · *private, pre-alpha · screens use a fictional person*

## konsensu

<a href="https://github.com/juanjorgegarcia/konsensu"><img src="assets/konsensu.png" width="100%" alt="konsensu: one diff goes to 13+ model families; the merge rate goes from 0.0% to 60.1% as only the matching rule changes"></a>

The same code review sent to 13+ LLM families, to see if they agree. I found that "agreement" moved from **0% to 60%** on a published benchmark's data by changing only the rule that matches findings. My own headline result fell with it. I retracted it and published why.

`TypeScript` `Bun` `Python` · [code](https://github.com/juanjorgegarcia/konsensu) · [DOI](https://doi.org/10.5281/zenodo.24618275)

## jjpoe

A build and market companion for Path of Exile. Instead of guessing if an item is an upgrade, it equips it in headless Path of Building, reads the real change in damage and defences, checks what it breaks, and ranks it by price.

`Python` `FastAPI` `React` `Electron` `Supabase` `Lua` · *private, in development*

## kuroboto

Answers Claude Code's permission prompts from my phone, with a decision log I can audit later.

`TypeScript` `Telegram` · [code](https://github.com/juanjorgegarcia/kuroboto)

---

## Before this, at BTG Pactual (2021–2026)

- **A way for anyone to build, and for us to ship it.** Someone on the trading desk, not an engineer, had built an app with AI that transcribed market podcasts and analysed their sentiment. 100+ people used it, and it was still a development version on one oversized server, on SQLite. It became our team's proof of concept: people outside engineering build what they need with AI, and we make it safe to depend on.

  I rebuilt it for the bank's own platform and got it running on the production cluster: company login, roles the app's owner could control, PostgreSQL and a few small services. When the bank's security team asked for the code, it reached them with my own AI-assisted review already open as a pull request. I also automated a log of the work itself: **every step, what, when, how and why**.
- **Electricity contracts, from proposal to payment.** Screens and services to register, amend and pay contracts, connected to Brazil's electricity trading chamber, with proposal, contract and billing emails created automatically. I also ran most of its infrastructure, where workers start only when there is work waiting.
- **The data behind energy prices.** A platform that collected rainfall, market and grid data ran in a single environment. I moved its core to separate ones, and rewrote 20+ of its functions as services.

Python, TypeScript, React, Next.js, PostgreSQL, AWS, Kubernetes, Helm, Docker, Datadog, Pulumi. I use AI coding agents every day, and I read, test and own what I ship.

**Got something that works in the demo and worries you in production?** [Message me on LinkedIn](https://www.linkedin.com/in/juan-jorge-garcia).
