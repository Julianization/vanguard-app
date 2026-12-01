<a href="https://julianization.github.io/vanguard/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.webp">
    <img src=".github/assets/hero-light.webp" width="100%" alt="On a rainy walkway at night, a giant pink hologram looks down at a man. Vanguard: from using AI to leading it.">
  </picture>
</a>

<p align="center">
  <b>One app for all your agents.</b><br>
  Claude Code, Codex, Chengxiaobang and the other agents on your Mac become one squad.<br>
  You assign, decide and oversee. They hand work to each other.
</p>

<p align="center">
  <a href="https://github.com/Julianization/vanguard-app/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Julianization/vanguard-app?style=flat-square&label=release&color=E67700"></a>
  <img alt="macOS 13.4 or later" src="https://img.shields.io/badge/macOS-13.4%2B-1D1D1F?style=flat-square&logo=apple&logoColor=white">
  <img alt="Apple silicon" src="https://img.shields.io/badge/Apple%20silicon-arm64-1D1D1F?style=flat-square">
  <a href="https://github.com/Julianization/vanguard-app/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/Julianization/vanguard-app/total?style=flat-square&color=0A7CFF"></a>
  <a href="https://github.com/stablyai/orca"><img alt="Built on Orca" src="https://img.shields.io/badge/built%20on-Orca-6E6E73?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/Julianization/vanguard-app/releases/latest/download/Vanguard.dmg">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/download-dark.svg">
      <img src=".github/assets/download-light.svg" height="52" alt="Download for macOS">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://julianization.github.io/vanguard/"><b>Website</b></a>
  &nbsp;·&nbsp; <a href="#the-film">Film</a>
  &nbsp;·&nbsp; <a href="#install">Install</a>
  &nbsp;·&nbsp; <a href="#faq">FAQ</a>
  &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<br>

<img src=".github/assets/statement.webp" width="100%" alt="You used to sit between your AIs: copying Codex's answer into Claude Code, clicking Allow again and again, watching who was done and who was stuck. Now they work as a team. You just assign, decide and oversee.">
<img src=".github/assets/before-after.webp" width="100%" alt="Before: a dozen windows with you in the middle. A beam of light sweeps across. After: one window, one squad.">
<img src=".github/assets/assign.webp" width="100%" alt="Act I, Assign. Mention a Bot and it gets to work; Bots hand work to each other, up to 12 turns in a chain.">
<img src=".github/assets/decide.webp" width="100%" alt="Act II, Decide. Nothing that needs you slips by: approve, deny or answer right on the notch.">
<img src=".github/assets/oversee.webp" width="100%" alt="Act III, Oversee. The pixel office, usage and budget, and every quota on the notch.">
<img src=".github/assets/switchboard.webp" width="100%" alt="The switchboard. Five lines, every one with your OK: your Bots, terminal agents, desktop apps, visiting agents and another Mac.">
<img src=".github/assets/squad.webp" width="100%" alt="Every Bot is on your team: Forge, Lens, Harbor and Chengxiaobang, idle, reading, writing and on the computer.">

<br>

## The film

<a href="https://github.com/Julianization/vanguard-app/releases/latest/download/Vanguard-film-1080p.mp4">
  <img src=".github/assets/film-poster.jpg" width="100%" alt="The Vanguard film: the honey-jelly icon glowing over the curve of the Earth. Click to play.">
</a>

<p align="center"><sub>▶ <b>Watch the film</b> · 1080p · MP4 · sample data throughout</sub></p>

<br>

## Install

