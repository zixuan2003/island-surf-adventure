# 海岛冲浪大冒险 (Island Surf Adventure)

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/zixuan2003/island-surf-adventure/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/zixuan2003/island-surf-adventure/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

A complete, original open-world island game that plays offline in a desktop
browser from static files. Entry for the make.fun bounty
"Make the best open world game".

## Play

Open `game/index.html` in desktop Chrome. No build step, no network requests.

- Move: W/A/S/D or arrow keys (on-screen joystick on touch)
- Interact: E · Jump/trick: Space
- Buttons: run, jump, surf, interact, go fishing

Explore the island on foot, follow the golden beacon and minimap, talk to five
islanders （阿海、小渔、阿婆、灯塔爷爷、小满）, and finish six quests:
拜师学艺 → 海滩寻宝 → 椰林大丰收 → 码头钓鱼 → 夜光海星 → 冲浪决赛，
then free exploration. Day/night clock, levels, coins/gems/shells/coconuts/
starfish, landmarks (lighthouse, pier, beach, coconut grove), surfing and
fishing modes, synthesized sound.

## Layout

- `main.ts` — Node 22 program: copies `game/` and `screenshots/` to `out/`
  and writes `out/dossier.json`. Run with `node main.ts`.
- `game/` — the playable game (`index.html`, self-contained).
- `screenshots/` — 4 real screenshots (1280×720 JPEG), first is the cover.
- `vendor/makefun-game.ts` — copied unchanged from the make.fun starter kit.
- `LICENSE` — MIT.

## License

MIT, see `LICENSE`.
