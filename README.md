<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="Isal Nevada — backend and network developer" width="100%">
</picture>

# Isal Nevada — backend & network developer

Backend & network developer — network protocols, HTTP/TLS client stacks, and backend services in Go, Rust, and TypeScript, plus the self-hosted infrastructure they run on. Most of what I build is small, single-binary tooling that keeps running without supervision. More about me in [portfolio](https://github.com/malasahjagotwin/portfolio).

### <img src=".github/assets/icons/zap.svg" width="18" alt=""> What I build

- <img src=".github/assets/icons/lock.svg" width="16" alt=""> **Protocol & networking** — [sawit-tls](https://github.com/malasahjagotwin/sawit-tls) (TLS for Go with browser-like ClientHello fingerprints and low-level handshake access, BSD-3-Clause), [sawit-http](https://github.com/malasahjagotwin/sawit-http) (HTTP/1.1 and HTTP/2 client for Go with per-request header order and pseudo-header control, BSD-3-Clause), [rtunnel](https://github.com/malasahjagotwin/rtunnel) (single-port reverse TCP tunnel in Go: a lightweight agent on a public host accepts connections from clients behind NAT).
- <img src=".github/assets/icons/globe.svg" width="16" alt=""> **Backend & web** — [portfolio](https://github.com/malasahjagotwin/portfolio) (bilingual (ID/EN) personal portfolio on Next.js 16 App Router with Cache Components, Partial Prerendering, and WCAG AA contrast targets).
- <img src=".github/assets/icons/shield.svg" width="16" alt=""> **Security tooling** — [zhongkui](https://github.com/malasahjagotwin/zhongkui) (LLM-assisted source-code security auditor: offline deterministic rules plus optional LLM triage, MIT OR Apache-2.0).
- <img src=".github/assets/icons/link.svg" width="16" alt=""> **Infrastructure** — [proxmox-reverse-ssh](https://github.com/malasahjagotwin/proxmox-reverse-ssh) (expose Proxmox CTs and VMs behind NAT through a public VPS using SSH reverse tunnels; runs as systemd units and reconnects when the link drops).

### <img src=".github/assets/icons/star.svg" width="18" alt=""> Selected work

- <img src=".github/assets/icons/link.svg" width="16" alt=""> **[rtunnel](https://github.com/malasahjagotwin/rtunnel)** — Go. Single-port reverse TCP tunnel in Go: a lightweight agent on a public host accepts connections from clients behind NAT.
- <img src=".github/assets/icons/terminal.svg" width="16" alt=""> **[sawit-http](https://github.com/malasahjagotwin/sawit-http)** — Go. HTTP/1.1 and HTTP/2 client for Go with per-request header order and pseudo-header control.
- <img src=".github/assets/icons/lock.svg" width="16" alt=""> **[sawit-tls](https://github.com/malasahjagotwin/sawit-tls)** — Go. TLS for Go with browser-like ClientHello fingerprints and low-level handshake access.
- <img src=".github/assets/icons/shield.svg" width="16" alt=""> **[zhongkui](https://github.com/malasahjagotwin/zhongkui)** — Rust. LLM-assisted source-code security auditor: offline deterministic rules plus optional LLM triage.
- <img src=".github/assets/icons/globe.svg" width="16" alt=""> **[portfolio](https://github.com/malasahjagotwin/portfolio)** — TypeScript / Next.js 16. Bilingual (ID/EN) personal portfolio on Next.js 16 App Router with Cache Components, Partial Prerendering, and WCAG AA contrast targets.
- <img src=".github/assets/icons/gear.svg" width="16" alt=""> **[proxmox-reverse-ssh](https://github.com/malasahjagotwin/proxmox-reverse-ssh)** — Shell / systemd. Expose Proxmox CTs and VMs behind NAT through a public VPS using SSH reverse tunnels; runs as systemd units and reconnects when the link drops.

### <img src=".github/assets/icons/compass.svg" width="18" alt=""> How I work

- <img src=".github/assets/icons/check.svg" width="16" alt=""> **Correctness at the protocol layer.** Fingerprints, header order, and handshake details are tested, not eyeballed.
- <img src=".github/assets/icons/activity.svg" width="16" alt=""> **Deterministic first, model second.** In [zhongkui](https://github.com/malasahjagotwin/zhongkui) the reproducible rules run offline; LLM triage is opt-in on top.
- <img src=".github/assets/icons/book.svg" width="16" alt=""> **Small, self-hosted, restarts itself.** systemd and Docker units with auto-reconnect; notes in [today-i-learned](https://github.com/malasahjagotwin/today-i-learned) when a session taught something reusable.

---

<sub>Commits are SSH-signed. · [github.com/malasahjagotwin](https://github.com/malasahjagotwin) — all public repos</sub>
