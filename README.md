<p align="center">
  <img src="assets/mimo-header.jpg" alt="Botanical illustration of Mimosa pudica beside an orange tabby cat asking about the dev DB" width="760" />
</p>

<h3 align="center">mimo</h3>

<p align="center">
  CTO / CPO at <a href="https://forward-career.jp">Forward, Inc.</a> (Tokyo) · Raycast Official Ambassador<br />
  <sub><em>Mimosa pudica</em> — folds when touched, produces mimosine, somehow still ships macOS apps and Rust CLIs.</sub>
</p>

---

### Currently supervised by a cat

<p align="center">
  <a href="https://sotto.pet">
    <img src="assets/sottopet-og.png" alt="SottoPet — It tells you. Out loud." width="720" />
  </a>
</p>

**[SottoPet](https://sotto.pet)** is a macOS app where a pet sits on your screen and keeps your coding agents (Claude Code, Codex, and four more kinds) organized in chat — so you don't have to babysit a wall of terminal tabs.

> *"It tells you. Out loud."*
>
> 🐱 **"dev DB にマイグレーション流していい？"**  
> <kbd>Yes, run it</kbd> <kbd>No, step away from the DB</kbd>

It speaks up with a voice and a speech bubble whenever an agent needs you, takes your answer right there, and lets you reply from your iPhone when you've wandered away from the desk.

---

### Giving agents senses (and a leash)

| Part | Repo | What it actually does |
| :--- | :--- | :--- |
| **Voice** | [`speak-mcp`](https://github.com/mimo-3/speak-mcp) | Lets agents talk back via Gemini TTS |
| **Imagination** | [`mcp-imagenate`](https://github.com/mimo-3/mcp-imagenate) | Gemini, OpenAI `gpt-image`, BFL FLUX, and Reve behind one MCP server |
| **Eyes & Fingers** | [`beans-picker`](https://github.com/mimo-3/beans-picker) · [`screen-ops-bench`](https://github.com/mimo-3/screen-ops-bench) | Picks the right macOS control for GUI-driving agents — plus a benchmark to keep them honest |
| **Camcorder** | [`tab-recorder`](https://github.com/mimo-3/tab-recorder) | Records Chromium tabs from the CLI, even the ones hiding in the background |
| **Paperwork** | [`notion-cli`](https://github.com/mimo-3/notion-cli) · [`slack-cli`](https://github.com/mimo-3/slack-cli) · [`gh-media-attach`](https://github.com/mimo-3/gh-media-attach) | Notion and Slack from your shell in Rust, and videos on GitHub issues/PRs with just a PAT |
| **Leash & Compass** | [`share-harness`](https://github.com/mimo-3/share-harness) · [`polaris`](https://github.com/mimo-3/polaris) | Hands out a Claude Code harness, and pins today's one thing that matters to the front of your screen |

<sub>Homebrew formulae live in [`homebrew-tap`](https://github.com/mimo-3/homebrew-tap).</sub>

---

### Field notes

I write about how I build and run all of this — in Japanese — on [Zenn](https://zenn.dev/rimon) and [hooly.jp](https://www.hooly.jp).

<details>
<summary>🌿 <code>Mimosa pudica</code> — please do not touch</summary>
<br />
<p align="center">
  <img src="assets/mimosa-folded.jpg" alt="Folded Mimosa pudica leaves next to an unimpressed orange tabby cat" width="420" />
</p>
<p align="center">
  <sub>Great, now it folded. Away from the keyboard I really do keep poisonous plants — the handle comes from <em>Mimosa pudica</em>, which makes mimosine. You were warned.</sub>
</p>
</details>
