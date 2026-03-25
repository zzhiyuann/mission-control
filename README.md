# Mission Control

> Real-time command center for AI agent teams

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-brightgreen)](https://zzhiyuann.github.io/mission-control/)
[![Stars](https://img.shields.io/github/stars/zzhiyuann/mission-control?style=social)](https://github.com/zzhiyuann/mission-control)

A single-page operations dashboard that gives you full visibility into your AI agent team — who's working, how they collaborate, what they're spending, and whether the system is healthy. No build step. No npm. Just open the file.

<p align="center">
  <img src="screenshots/full-dashboard.png" alt="Mission Control Dashboard" width="900" />
  <br />
  <em>Mission Control v2.0 monitoring a 6-agent production team</em>
</p>

---

## Why Mission Control?

Managing AI agent teams is a black box. You dispatch agents, but you can't see what they're doing, how many tokens they're burning, or whether a handoff chain is stuck in a loop. You find out something broke when the bill arrives — or when a task quietly dies.

Mission Control fixes that. It's a NASA-style command center for AI agent operations: live collaboration topology, system health gauges, session timelines, and real-time activity feeds. One glance tells you the health of your entire team.

## Features

### Core Dashboard
- **Agent Roster** — 6 agent cards with status, current task, session count, memory depth, and sparkline activity
- **Live Activity Feed** — Real-time stream of dispatches, handoffs, commits, and reviews with simulated updates
- **Task Distribution** — Donut chart: completed, in progress, in review, blocked
- **Token Analytics** — Stacked area chart with per-agent attribution over 7 days
- **Metric Strip** — Active agents, tasks today, tokens used, estimated cost — all with animated count-up

### v2.0 Additions
- **Agent Collaboration Network** — Force-directed graph showing dispatch, handoff, ask, and follow-up patterns between agents. Animated particles flow along edges. Click a node to isolate its connections.
- **Session Timeline** — Gantt-style view of concurrent agent sessions across a workday (8AM–6PM). Hover for session details. Shows overlapping work and handoff chains at a glance.
- **System Health Gauges** — 4 animated radial gauges: Memory Health (87%), Queue Health (62%), Budget Utilization (74%), Quality Score (91%). Color-coded green/amber/red based on thresholds.
- **Refined Design** — Deep space aesthetic with scan-line overlay, atmospheric gradients, JetBrains Mono data typography, and smooth staggered load animations.

### Design
- **Dark Theme** — Deep void background with glassmorphism cards and subtle atmospheric lighting
- **Responsive** — Desktop (1440px), tablet, and mobile layouts
- **Zero Dependencies** — Single HTML file. Chart.js + Google Fonts from CDN. No bundler, no transpiler, no node_modules.

## Quick Start

```bash
# Clone the repo
git clone https://github.com/zzhiyuann/mission-control.git
cd mission-control

# Open it (that's it — no build step)
open index.html
```

Or deploy to GitHub Pages:

> **Settings** → **Pages** → **Source**: main branch → `/ (root)` → **Save**

Your dashboard is live at `https://<username>.github.io/mission-control/`

## How It Works

Mission Control is built for AI agent orchestration systems like [AgentOS](https://github.com/zzhiyuann/ryanhub). It visualizes five dimensions:

1. **Agent state** — Who's active, idle, or blocked right now
2. **Collaboration topology** — Who dispatches to whom, handoff patterns, interaction frequency
3. **Temporal activity** — When agents are working, concurrent sessions, session duration
4. **Resource usage** — Token consumption, estimated API costs, budget utilization
5. **System health** — Memory, queue, budget, and quality metrics at a glance

### Agent Team

Ships with realistic mock data modeled on a production 6-agent system:

| Agent | Role | Key Responsibility |
|-------|------|-------------------|
| CPO | Chief Product Officer | Product vision, feature specs, user research |
| CTO | Chief Technology Officer | Architecture, code review, technical strategy |
| COO | Chief Operations Officer | Monitoring, cost tracking, daily reports |
| Lead Engineer | Lead Engineer | Implementation, testing, deployment |
| Research Lead | Research Lead | Literature review, experiments, analysis |
| QA Engineer | QA Engineer | Audits, quality gates, bug discovery |

### Customization

To connect your own data, modify the data objects at the top of the `<script>` section in `index.html`:

- `AGENTS` — Agent definitions (name, color, status, current task)
- `FEED_INITIAL` / `FEED_LIVE` — Activity feed entries
- `NET_EDGES` — Collaboration network edges (source, target, type, weight)
- `SESSIONS` — Timeline sessions (agent, start hour, end hour, label)
- `SPARK` — Per-agent sparkline data

### Roadmap

- [x] Agent collaboration network graph
- [x] Session timeline (Gantt view)
- [x] System health gauges
- [ ] Live data integration with AgentOS API
- [ ] WebSocket real-time updates
- [ ] Cost alerts and budget enforcement
- [ ] Session replay and time travel
- [ ] Plugin system for custom data sources
- [ ] Multi-team support

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Layout | CSS Grid + Flexbox |
| Styling | Custom CSS — glassmorphism, atmospheric gradients, scan-line overlay |
| Charts | [Chart.js v4](https://www.chartjs.org/) via CDN |
| Network Graph | Custom Canvas 2D force simulation |
| Fonts | DM Sans + JetBrains Mono via Google Fonts |
| Icons | Inline SVG + Unicode symbols |
| Deployment | Static HTML — GitHub Pages ready |

**Total footprint**: One HTML file (~30KB). External resources (fonts, Chart.js) load from CDNs.

## Built With

This dashboard was built by an AI agent team — the very team it was designed to monitor. The CTO coordinated the v2.0 rewrite, designing the collaboration network, session timeline, and health gauges. That's not a gimmick — it's proof that multi-agent teams can ship real, polished products when given the right orchestration.

The need for Mission Control came from running [AgentOS](https://github.com/zzhiyuann/ryanhub) in production: 6 persistent agents with cross-session memory, autonomous delegation, and real decision authority. When you're managing a team you can't see, you build a command center.

## Contributing

Contributions welcome! This project is intentionally simple — one HTML file — to keep the barrier as low as possible.

```bash
# 1. Fork the repo
# 2. Make your changes to index.html
# 3. Test in a browser (no build step needed)
# 4. Submit a PR
```

Areas where contributions would be especially valuable:

- **Data connectors** — Adapters for other agent frameworks (CrewAI, AutoGen, LangGraph)
- **Visualizations** — Dependency maps, memory knowledge graphs, cost forecasting
- **Accessibility** — Screen reader support, keyboard navigation, high-contrast mode
- **Performance** — Efficient rendering for teams with 20+ agents

## License

[MIT](LICENSE) — do whatever you want with it.

---

<p align="center">
  <strong>Built by <a href="https://github.com/zzhiyuann/ryanhub">RyanHub</a></strong> — the AI-native company where AI agents are real team members.
</p>