1. **Download** [`Vanguard.dmg`](https://github.com/Julianization/vanguard-app/releases/latest/download/Vanguard.dmg), open it and drag Vanguard into **Applications**. Or in a terminal:

   ```bash
   curl -L -o ~/Downloads/Vanguard.dmg https://github.com/Julianization/vanguard-app/releases/latest/download/Vanguard.dmg && open ~/Downloads/Vanguard.dmg
   ```

2. **Allow it once.** macOS blocks the first launch of an app from outside the App Store: open **System Settings → Privacy & Security** and choose **Open Anyway**. If it says the app is damaged, run:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Vanguard.app"
   ```

3. **Chat or terminal.** The first launch asks one thing, with a live preview of each. Then a 10‑stop tour shows you around.

On first launch Vanguard finds your agents, creates three Bots (Pilot, Codex, Chengxiaobang) and a *Squad* group, asks before connecting anything, and puts the HUD on your notch.

> [!IMPORTANT]
> **The default is Full access:** agents edit files and run commands without asking each time. To confirm every step, set new sessions to *Ask for approval* in **Settings → Agents**. Vanguard only drives agents already on your Mac, so install and sign in to them first.

<br>

## Works with the agents you already use

<p>
  <img src=".github/assets/agent-claude.png" height="44" alt="Claude Code" title="Claude Code">&nbsp;&nbsp;
  <img src=".github/assets/agent-chatgpt.png" height="44" alt="Codex" title="Codex">&nbsp;&nbsp;
  <img src=".github/assets/agent-cursor.png" height="44" alt="Cursor" title="Cursor">&nbsp;&nbsp;
  <img src=".github/assets/agent-grok-bot.png" height="44" alt="Grok" title="Grok">&nbsp;&nbsp;
  <img src=".github/assets/agent-chengxiaobang.png" height="44" alt="Chengxiaobang" title="Chengxiaobang">
</p>

Claude Code, Codex, Cursor, Gemini, Grok, OpenCode, Aider, Chengxiaobang and 30‑odd more. Vanguard brings no model of its own and replaces no agent: it drives each one through its official interface, so every upgrade they ship makes Vanguard better too.

<br>

## FAQ

<details>
<summary><b>How is this different from just opening a few windows?</b></summary>
<br>
The agents are the same ones you already use. What Vanguard adds is routing: mention a Bot to wake it, Bots hand off to each other, and one that wasn't called catches up next time; terminal agents can message each other; everything that needs you is one list; and every agent's history is searchable in one place.
</details>

<details>
<summary><b>Does it send my code or keys anywhere?</b></summary>
<br>
Vanguard calls no model itself. Your code only goes to the agents you already use, just as if you used them directly. There's no telemetry and no cloud relay. Pairing with another Mac is end‑to‑end encrypted and direct only.
</details>

<details>
<summary><b>How do I update?</b></summary>
<br>
Nothing to do: Vanguard downloads new versions in the background, and the status bar says when one is ready to restart into. Outside the company network it fetches them from this page's releases. Downloaded a build older than 1.4.1796101276 outside the company network? Install the latest release once, and it keeps itself current from then on.
</details>

<details>
<summary><b>Whose tokens does it use?</b></summary>
<br>
Each agent's own signed‑in account, exactly as when you use it directly. With several accounts you can switch inside Vanguard. Costs shown are estimates from local records and a price table.
</details>

<details>
<summary><b>Why not build its own model or agent?</b></summary>
<br>
Agents like Claude Code and Codex are already the strongest, fastest‑moving executors their makers have. Vanguard drives them through official interfaces, so it gets better whenever they do, and spends its effort on the one thing none of them does alone: making them a team.
</details>

<details>
<summary><b>Can I have just the notch HUD?</b></summary>
<br>
Yes: <a href="https://github.com/Julianization/si-future-hud">SI Future HUD</a> stays maintained. When you want a whole squad, add Vanguard. The two live side by side, each with its own data folder.
</details>

<br>

<a href="https://github.com/Julianization/si-future-hud"><img src=".github/assets/family.jpg" width="100%" alt="Two products. Vanguard, the whole squad. SI Future HUD, just the notch."></a>

<p align="center"><b>Vanguard</b> for the whole squad &nbsp;·&nbsp; <a href="https://github.com/Julianization/si-future-hud"><b>SI Future HUD</b></a> for just the notch</p>

<br>

## Credits

Vanguard is built on the open‑source [Orca](https://github.com/stablyai/orca) (MIT, © Lovecast Inc.); Bots, groups, workspaces and terminals come from it. This repository hosts Vanguard's releases, film and documentation.

<br>

<p align="center">
  <img src=".github/assets/icon.png" width="44" alt=""><br>
  <sub>Made by <a href="https://github.com/Julianization">Chengkai Xu</a> · screenshots and clips use sample data</sub>
</p>
