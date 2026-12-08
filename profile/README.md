<p align="center">
  <a href="https://imgcli.com">
    <img src="./banner.png" alt="Imgcli - Premium Visual Assets for AI Agents" width="100%" />
  </a>
</p>

<p align="center">
  <strong>Premium Visual Assets for AI Agents</strong><br />
  Create images, motion graphics, and videos with your AI agent.
</p>

<p align="center">
  <a href="https://imgcli.com">Website</a> ·
  <a href="https://imgcli.com/motion">Motion &amp; Video</a> ·
  <a href="https://imgcli.com/recipes">Image Recipes</a> ·
  <a href="https://imgcli.com/guides">Guides</a> ·
  <a href="https://imgcli.com/docs">Docs</a> ·
  <a href="https://github.com/imgcli/imgcli">Repository</a>
</p>

---

### What is Imgcli?

**Imgcli** (`@imgcli/cli`) is an open-source, MIT-licensed visual fulfillment CLI and `SKILL.md` built for developers and AI coding agents (**Claude Code**, **Codex**, **Cursor**). Render designer-grade images and spring-physics motion graphics locally with **zero headless browser** and **zero SaaS lock-in**.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://imgcli.com/motion/motion-launch">
        <img src="https://imgcli.com/motion/motion-launch.webp" alt="Kinetic Product Launch Video" width="100%" />
      </a>
      <br />
      <sub><strong><a href="https://imgcli.com/motion/motion-launch">motion-launch</a></strong> · 1280×720 MP4 / WebP + Remotion TSX</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://imgcli.com/motion/motion-terminal">
        <img src="https://imgcli.com/motion/motion-terminal.webp" alt="Animated Terminal Typing Demo" width="100%" />
      </a>
      <br />
      <sub><strong><a href="https://imgcli.com/motion/motion-terminal">motion-terminal</a></strong> · CLI typing demo MP4 / GIF</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://imgcli.com/recipes/shot-browser">
        <img src="https://imgcli.com/gallery/shot-browser.webp" alt="Studio Browser Screenshot Mockup" width="100%" />
      </a>
      <br />
      <sub><strong><a href="https://imgcli.com/recipes/shot-browser">shot-browser</a></strong> · 1600×1000 studio browser mockup</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://imgcli.com/recipes/og-editorial">
        <img src="https://imgcli.com/gallery/og-editorial.webp" alt="Swiss Editorial Paper OG Card" width="100%" />
      </a>
      <br />
      <sub><strong><a href="https://imgcli.com/recipes/og-editorial">og-editorial</a></strong> · 1200×630 Instrument Serif OG card</sub>
    </td>
  </tr>
</table>

### Quick Start

```bash
# Install CLI & Agent Skill (Claude Code, Codex, Cursor)
npm install -g @imgcli/cli
imgcli skill install --target all

# Render a 1280x720 spring-physics MP4 video (+ optional Remotion TSX)
imgcli motion motion-launch --brand "Acme" --title "Launch v1.0" -o launch.mp4

# Render a deterministic OG card or framed browser mockup (~180ms, zero API keys)
imgcli make og-ambient --brand "Acme" --title "Ship sharper visuals" -o public/og.png
imgcli make shot-browser --input raw.png --url "acme.dev" --bg aurora -o mockup.webp
```

### Core Capabilities

| Command | What It Does | API Key Required? |
| :--- | :--- | :--- |
| [`imgcli motion`](https://imgcli.com/docs/motion) | 5 spring-physics motion templates (`MP4`, `WebM`, `GIF`, zero-ffmpeg animated `WebP`) + `--export-remotion` TSX | None (offline) |
| [`imgcli make`](https://imgcli.com/docs/make) | 10 offline Satori + `sharp` visual recipes + 4 BYOK AI editorial art systems with 3-color `--flatten` | Local: None · Art: BYOK |
| [`imgcli stock`](https://imgcli.com/docs/stock) | Commercial photography (`Openverse`, `Pexels`, `Unsplash`) with top-5 failover & `ATTRIBUTIONS.md` | Optional (Openverse 0-key) |
| [`imgcli gen`](https://imgcli.com/docs/gen) | Project style-locked generation & `--ref` editing (`OpenAI`, `Gemini`, `OpenRouter`) | BYOK |
| [`imgcli prep`](https://imgcli.com/docs/prep) | Local WebP/AVIF `--max-kb` budgets, `--flatten`, `--strip-bg`, 7-file favicons & `prep audit --check-refs` | None (offline) |

---

<sub>MIT License · Copyright © 2026 Ricky (<a href="https://imgcli.com">Imgcli</a>) · Machine index: <a href="https://imgcli.com/llms.txt">llms.txt</a></sub>
