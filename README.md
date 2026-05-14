<div align="center">
  <br/>
  <h1>The Claude Code Handbook</h1>
  <p><em>From zero to power user — 26,000+ lines of deep knowledge</em></p>
  <br/>
</div>

A comprehensive, mobile-optimized guide to mastering [Claude Code](https://claude.dev) — from installation to advanced multi-agent orchestration. Built as a static HTML site with interactive features, dark theme, and full mobile responsiveness.

## Chapters

| # | Chapter | Description |
|---|---------|-------------|
| 1 | [The Ultimate Claude Code Guide](ultimate_guide.html) | Full 11-chapter, 26K-line master reference |
| 2 | [Understanding Claude Code Models](basic.html) | Model selection, thinking modes, cost optimization |
| 3 | [AI Engineer, Not Just AI Chat](basic1.html) | Evolution from chat to autonomous engineering |
| 4 | [The Core Loop](core_loop.html) | Interaction patterns, context management, mental models |
| 5 | [Memory & Configuration](memory_config.html) | CLAUDE.md, settings, team configuration at scale |
| 6 | [Agents & Specialization](agents.html) | Custom agents, capability restrictions, design philosophy |
| 7 | [Skills & Automation](skills_md.html) | Reusable knowledge modules, triggers, bundling |
| 8 | [Hooks & Events](hooks.html) | Event system, security hooks, automation scripts |
| 9 | [Advanced Patterns](advance_pattern.html) | Multi-agent systems, orchestration, scaling |
| 10 | [Cheatsheet](cheatsheet.html) | Quick reference, accordion-style command lookup |

## Features

- **Fully responsive** — optimized for mobile, tablet, and desktop; no horizontal scroll
- **Interactive TOC** — sidebar navigation with smooth scroll on desktop, overlay drawer on mobile
- **Dark theme** — purple-gradient aesthetic with glassmorphism cards
- **Code blocks** — syntax-highlighted with copy-to-clipboard and horizontal scroll on narrow screens
- **Progress tracking** — reading progress bar and scroll-to-top button
- **Font size toggle** — adjustable reading size for comfort
- **Animated** — fade-in sections and subtle glow effects

## Tech Stack

- **Tailwind CSS** (CDN) — utility-first styling
- **Font Awesome** — icons
- **Google Fonts** — Inter + Fira Code
- **Vanilla JS** — no framework dependencies

## Usage

Clone and open any HTML file directly in your browser:

```bash
git clone https://github.com/YOUR_USER/YOUR_REPO.git
cd claude-code-handbook
open index.html
```

Or serve with any static file server:

```bash
npx serve .
```

## Mobile Optimization

All pages include:
- `overflow-x: hidden` on `<html>` and `<body>` to prevent page-level scroll
- `word-break: break-word` + `overflow-wrap: break-word` on all text elements
- `overflow-x: auto` with touch scrolling on `<pre>` blocks and tables
- Responsive breakpoints at 640px and 480px with reduced font/padding
- Touch-friendly padding on scrollable containers

## License

Content: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

---

<div align="center">
  <p>Built with <a href="https://claude.ai">Claude</a> by Anthropic</p>
  <p><em>Not official Anthropic documentation — a community resource</em></p>
</div>
