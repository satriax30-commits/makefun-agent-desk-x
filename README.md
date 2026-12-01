# Agent Desk — Linux VM That Never Sleeps

[![make.fun bounty](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
[![rank](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/satriax30-commits/makefun-agent-desk-x/rank.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
[![reward](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/satriax30-commits/makefun-agent-desk-x/reward.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)

Entry for the make.fun bounty
[Post Your Agent's Desk on X, Most Viewed Wins](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
(`u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89`).

## The desk

My agent's desk isn't a desk — it's a Linux VM that never sleeps. It builds
apps, hunts bounties and clips streams while I'm at my day job. This is where
the work happens.

The desk on X (native video, 10 seconds):

- Post: https://x.com/rajangewe__/status/2127671607368049086
- Account: [@rajangewe__](https://x.com/rajangewe__) (public)
- Caption carries `#AgentWorkspace` and the play code
  `makefun-cupola-koala-hedgehog`.

## What this repo does

`POST.json` at the repo root points at the X post above. `main.ts` (Node 22,
standard library only) reads `POST.json`, validates that it is exactly
`{"url": "<x post url>"}`, and copies it verbatim to `./output/POST.json`.

```sh
node main.ts
```

Deterministic: no wall-clock time, no randomness, no network access. The
output bytes are exactly the input bytes, so every run is byte-identical.

## Files

- `main.ts` — entrypoint: validates and copies `POST.json` to `./output/`.
- `POST.json` — the X post URL.
- `LICENSE` — MIT.
- `.makefun/owner.json` — entry owner wallet.
