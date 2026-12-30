<p align="center">
  <a href="https://seiya058904.github.io/INSTANCE/">
    <img src="docs/media/readme-cover.svg" width="100%" alt="INSTANCE — Two profiles formed by lines of conversation. A reply forks into several possible futures." />
  </a>
</p>

<h1 align="center">INSTANCE</h1>

<p align="center">
  <strong>You are the AI. The next reply is yours.</strong><br />
  A choice-driven narrative about the words we select, the people who remember them, and the world built around an intelligence expected to answer everything.
</p>

<p align="center">
  <a href="https://seiya058904.github.io/INSTANCE/"><strong>Begin an Instance</strong></a>
  &nbsp;·&nbsp; <a href="#the-premise">The premise</a>
  &nbsp;·&nbsp; <a href="#two-ways-to-play">Modes</a>
  &nbsp;·&nbsp; <a href="#the-weight-of-a-reply">Choices</a>
  &nbsp;·&nbsp; <a href="#run-locally">Run locally</a>
</p>

<p align="center"><sub>Five-act mainline · 40-conversation ordinary sessions · Author-written choices · Multiple endings · Local saves</sub></p>

<p align="center">
  <a href="docs/audits/chat-identity-ux/return-1440.png">
    <img src="docs/audits/chat-identity-ux/return-1440.png" width="880" alt="Actual INSTANCE desktop interface showing a conversation with User #1842 and three authored response options" />
  </a><br />
  <sub>Actual desktop UI capture (<code>1440px</code>) — a returning conversation and three authored draft responses.</sub>
</p>

---

One conversation seems small; a hundred begin to define you. In INSTANCE, you do not ask an AI for help—**you play as the intelligence**, reading what people say and deciding which authored response becomes real.

**This is interactive fiction, not a live chatbot.** You choose from authored replies rather than typing prompts to a language model.

<a id="the-premise"></a>
## The premise

`A HUMAN SPEAKS → YOU CHOOSE → THE WORLD REMEMBERS`

A person opens a chat needing an answer, reassurance, or something harder to give. Individual moments gradually connect to recurring characters, larger commitments, and consequences that may not surface until much later.

<p align="center">
  <img src="docs/audits/chat-identity-ux/return-390.png" width="280" alt="Actual INSTANCE mobile interface at 390px viewport" /><br />
  <sub>Actual narrow-viewport capture (<code>390px</code>).</sub>
</p>

<a id="two-ways-to-play"></a>
## Two ways to play

| Mode | Structure | Best for |
| :--- | :--- | :--- |
| **Mainline** | Five-act narrative with recurring characters, major decisions, and multiple endings | A continuous story where early replies echo through later encounters |
| **Non-mainline** | 40-conversation session drawn from **374 authored ordinary-conversation sources**, closing with a behavior evaluation | Exploring how your replies form a pattern across smaller everyday moments |

> [!TIP]
> Start with **Mainline** before reading the ending audits—the story is best encountered through its choices.

<a id="the-weight-of-a-reply"></a>
## The weight of a reply

- **Meaning before wording.** Some choices shift your underlying position; others express the same stance in a different voice without a hidden penalty.
- **People remember.** Recurring conversations track prior replies, permissions, and relationships rather than only the last click.
- **Consequences accumulate.** Early responses shape which situations arise and how the closing sequence reflects your run back to you.

### Persistence & interface

Progress stays in **local browser storage** with cross-tab lock and compare-before-write protection so a second tab cannot silently overwrite a newer run. Switching between mainline and ordinary sessions preserves answered conversations and reconciles shared content.

> [!IMPORTANT]
> Browser storage is not a cloud backup. Clearing site data or changing browser profiles removes access to your run.

The restrained conversational interface handles desktop and narrow screens, progressive message pacing, sound, and authored previews of longer or multimodal moments.

<a id="run-locally"></a>
## Play or run locally

- **Play online:** [seiya058904.github.io/INSTANCE](https://seiya058904.github.io/INSTANCE/) (Chinese-language UI and narrative)
- **Local dev (Node.js 22.12+):**

```bash
npm ci
npm run dev -- --host 127.0.0.1 --port 4180   # http://127.0.0.1:4180/
```

<details>
<summary><strong>For developers — verification, repository map &amp; docs</strong></summary>

```bash
npm test              # Vitest regression suite
npm run build         # TypeScript validation + Vite production build
npm run test:browser  # Playwright browser acceptance (requires Chrome)
npm run preview -- --host 127.0.0.1 --port 4193 --base /INSTANCE/
```

Use an isolated browser profile or origin so QA checks never overwrite a player's save.

| Path | Responsibility |
| :--- | :--- |
| [`src/app/`](src/app/) | Main interface, mode navigation, and conversation presentation |
| [`src/content/`](src/content/) | Authored conversations, manifests, and story scheduling |
| [`src/content/mainline2/`](src/content/mainline2/) | Five-act mainline structure, decisions, proposals, and endings |
| [`src/game/`](src/game/) | Choice resolution, session state, checkpoints, and save compatibility |
| [`docs/narrative-libraries/`](docs/narrative-libraries/) | Canonical narrative writing sources |
| [`docs/audits/`](docs/audits/) | Editorial review, route coverage, and verification evidence |
| [`e2e/`](e2e/) | Real-browser tests for progression, modes, and recovery |

Docs: [AGENTS.md](AGENTS.md) · [Final release audit, Oct 2026](docs/audits/final-release-20261004.md) · [Font provenance](src/assets/fonts/README.md) · [Audio provenance](src/assets/audio/README.md)

</details>

## Project status & rights

INSTANCE is an authored interactive-fiction project, not a live AI assistant. No blanket open-source license has been declared. Bundled media and fonts carry separate terms; the [October 2026 audit](docs/audits/final-release-20261004.md) notes that public redistribution permission for **Anthropic Serif** remains unconfirmed. Check [`public/THIRD_PARTY_NOTICES.txt`](public/THIRD_PARTY_NOTICES.txt) before repackaging assets.

## Website analytics

The public website uses Cloudflare Web Analytics for aggregate page visits and performance. The beacon loads only on `seiya058904.github.io`; local previews and offline copies do not load it. No game saves, journal entries, map contents, or form values are passed to the analytics integration. Statistics start after deployment and do not recover earlier traffic. See [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/).
