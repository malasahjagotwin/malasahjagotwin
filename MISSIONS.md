# Achievement missions — malasahjagotwin

/Actionable plan to earn GitHub achievements. Baseline verified 2026-12-11 via `gh api`: 13 public repos, 417 commits indexed, 29 PRs authored, 22 merged, 2 issues. Existing achievements (from profile): **Pull Shark ×2, Quickdraw, YOLO**.

How GitHub tiers work (for Pull Shark / Star Struck): bronze = first tier, then silver/gold/etc. as counts grow. Pull Shark tiers by merged PRs: ×1 bronze (2), ×2 silver (16), ×3 gold (128), ×4 (1024). With 22 merged PRs the next Pull Shark tier is far — the realistic near-term wins are the binary/easy ones below. Star Struck needs stars on a single repo (16 / 128 / 512 / 4096 across tiers); currently 0 stars everywhere, so that is a long game.

## Tier 0 — this week (push the profile cleanup as PRs) → Quickdraw re-earn + Pair Extraordinaire start

1. Open **3 PRs** from feature branches in your own public repos and merge them the same day you open each one (within 5 minutes of opening = Quickdraw conditions; keep the PR tiny: one file, one purpose):
   - PR-A `malasahjagotwin/today-i-learned`: add one dated note from a real debug session.
   - PR-B `malasahjagotwin/portfolio`: fix any one lint/type issue found by `npm run typecheck`, or update the README deploy section with the offline-domain note.
   - PR-C `malasahjagotwin/proxmox-reverse-ssh`: bump a doc line (port reference) with a verified value.
2. **Pair Extraordinaire** needs co-authored merged commits across multiple repos. Add `Co-authored-by:` trailers on at least one merged commit in 3 different repos (a second human/agent account or a collaborator). Solo trailers to yourself do not count — GitHub requires a distinct co-author identity on the commit.

## Tier 1 — next 2 weeks

3. **Pull Shark ×3 progress:** you are at 22 merged PRs; ×3 (gold) needs 128. That is ~106 more merged PRs. Realistic cadence: ship the cleanup above as branch→PR→merge instead of direct pushes, 2–3 merged PRs/week across public repos = gold in ~9–12 months. Do not fabricate empty PRs — each must carry a real change (docs, CI fix, test, refactor).
4. **YOLO is already earned** (merge a PR without review). Nothing to do; keep using branch protection where it matters and direct merges where it does not.

## Tier 2 — growth (Star Struck)

5. **Star Struck:** needs 16 stars on one repo for bronze. Best candidate: `proxmox-reverse-ssh` or `zhongkui` (clear audience, real README). Steps: (a) add a 60-second demo GIF/screenshot to the README, (b) post in Proxmox/r/selfhosted + relevant Discord/Telegram communities with the demo, (c) pin the repo on the profile. Recheck weekly; do not buy stars.

## Tier 3 — hygiene PRs that also count

6. Turn every future fix into branch + PR + merge (above). This steadily feeds Pull Shark while keeping direct-to-main pushes for urgent fixes only.
7. File and close **2 real issues** (`gh issue create` with repro steps, fix, close) — GitHub tracks issue activity even though there is no dedicated issue badge; it strengthens the record behind the PR badges.

## Domain note — proxi.cc.cd (added 2026-12-11)

`proxi.cc.cd` is **dead**: DNS returns only the SOA record (no A/AAAA), `curl` exits 6 (could not resolve). It was the portfolio's Caddy site (`deploy/Caddyfile` defaults `SITE_ADDRESS` to `proxi.cc.cd`, VPS 159.223.93.196 in `compose.yaml`). Cleanup already applied: portfolio `homepage` cleared, profile `blog` repointed to the live https://stresser.cv. To revive: point DNS for `proxi.cc.cd` at the VPS, run `docker compose up -d --build`, verify `curl -sI https://proxi.cc.cd`, then restore `homepage` on `portfolio` and the README “Live now” line.

## Weekly checklist (copy to a GitHub issue and tick off)

- [ ] 1 branch→PR→merge in a public repo (counts toward Pull Shark ×3)
- [ ] 1 issue filed with repro, or 1 TIL note merged
- [ ] Check stars on `proxmox-reverse-ssh` / `zhongkui` (Star Struck progress)
- [ ] Rotate any credential that ever lived in a public tree (see private backup ROTATION.md)
