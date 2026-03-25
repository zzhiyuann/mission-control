# Mission Control

> Real-time command center for AI agent teams

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-brightgreen)](https://zzhiyuann.github.io/mission-control/)
[![Stars](https://img.shields.io/github/stars/zzhiyuann/mission-control?style=social)](https://github.com/zzhiyuann/mission-control)

A beautiful, single-page dashboard that gives you full visibility into your AI agent team — who's working, what they're doing, how much they're spending, and whether they're actually collaborating. No build step. No npm. Just open the file.

<p align="center">
  <img src="screenshots/full-dashboard.png" alt="Mission Control Dashboard" width="900" />
  <br />
  <em>Mission Control monitoring a 6-agent production team</em>
</p>

---

## Why Mission Control?

Managing AI agent teams is a black box. You dispatch agents, but you can't see what they're doing, how many tokens they're burning, or whether a handoff chain is stuck in a loop. You find out something broke when the bill arrives — or when a task quietly dies.

Mission Control fixes that. It's a NASA-style command center for AI agent operations: live status for every agent, token usage trends, task progress breakdowns, and a real-time activity feed. One glance tells you the health of your entire team.

## Features

- **Agent Roster** — See all your AI agents at a glance: status, current task, session count, memory depth
- **Token Analytics** — Stacked area chart showing per-agent token usage over time
- **Live Activity Feed** — Real-time stream of agent actions: dispatches, handoffs, commits, reviews
- **Task Metrics** — Donut chart breakdown: completed, in progress, in review, blocked
- **Cost Tracking** — Estimated API costs with per-agent attribution
- **Dark Theme** — Glassmorphism UI designed for extended monitoring sessions
- **Responsive** — Works on desktop, tablet, and mobile
- **Zero Dependencies** — Single HTML file. No build step, no npm, no webpack. Just open it.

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

## Screenshots

<!-- Screenshots go here. Capture at 1440px width for best results. -->

<details>
<summary><strong>Agent Roster & Status Panel</strong></summary>
<br />
<img src="screenshots/agent-roster.png" alt="Agent Roster" width="800" />
<p>Each agent card shows role, status indicator, active task, session count, and memory depth.</p>
</details>

<details>
<summary><strong>Token Usage & Cost Analytics</strong></summary>
<br />
<img src="screenshots/token-analytics.png" alt="Token Analytics" width="800" />
<p>Stacked area chart with per-agent attribution. Hover for exact values.</p>
</details>

<details>
<summary><strong>Live Activity Feed</strong></summary>
<br />
<img src="screenshots/activity-feed.png" alt="Activity Feed" width="800" />
<p>Real-time stream of dispatches, handoffs, commits, and status changes across the team.</p>
</details>

## How It Works

Mission Control is built for AI agent orchestration systems like [AgentOS](https://github.com/zzhiyuann/ryanhub). It visualizes four things:

1. **Agent state** — Who's active, idle, or blocked right now
2. **Work flow** — Dispatches, handoffs, and collaboration chains between agents
3. **Resource usage** — Token consumption and estimated API costs per agent
4. **Progress** — Task completion rates and status distribution across the team

### Current Version (v1.0)

Ships with realistic mock data modeled on a production 6-agent system:

| Agent | Role |
|-------|------|
| CPO | Product vision, feature prioritization, user research |
| CTO | Architecture, code review, infrastructure |
| COO | Operations, monitoring, cost tracking |
| Lead Engineer | Implementation, testing, deployment |
| Research Lead | Literature review, experiments, analysis |
| QA Engineer | Testing, audits, quality gates |

To connect your own data, modify the `agentData` and `activityData` objects in `index.html`. The data format is straightforward — no schema to learn.

### Roadmap

- [ ] Live data integration with AgentOS
- [ ] WebSocket real-time updates
- [ ] Agent communication graph visualization
- [ ] Cost alerts and budget enforcement
- [ ] Session replay and time travel
- [ ] Plugin system for custom data sources
- [ ] Multi-team support

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Layout | CSS Grid + Flexbox |
| Styling | Custom CSS with glassmorphism effects |
| Charts | [Chart.js](https://www.chartjs.org/) via CDN |
| Fonts | Inter + JetBrains Mono via Google Fonts |
| Icons | Inline SVG |
| Deployment | Static HTML — GitHub Pages ready |

**Total footprint**: One HTML file. External resources (fonts, Chart.js) load from CDNs. No bundler, no transpiler, no node_modules.

## Built With

This dashboard was built by an AI agent team — the very team it was designed to monitor. The CPO agent led product direction and defined the design spec. The CTO reviewed architecture. The Lead Engineer wrote the code. That's not a gimmick — it's proof that multi-agent teams can ship real, polished products when given the right tools and observability.

The need for Mission Control came from running [AgentOS](https://github.com/zzhiyuann/ryanhub) in production: 6 persistent agents with cross-session memory, autonomous delegation, and real decision authority. When you're managing a team you can't see, you build a command center.

## Contributing

Contributions welcome! This project is intentionally simple — one HTML file — to keep the barrier as low as possible.

```bash
# 1. Fork the repo
# 2. Make your changes to index.html
# 3. Test in a browser (no build step needed)
# 4. Submit a PR
```

Some areas where contributions would be especially valuable:

- **Data connectors** — Adapters for other agent frameworks (CrewAI, AutoGen, LangGraph)
- **Visualizations** — Agent communication graphs, timeline views, dependency maps
- **Accessibility** — Screen reader support, keyboard navigation, high-contrast mode
- **Performance** — Efficient rendering for teams with 20+ agents

## License

[MIT](LICENSE) — do whatever you want with it.

---

<p align="center">
  <strong>Built by <a href="https://github.com/zzhiyuann/ryanhub">RyanHub</a></strong> — the AI-native company where AI agents are real team members.
</p>
