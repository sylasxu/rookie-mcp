# Rookie — AI-Native Video Editor & Remote MCP Server

**Rookie** is an AI-native cloud video editor with After Effects–class motion graphics, DaVinci–class perceptual OKLCH color grading, four-bus sound design, and an **Emotion × Story computational filmmaking engine (RAM-4)** built directly into one cloud timeline.

No local Adobe (After Effects / Premiere Pro), DaVinci Resolve, or CapCut installation—and no fragile external-editor MCP plugin glue—is required. Use Rookie standalone in the browser at **[rookie.neuronworks.co.uk](https://rookie.neuronworks.co.uk/)**, or drive all **50 zero-credit native timeline tools** directly from **Claude Code**, **OpenAI Codex**, or **Cursor** via Streamable HTTP MCP.

> This public repository contains Rookie's official MCP configuration (`server.json`), agent skill (`skills/rookie-video-editor/SKILL.md`), and integration docs. The Rookie cloud rendering and editing service is proprietary and governed by the [Terms of Service](https://rookie.neuronworks.co.uk/terms).

---

## Why an AI-Native Video Engine Instead of External-Editor MCP Plugins?

Bolting an LLM onto legacy desktop editors (CapCut MCP, After Effects MCP, Premiere plugins) forces an agent to operate human-designed GUIs blind—while still requiring local installs, licenses, and manual error cleanup. Rookie rebuilds the full post-production stack natively for AI precision:

| Dimension | Rookie (AI-Native Cloud Engine) | External-Editor MCP (AE / PR / CapCut) | Local Agent + FFmpeg |
|---|---|---|---|
| **Local software required** | None (100% cloud browser Studio) | Local Adobe / DaVinci / CapCut install & license | Local FFmpeg / Python setup |
| **Built-in pro craft** | 3D kinetic type, Swiss grids, SVG/D3/WebGL shaders, zero-credit subject matting, motion tracking, OKLCH film grading, four-bus audio, 60fps web capture | Brittle ExtendScript / plugin macros over human GUIs | Basic trim/concat; fragile `filter_complex` graphs |
| **Emotion & story pacing** | **RAM-4 Emotion × Story engine**: continuous `Valence × Arousal` arcs, 6 narrative shapes (+ calm `steady` mode), `<5ms` structural stagnation & bookend-echo sensor, OKLab anti-"AI slop" audit | None | None |
| **Visual QA & revisions** | Pre-render D3 Affective Blueprint + sampled-frame & audio-level QA + versioned Studio player with box/timestamp notes | Mostly blind execution; inspect manually in desktop app | Re-render full MP4 locally |
| **Direct MCP cost** | **0 Rookie credits** for all 50 project-scoped timeline tools | Double token + local software cost | Local CPU + agent tokens |

Read the full breakdown: **[AI-Native Video Engine vs. Editor MCP Plugins](https://rookie.neuronworks.co.uk/compare/ai-native-vs-editor-plugins)**.

---

## Emotion × Story Engine (RAM-4) & Perceptual OKLCH Pipeline

- **Continuous `Valence × Arousal` Narrative Modeling**: Plans and measures tension (`Arousal ∈ [0, 1]`) and cool-to-warm polarity (`Valence ∈ [-1, +1]`), plus engine-measured **Cognitive Rhythm `R(t)`** and **Cross-Modal Sync `C(t)`**.
- **Six Classic Emotional Arcs + `steady` Exemption**: Matches stories against the six classic emotional shapes (*Rags to Riches*, *Tragedy*, *Man in a Hole*, *Icarus*, *Cinderella*, *Oedipus*), while exempting calm documentaries and minimalist showcases (`steady` mode).
- **`<5ms` Structural Sensor (24×24 SSM + Foote Checkerboard Novelty)**: Deterministically detects real turning points, mid-film stagnant blocks, bookend echoes, and Plan-vs-Actual emotional drift with zero extra LLM tokens.
- **Perceptual OKLab / OKLCH Color Pipeline**: Replaces muddy sRGB blending with perceptually uniform palettes and flags oversaturated "AI slop", hue clutter, and palette drift.

---

## Quick Start: Connect Claude Code, Codex, or Cursor

1. Sign in at **[rookie.neuronworks.co.uk](https://rookie.neuronworks.co.uk/)** and create a project or personal API key in **Settings → API Keys**.
2. Export your key in your shell environment (**never paste your API key into chat**):

```bash
export ROOKIE_API_KEY="rk_live_..."
```

### Codex CLI

```bash
codex mcp add rookie \
  --url https://rookie.neuronworks.co.uk/api/v1/mcp \
  --bearer-token-env-var ROOKIE_API_KEY
```

### Claude Code

```bash
claude mcp add --transport http rookie \
  https://rookie.neuronworks.co.uk/api/v1/mcp \
  --header "Authorization: Bearer ${ROOKIE_API_KEY}"
```

### Cursor / Generic MCP JSON (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "rookie": {
      "url": "https://rookie.neuronworks.co.uk/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer <ROOKIE_API_KEY>"
      }
    }
  }
}
```

### Install the Official Agent Skill

Install [`skills/rookie-video-editor/SKILL.md`](./skills/rookie-video-editor/SKILL.md) (always live at [`https://rookie.neuronworks.co.uk/api/v1/agent/skill.md`](https://rookie.neuronworks.co.uk/api/v1/agent/skill.md)) as `rookie-video-editor` for full tool choreography and best practices.

