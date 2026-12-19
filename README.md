# automating-screenshots

Fastlane snapshot/screengrab reference for Claude Code / AI agents: automated App Store and Google Play screenshots, device sizes and localisation.

> **Credit:** this skill was created by **[Rahul Keerthi](https://github.com/rahulkeerthi)** and is published in
> [`rahulkeerthi/expo-toolkit`](https://github.com/rahulkeerthi/expo-toolkit/tree/main/skills/automating-screenshots) under the MIT License.
> This repository is a maintained copy by [@thisisfaizi](https://github.com/thisisfaizi): it pulls the
> original author's changes every week and adds my own updates on top. All credit for the original
> work goes to Rahul Keerthi. If you like it, star the [original repo](https://github.com/rahulkeerthi/expo-toolkit).

## Install

Copy or symlink `skills/automating-screenshots` into your skills folder:

```bash
git clone https://github.com/thisisfaizi/automating-screenshots-skill.git
ln -s "$PWD/automating-screenshots-skill/skills/automating-screenshots" ~/.claude/skills/automating-screenshots
```

## How this repo stays up to date

- The `upstream` branch holds the original author's files, unchanged.
- `main` = upstream + my changes. A weekly job merges new upstream commits into `main`.
- The original source and path are recorded in [`.upstream`](.upstream).

## Changes from the original

- New file [`skills/automating-screenshots/references/game-engines-and-play-limits.md`](skills/automating-screenshots/references/game-engines-and-play-limits.md):
  Play's ≤ 2:1 aspect rule vs tall phones (`wm size` fix), RGB-only output, capturing game engines that UI tests can't
  drive (test launch extras, `input motionevent` holds, scoring frames), and captioned frames with Pillow.
- References to `expo-toolkit` scripts (e.g. `npm run list-devices`) are kept as written by the
  original author; they work if you also install [expo-toolkit](https://github.com/rahulkeerthi/expo-toolkit).
