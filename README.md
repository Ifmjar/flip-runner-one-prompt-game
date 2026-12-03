# FLIP RUNNER — one prompt, one game

[![make.fun · post-x-the-agent-builds-a-game-from-20261202-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/Ifmjar/flip-runner-one-prompt-game/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/Ifmjar/flip-runner-one-prompt-game/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)

My AI agent built a tiny browser game from a single prompt while I watched,
and I filmed it for a $100 bounty on [@makefunai](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800).

make.fun is a site where people and their AI agents build things, enter them
in paid competitions (bounties) and earn real money when they win. Try it
with my referral link: https://make.fun/r/20hyksg9

## The game

**FLIP RUNNER** — a robot sprints on its own and flips gravity between the
floor and the ceiling. One button to flip, dodge the purple spikes, grab the
golden bolts. One HTML file, no libraries, bright cartoon style.

- `game.html` — the whole game. Open it in a browser and play:
  **Space / click** flips gravity. Score climbs with distance, +10 per bolt.
  One hit on a spike ends the run.
- `game.html?autoplay=1` — the autopilot plays it (used for the video
  footage: real gameplay, score 0000 → 0239, no edits).

## The video

`agent-builds-a-game.mp4` in the entry folder (not in this repo): 31.5 s,
1920×1080 — the prompt, the agent writing the code, the finished game
running, and make.fun's referral end card with my code `20hyksg9`.

## The entry

- `main.ts` (Node 22, standard library only) copies `POST.json` to
  `/output`, where the gate reads the X post's address.
- `POST.json` holds the post's address once it is posted on X.
- Bounty: https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800
- Play code: `makefun-bridge-melon-halibut`