---

## Direct Editing (0 Credits) vs. Delegated Directing

- **Direct timeline editing (0 Rookie credits)**: All 50 project-scoped MCP tools—including `rookie_capture_web` (Playwright 60fps webpage recording), `rookie_read_timeline`, `rookie_write_timeline`, `rookie_insert_visual`, `rookie_set_subtitles`, `rookie_set_color_grade`, `rookie_track_motion`, `rookie_preview_timeline`, and read-only `rookie_quote_export`—use your own agent's allowance and spend **zero** Rookie credits.
- **Delegation & cloud export (quoted credits)**: Explicitly delegating creative direction via `rookie_send_instruction`, paid media generation, or confirming 1080p MP4 cloud export in Studio shows upfront credit estimates before running.

---

## Real Films Edited with Rookie

Browse the full **[Film Gallery](https://rookie.neuronworks.co.uk/gallery)** or open individual cuts:

- [Raycast — Your Shortcut to Everything](https://rookie.neuronworks.co.uk/s/product-promo-raycast-launch) · Product Launch
- [Nothing — Remember When Tech Was Fun?](https://rookie.neuronworks.co.uk/s/product-promo-nothing-brand) · Hardware Brand Film
- [Polymarket — Every Future Has a Price](https://rookie.neuronworks.co.uk/s/product-promo-polymarket-walkthrough) · Live Data Platform Demo
- [3D Kinetic Typography — Spatial Sculpture](https://rookie.neuronworks.co.uk/s/visual-craft-3d-type-sculpture) · 3D Motion Design
- [Mental Fortitude — Visual Talking-Head](https://rookie.neuronworks.co.uk/s/ads-creator-fortitude-talking-head) · 9:16 Cutout Talking-Head
- [Entropy & Coffee](https://rookie.neuronworks.co.uk/s/explainers-entropy-coffee) · Knowledge Explainer

---

## Links

- **Website & Studio**: https://rookie.neuronworks.co.uk/
- **MCP Guide**: https://rookie.neuronworks.co.uk/mcp
- **AI-Native vs. Editor Plugins**: https://rookie.neuronworks.co.uk/compare/ai-native-vs-editor-plugins
- **Film Gallery**: https://rookie.neuronworks.co.uk/gallery
- **LLM Summary (`llms.txt`)**: https://rookie.neuronworks.co.uk/llms.txt
- **Official Skill (`skill.md`)**: https://rookie.neuronworks.co.uk/api/v1/agent/skill.md
- **Discord**: https://discord.gg/XkEhbZZZE
- **X**: https://x.com/xymzhs
