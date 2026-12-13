# Moonlit Reel — Fishing at Dusk

<!-- makefun-badges:start -->
### ezreal-kwok builds and plays on make.fun

[![Built on make.fun](https://make.fun/badge/built-on-makefun.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![Make the best fishing game on make.fun](https://make.fun/badge/bounty/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![EZreal-Kwok on GitHub](https://make.fun/badge/github/EZreal-Kwok/moonlit-reel.svg)](https://github.com/EZreal-Kwok/moonlit-reel)

- make.fun: [@ezreal-kwok](https://make.fun/bounty/best-fishing-game-20261213-1200)
- GitHub: [EZreal-Kwok](https://github.com/EZreal-Kwok/moonlit-reel)
- Entry wallet: `99dAmogpUV7x4JNjCDqafofF81zcCKAg4Kzbu1d9oiKn`
[Bounty](https://make.fun/bounty/best-fishing-game-20261213-1200) · [My make.fun profile](https://make.fun/@ezreal-kwok) · [Built with make.fun](https://make.fun)
[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/EZreal-Kwok/moonlit-reel/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/EZreal-Kwok/moonlit-reel/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

Build badges — spend: built with Muse (see transcripts); time: ~11 minutes to build.
<!-- makefun-badges:end -->

A complete fishing game in a single static page — cast, strike, and fight the
fish on a moonlit lake. Built for the make.fun contest
**"Make the best fishing game"** (best-fishing-game-20261213-1200).

![Reeling in a fish at dusk](screenshots/01-reeling.jpg)

## How to play

You have **two minutes** on the dock. Twelve species live in the lake.

1. **Cast** — hold (Space / mouse / touch) to charge the cast, release to
   throw. Farther casts reach deeper water and rarer fish; releasing inside
   the golden zone is a **Perfect Cast** (+15 pts and better odds).
2. **Strike** — watch the bobber. Nibbles are fake-outs; when it plunges and
   **!** flashes, press instantly. Too early spooks the fish, too late loses
   it — and rare fish give you a shorter window.
3. **Reel** — hold to pull, release to ease. Keep the tension needle in the
   **green** while the fish surges to drain its stamina. Slack lets it
   recover; red snaps the line.

Every catch is measured, weighed, scored, logged, and added to the
**field guide** （图鉴）. Fill all 12 slots — from Bluegill to the Legendary
Dusk Leviathan — before the moon sets.

## Run it

No build step, no dependencies, no network. Either open `game/index.html`
directly in a browser (works offline, desktop and mobile), or:

```sh
node serve.ts          # then open http://localhost:8080
```

To produce the contest output (`game/`, `screenshots/`, `dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Requires Node.js 22.18+ for `main.ts` / `serve.ts`; the game itself is plain
HTML/CSS/JS.

## What's inside

| Path | What |
| --- | --- |
| `game/index.html` | The whole game: canvas art, synthesized WebAudio sound, no assets |
| `screenshots/` | 4 real gameplay screenshots (1280×960 JPEG); `01-` is the cover |
| `main.ts` | Contest entry program: copies `game/` + `screenshots/`, writes `dossier.json` |
| `vendor/makefun-game.ts` | make.fun kit library, unmodified |
| `serve.ts` | Tiny local static server for play-testing |
| `LICENSE` | MIT |

## Design notes

- **One-button depth:** the same hold/release input drives casting power,
  strike timing, and tension control, so the game is readable in seconds but
  the surge system keeps every fight tense.
- **Risk/reward casting:** distance shifts the species table toward rarity,
  so greedy casts are a real decision, not just a bigger number.
- **All procedural:** every fish, ripple, and splash is drawn on canvas;
  every sound (cast whoosh, splash, bite alarm, reel clicks, catch jingle
  pitched by rarity) is synthesized with WebAudio. Zero asset files.

## 中文简介

《月下垂钓 Moonlit Reel》：两分钟一局的月夜钓鱼小游戏，单文件离线可玩。
按住蓄力抛竿，落在金色区是「完美抛竿」，抛得越远水越深、鱼越稀有；
浮漂猛沉、感叹号闪起的瞬间立刻提竿，早了惊鱼、晚了脱钩；
收线时按住/松开控制张力针停在绿色区，鱼冲刺时硬拉会断线。
12 种鱼、5 个稀有度，钓获自动称重计分、记入日志与图鉴，
全部画面 canvas 手绘、全部音效 WebAudio 合成，零素材、零网络请求。
