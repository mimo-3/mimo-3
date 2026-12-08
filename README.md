<p align="center">
  <img src="assets/kohaku-idle.gif" alt="Kohaku, an orange tabby pixel cat, idling: blinking, fidgeting, licking a paw" width="192" />
</p>

<h3 align="center">mimo</h3>

<p align="center">
  CTO / CPO at <a href="https://forward-career.jp">Forward, Inc.</a> (Tokyo) · Raycast Official Ambassador<br />
  <sub><em>Mimosa pudica</em> — folds when touched, produces mimosine, somehow still ships some apps.</sub>
</p>

---

### Currently supervised by my desktop cat, Kohaku

<p align="center">
  <a href="https://sotto.pet">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/sottopet-banner-dark.png" />
      <img src="assets/sottopet-banner-light.png" alt="SottoPet banner: Can't we just be cute? Kohaku, a pixel cat, asks whether to run a migration on the dev DB" width="720" />
    </picture>
  </a>
</p>

**[SottoPet](https://sotto.pet)** is a macOS app for running coding agents — Claude Code, Codex, and four other kinds — in chat, with conversations, code editing, and a terminal lined up in one window so you can see what's running where at a glance. It can also kick off tasks automatically from GitHub PRs or Slack mentions.

> *"Command 100 agents from right here."*
>
> 🐱 **"Mind if I run the migration on the dev DB?"**  
> <kbd>Yes, run it</kbd> <kbd>No, step away from the DB</kbd>

Pick one of nine desktop pets (mine is Kohaku 🧡) to sit on your screen and keep you posted with a voice and a speech bubble. Away from the desk, you can still check in from your iPhone and talk to Claude Code running on the Mac in your bag.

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
  <img src="assets/kohaku-woken.gif" alt="Kohaku, woken from a nap, glaring with teary eyes and then curling back up" width="140" />
</p>
<p align="center">
  <sub>It literally said <em>do not touch</em>. Now you woke Kohaku up — close it quietly and maybe the nap can still be saved.</sub>
</p>
</details>
