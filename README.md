# c16-build

CI/CD templates for Commodore 16 (ACME + VICE) game projects. The C16 is the
Plus/4's TED machine with 16 KB of RAM, so this is the twin of
[plus4-build](../plus4-build): the same ACME assembler, the same builder image
(`git.teletypegames.org/build/plus4-builder`), the same load address (`$1001`)
and TED registers. What differs is the memory and the emulator model
(`xplus4 -model c16`).

- `example-makefile.make` — project Makefile: the shared targets
  (`build`, `run`, `check`, `clean`, see below) plus `deps`, `rebuild`,
  `rebuildrun`. `make run` starts VICE as a C16 (`xplus4 -model c16`).
- `.woodpecker.yaml` (written by New Game, not kept here) — a one-line
  marker (`platform: c16`): the full pipeline (version → build → package → upload → publish)
  is served by the update server's Woodpecker configuration extension — preview it with
  `curl "https://teletypegames.org/build/config?platform=c16"`.
- `we.metadata.json` (written by New Game, not kept here) — catalog metadata; the `version` field drives
  the pipeline's version step, the rest (`name`, `title`, `author`, `desc`, `site`,
  `repo`, `license`) goes into the catalog (`site` becomes the "Source Code", `repo` the
  "Repository" external link). `tags` holds the catalog's named tags (`{ "origin": "original", "content": "ai_assisted" }`
  on teletypegames.org; a tag left out keeps its catalog value).
- `example-tasks.json` — VS Code `.vscode/tasks.json`: the make targets as
  `warpengine` tasks (`build`, `clean`, `rebuild`, and `run (VICE)` in a local
  `xplus4 -model c16`).
- `hello/main.asm` — a Hello World: clears the screen and prints `HELLO WORLD`.
- `example-claude.md` → `CLAUDE.md` — the instructions a new project gives Claude:
  keep personal and private information out of the repository.
- `warp-template.json` — what *WarpEngine: New Game* in the WarpEngine Toolbox
  copies from this repo: the Makefile, the VS Code tasks and `hello/main.asm` as
  `main.asm`, so a new project builds (`make build`, or the served pipeline's
  `acme -f cbm -o <name>.prg main.asm`) and runs (`make run`) right away.
  The toolbox writes the marker, `we.metadata.json` and `README.md` itself.

## Dev container

`warp-template.json` has a `devcontainer` key that the WarpEngine Toolbox reads:
a new project gets `.devcontainer/` from `example-devcontainer.json` and
`example-devcontainer.Dockerfile` — the CI builder image the host names
(`{builderImage}`, the `plus4-builder`) plus git and a `dev` user — so a computer
with only Docker builds with the same toolchain as the pipeline. The tasks of
`example-devcontainer-tasks.json` are merged into `.vscode/tasks.json`: `dev image`
builds the container image, `play` builds the game and plays it in the host's web
runtime as a C16. VICE is not in the container: `run (VICE)` builds there and runs
the build in a local `xplus4 -model c16`.
The container editor gets its extensions from `example-devcontainer.json`: the
WarpEngine Toolbox, Makefile Tools (its configure prompts off; the Toolbox tasks
build) and the ACME cross-assembler extension. It also mounts the computer's Docker
socket, so the Toolbox manages the local engine's containers from inside the container.
For an existing game repo, *WarpEngine: Add Dev Container* adds it and merges
the tasks, keeping yours.

## Makefile contract

The Makefile has the targets every WarpEngine template shares: `build`, `run`,
`check` (local checks; the CI runs only the checks the marker turns on), `clean`.
`warp-engine check makefile` of the
[WarpEngine CLI](https://wiki.teletypegames.org/godoc/warp-engine-cli/latest/cmd/warp-engine/)
checks a project against it. `check` assembles the program; the web version is the
`.prg` in the host's EmulatorJS runtime, so there is no `web` target.

## Usage in a game repo

1. Copy `example-makefile.make` to `Makefile`, set `PROJECT` (and
   `TARGET` if the .prg name differs from `$(PROJECT).prg`).
2. Create `we.metadata.json` (the keys above) and fill it in;
   `name` must match `PROJECT`.
3. Create `.woodpecker.yaml` with the line `platform: c16` (add `name:` when the
   software name differs from the repo name; `media: d64` ships a disk).
4. Copy `example-tasks.json` to `.vscode/tasks.json`.

## C16 specifics

- 16 KB of RAM: `$0000`–`$3FFF`. A BASIC program starts at `$1001`; with the
  screen at `$0C00` and the colour RAM at `$0800` that leaves about 12 KB for
  code and data (`$1001`–`$3FFF`). The ROMs and the TED are mirrored above.
- A colour byte is `luminance << 4 | hue` (bit 7 flashes). Video is the TED at
  `$FF00`–`$FF3F` (`$FF15` background, `$FF19` border, `$FF1D`/`$FF1C` raster
  line); there is no VIC-II, no SID and no CIA.
- The keyboard is read through `$FD30` (column latch) and `$FF08`, like on the Plus/4.
- No ACIA (`$FD00`) and no user port (`$FD10`): those are the Plus/4's.
- The BASIC 3.5 and the KERNAL are the Plus/4's (`$FFD2` CHROUT, `$FFE4` GETIN),
  so a program that fits in 16 KB runs on a Plus/4 too.

## Player image

The pipeline's `package` step runs in `git.teletypegames.org/build/commodore-player`,
which lives in [c64-tools](../c64-tools) (`player.Dockerfile`): `commodore-pack c16
<name> <version>` wraps the `.prg` into yapeSDL bundles for linux-x64, win-x64 and
mac-arm64 (Apple Silicon), whose launchers set yapeSDL to the TED machine
(`EmulationLevel = 0`) with 16 KB (`RamMask = 3fff`) before autostarting the
program. On the web the release plays in the host's EmulatorJS runtime on the
`vice_xplus4` core, set to the C16 (`vice_plus4_model: C16 PAL`).
