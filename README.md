<h1 align="center">Makan Sulaiman</h1>

<p align="center">
  Full-stack developer. I build internal tools, data pipelines and the infrastructure under them.
</p>

<p align="center">
  <a href="https://github.com/schiz0x00?tab=repositories">Repositories</a>
  &nbsp;·&nbsp;
  <a href="mailto:makan.midyaty@gmail.com">makan.midyaty@gmail.com</a>
</p>

---

### About

Mostly TypeScript and Python, with Rust and Go for when performance really matters and Rust for tools
that talk to hardware. Web applications, backend services, automation, and the Linux
infrastructure they run on, plus desktop and mobile apps when the tool needs to live there.

Day to day that means Next.js or Astro on the front, Node behind it, PostgreSQL
underneath, and Docker on Linux hosts I run myself — plus Playwright and n8n
where the work is automation rather than product.

Most of my work is in private repositories — what's public is below.

### Selected work

**[meridian](https://github.com/schiz0x00/meridian)** — Desktop console for SSH servers: live metrics, terminals, an SFTP browser and editor, Docker and Podman, scripts and alerts in one window. Connects over plain SSH and reads what a shell account can already see, so there is no agent to install and no telemetry. Electron, React, TypeScript, ssh2 and xterm.js. Early release, built and tested on Linux.

**[instadata](https://github.com/schiz0x00/instadata)** — Async Instagram media scraper, [on PyPI](https://pypi.org/project/instadata/). HTTP-first: a plain anonymous request is the default path, and the expensive tiers (impersonated TLS, authenticated sessions, a headless browser) only wake up when the cheap one stops working. Resumable per page, so an interrupted 8,000-post account restarts where it stopped instead of re-spending the rate-limit budget. Python 3.13, fully typed.

**[streamable-proxy](https://github.com/schiz0x00/streamable-proxy)** — Stateless streaming image and video proxy in Go, formerly image-proxy. Streams the origin response without ever buffering it — no cache, no storage, no processing — with HTTP Range support for video. SSRF-hardened (private, loopback, link-local and CGNAT ranges blocked, redirect targets checked), per-IP rate limiting, load shedding, host allowlist. Static binaries for linux and darwin on amd64 and arm64, images on GHCR.

**[mcp-browser](https://github.com/schiz0x00/mcp-browser)** — MCP server that gives Claude Code a headless browser: navigation, DOM interaction, screenshots, and full request/response traffic capture with aggregated summaries. TypeScript, Playwright over CDP, Streamable HTTP transport with session management, deployed behind Caddy via Docker Compose.

**[openrouter-mobile](https://github.com/schiz0x00/openrouter-mobile)** — Native iOS and Android app for an OpenRouter account: balance, spend and per-model analytics, API key management and the full model catalog, with no backend of its own. Expo SDK 57, React Native, strict TypeScript; VoiceOver and TalkBack labels on every figure and chart. Independent, not affiliated with OpenRouter.

**[vivobook-fancontrol](https://github.com/schiz0x00/vivobook-fancontrol)** — Fan control for the ASUS Vivobook Pro 15 (N6506MU) on Linux. The firmware offers three thermal profiles; this reverse-engineers the fan tables they write into the embedded controller and writes its own through the firmware's ACPI methods, with Secure Boot left on. A root daemon, a simple app, an advanced GUI and a CLI, in Rust.

Also: **[Fuel-Logger](https://github.com/schiz0x00/Fuel-Logger)** (offline fuel and vehicle-cost tracker, Expo), **[cpu-control](https://github.com/schiz0x00/cpu-control)** (CPU hotplug and cpufreq for hybrid Intel CPUs, Rust), **[kclaude](https://github.com/schiz0x00/kclaude)** (Plasma 6 widget for Claude Code usage limits).

in the works: **[socklytics](https://github.com/schiz0x00/socklytics)** — process-aware network observability for Linux in Rust and eBPF. Planning stage, no code yet.
