<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="Isal Nevada — backend and network developer" width="100%">
</picture>

### Isal Nevada — backend & network developer

I build backend services and network tooling that run unattended on Linux and Proxmox hosts: single-binary Go tools, Rust security tooling, TypeScript orchestrators, and SSH reverse tunnels that survive NAT and link drops. Most production repos are private; the public ones below are the parts I can show.

**Live now:** [stresser.cv](https://stresser.cv) — IP stresser web app (Next.js, L4/L7 load testing) · **Portfolio:** [github.com/malasahjagotwin/portfolio](https://github.com/malasahjagotwin/portfolio) (Next.js 16, bilingual ID/EN; the old `proxi.cc.cd` domain is offline — see [MISSIONS.md](./MISSIONS.md) domain note)

<p>
  <a href="https://go.dev"><img alt="Go" src="https://img.shields.io/badge/Go-334155?style=flat-square&logo=go&logoColor=38BDF8"></a>
  <a href="https://www.rust-lang.org"><img alt="Rust" src="https://img.shields.io/badge/Rust-334155?style=flat-square&logo=rust&logoColor=38BDF8"></a>
  <a href="https://www.typescriptlang.org"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-334155?style=flat-square&logo=typescript&logoColor=38BDF8"></a>
  <a href="https://nodejs.org"><img alt="Node.js" src="https://img.shields.io/badge/Node.js-334155?style=flat-square&logo=nodedotjs&logoColor=38BDF8"></a>
  <a href="https://www.kernel.org"><img alt="Linux" src="https://img.shields.io/badge/Linux-334155?style=flat-square&logo=linux&logoColor=38BDF8"></a>
  <a href="https://www.proxmox.com"><img alt="Proxmox" src="https://img.shields.io/badge/Proxmox-334155?style=flat-square&logo=proxmox&logoColor=38BDF8"></a>
  <a href="https://www.cloudflare.com"><img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-334155?style=flat-square&logo=cloudflare&logoColor=38BDF8"></a>
  <a href="https://www.docker.com"><img alt="Docker" src="https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=38BDF8"></a>
  <a href="https://github.com/features/actions"><img alt="GitHub Actions" src="https://img.shields.io/badge/Actions-334155?style=flat-square&logo=githubactions&logoColor=38BDF8"></a>
</p>

### Selected work

| Repo | What it does |
|---|---|
| **[portfolio](https://github.com/malasahjagotwin/portfolio)** | Bilingual (ID/EN) personal site on Next.js 16 App Router — Cache Components, Partial Prerendering, WCAG AA contrast targets. Docker + Caddy deploy. |
| **[proxmox-reverse-ssh](https://github.com/malasahjagotwin/proxmox-reverse-ssh)** | Exposes Proxmox CTs/VMs behind NAT through a public VPS via SSH reverse tunnels. Systemd units, auto-reconnect watchdog, [sshd hardening config](https://github.com/malasahjagotwin/proxmox-reverse-ssh/blob/main/docs/sshd-hardening.conf) (password auth off, root restricted). |
| **[rapidreset-api](https://github.com/malasahjagotwin/rapidreset-api)** | Zero-dependency Node.js broker + remote-worker runtime for HTTP/2 rapid-reset jobs: argv job protocol, capacity-aware dispatch, per-job watchdogs, cancel handling. |
| **[zhongkui](https://github.com/malasahjagotwin/zhongkui)** | LLM-assisted source-code security auditor (Rust): offline deterministic rules plus optional LLM triage. Dual MIT/Apache-2.0. |
| **[rtunnel](https://github.com/malasahjagotwin/rtunnel)** | Single-port reverse TCP tunnel in Go: agent on a public host, client dials out from behind NAT. Release workflow ships per-arch binaries. |
| **[sawitls](https://github.com/malasahjagotwin/sawitls)** / **[sawithttp](https://github.com/malasahjagotwin/sawithttp)** | Go TLS/HTTP stacks with browser-like ClientHello fingerprints (JA3), header-order and pseudo-header control. |
| **[agent](https://github.com/malasahjagotwin/agent)** | Single-binary client installer: curl-pipe-bash bootstrap, per-arch downloads, `--addr` override. |
| **[tokenharbor](https://github.com/malasahjagotwin/tokenharbor)** | Playwright automation that provisions Token Harbor accounts and mints API keys (credentials now live only in the private backup). |

Private production systems (load-testing platform, AI gateway, bots, game servers) stay private by design.

### How I work

- **Small deploys, signed commits.** SSH-signed commits, CI on every public repo, systemd/Docker units that restart themselves.
- **Measure, then ship.** Benchmarks and repro scripts before claims; `TODO` stubs only where a blocker is named.
- **Least privilege by default.** Password auth off, loopback-only bindings, secrets in a private repo — never in a public tree (cleaned up 2026-12-11, see below).
- **Notes in the open.** Short write-ups in [til](https://github.com/malasahjagotwin/til) when a debugging session taught something reusable.

### By the numbers

<p>
  <img alt="Public repos" src="https://img.shields.io/badge/public_repos-13-334155?style=flat-square">
  <img alt="Commits indexed" src="https://img.shields.io/badge/commits-417-334155?style=flat-square">
  <img alt="Pull requests authored" src="https://img.shields.io/badge/PRs_authored-29-334155?style=flat-square">
  <img alt="PRs merged" src="https://img.shields.io/badge/PRs_merged-22-334155?style=flat-square">
</p>

Achievements earned: **Pull Shark ×2 · Quickdraw · YOLO**. The next targets and the concrete steps to earn them are in [MISSIONS.md](./MISSIONS.md).

### Profile cleanup — 2026-12-11

- Credentials found in three public repos were moved to the private backup [`malasahjagotwin-private-backup`](https://github.com/malasahjagotwin/malasahjagotwin-private-backup) and redacted in place: `tokenharbor` (account passwords + live API keys), `agent` (control address), `tzy` (hardcoded RDP password → `secrets.RDP_PASSWORD`). **Those keys must be rotated** — anything that ever sat in a public tree is compromised.
- `proxi.cc.cd` no longer resolves (NXDOMAIN). The portfolio homepage and profile blog link were removed/repointed to [stresser.cv](https://stresser.cv); restore the portfolio domain or redeploy before relinking.
- Weak/empty repo descriptions were rewritten as one concrete sentence each; topics added where missing.

### Elsewhere

[Telegram](https://t.me/tanpoint) — @tanpoint
<br>
[Discord — Inference Hub](https://discord.gg/wQzgDVpAg5) — shared API access and inference
<br>
[stresser.cv](https://stresser.cv) — live load-testing platform (private codebase)

---

<sub>Commits are SSH-signed. · Missions & achievements plan: [MISSIONS.md](./MISSIONS.md)</sub>
