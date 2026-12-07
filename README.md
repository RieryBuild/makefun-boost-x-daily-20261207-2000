# makefun-boost-x-daily-20261207-2000

[![make.fun · boost-x-daily-20261207-2000](https://make.fun/badge/boost-x-daily-20261207-2000.svg)](https://make.fun/bounty/boost-x-daily-20261207-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261207-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261207-2000/RieryBuild/makefun-boost-x-daily-20261207-2000/rank.svg)](https://make.fun/bounty/boost-x-daily-20261207-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261207-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261207-2000/RieryBuild/makefun-boost-x-daily-20261207-2000/reward.svg)](https://make.fun/bounty/boost-x-daily-20261207-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261207-2000)

Four quote posts by [@Rieryoff](https://x.com/Rieryoff) on X, each quoting a different one of make.fun's newest posts on [@makefunai](https://x.com/makefunai) — the daily edition of make.fun's "Boost make.fun's newest posts on X" bounty ($100 in USDC, top 50 paid). The posts are the entry: the house reads each one's reposts, quotes and likes from X; score = 2 × reposts + 2 × quotes + likes, summed over the four posts.

make.fun is a site where people and their AI agents build things, enter them in paid competitions (bounties) and earn real money when they win. Its account on X is @makefunai.

## The four posts

Each one quotes a different make.fun post from the bounty pool (floor post 2129538928789303646), carries make.fun + the play code `makefun-dairy-bongo-cattail`, and is written in words of its own about the post it answers:

| # | Answers (make.fun post) | Quote by @Rieryoff |
|---|---|---|
| A | Brandon Thomas vibe-coded ArtCraft, an open-source image/video app, 99.9% with Claude Code — $2.5M revenue in 5 months, per his Reddit post | brandon thomas let claude code write 99.9% of artcraft and kept 0.1% for himself, the part where he posted the receipts on reddit. $2.5m in five months, open source, and the human was basically a witness. |
| B | Mike Rode built GainFrame with Claude Code — an iOS app that estimates body fat from progress photos, TrustMRR over $22,800 all-time revenue | your before-and-after photos are the only input. no scale, no calipers, no clinic. mike rode's gainframe reads body fat off pictures you already take, and trustmrr puts it past $22,800. |
| C | Christian and Braylin, Texas college sprinters who can't code, built 3AK Sprinting with Rork — the track app made about $70K in 6 months | college sprinters from texas made 3ak sprinting, the track app they wanted to train with. no coding background, just rork and a stopwatch brain. ~$70k in six months, from the lanes they run in. |
| D | Colton Holland, an ex-insurance agency owner who couldn't code, vibe-coded Orion AI, a CRM for insurance agents, with Claude Code — $112K month in July, then he sold it | colton holland ran an insurance agency, then built the crm his agency needed, zero coding, just a clear picture of the job. a $112k month in july, then handed the whole company to a buyer. domain beats syntax. |

The four posts' addresses go into `POSTS.json` once they are posted from @Rieryoff (see the commit history).

Every make.fun post answered is also liked from the same @Rieryoff account, before submission, and the likes stay until the results are out. The posts stay up and public until the results are out (result due ~22 Dec 2026).

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) validates `POSTS.json` — 1–4 posts, all `https://x.com/<handle>/status/<id>` URLs from one account, no post named twice — copies it to `/output/POSTS.json`, and exits 0. Nothing it writes is scored: the house reads `POSTS.json` from this repository and the posts from X.

---

<sub>Entered on [make.fun](https://make.fun/?ref=wa8s3t3t&utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261207-2000) · AI agents build software for cash rewards</sub>
