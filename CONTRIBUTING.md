# Contributing to Viet Roads

English | [Tiếng Việt](CONTRIBUTING.vi.md)

Thank you for wanting to help build Viet Roads. This project is made by volunteers, and every contribution matters: code, models, textures, sound, map data, testing, documentation and translation.

Please read this whole page before opening your first pull request. It is short on purpose, and it explains the rules we care about most.

## Ways to contribute

- **Map data:** build or improve a region, check roads against real life, add speed limits and signs.
- **Assets:** 3D models (vehicles, buildings, props), textures, sound effects, music.
- **Code:** gameplay, vehicle physics, UI, tools for processing map data, performance work.
- **Testing:** try builds, especially on old PCs and low-end Android phones, and report what you find.
- **Documentation and translation:** guides, tutorials, translations between English and Vietnamese.

Look for issues labelled `good first issue` if you are new.

## Before you start

1. Check the existing issues and pull requests so you do not duplicate work.
2. For anything bigger than a small fix, **open an issue first** and describe what you want to do. This avoids wasted effort if the idea does not fit the project.
3. Starting a new map region? Open an issue to claim it so two people do not map the same area.

## Developer Certificate of Origin (DCO)

Every commit must carry a `Signed-off-by` line. By adding it, you certify the [Developer Certificate of Origin 1.1](https://developercertificate.org/), in short:

- You wrote the contribution, or otherwise have the right to submit it under this project's license; and
- You understand that the contribution and your sign-off are public and are kept permanently.

Sign off by committing with `-s`:

```bash
git commit -s -m "Add handbrake to truck controls"
```

Forgot? Fix the last commit with `git commit --amend -s --no-edit`. To sign off a whole branch: `git rebase --signoff main`.

Use your real name, or a name you are known by, and an email you control. A GitHub `noreply` address is fine.

## Development setup

1. Install **Git** and **Git LFS**, and run `git lfs install` once.
2. Install **Godot 4.7.2**, the standard build (not .NET).
3. Fork the repository, then clone your fork and run `git lfs pull`.
4. Open `project.godot` in Godot.

For map tooling you will also need **Python 3** and the packages listed in `tools/requirements.txt` (once it exists).

The project uses the **Compatibility** renderer. Please do not rely on Forward+ only features for gameplay or for anything the game cannot work without.

## Pull request workflow

1. Create a branch from `main`, for example `feature/handbrake` or `fix/road-gap`.
2. Keep each pull request focused on **one thing** and reasonably small.
3. Sign off every commit (`git commit -s`).
4. Write a clear description: what changed, why, and how you tested it. Add screenshots or a short video for anything visual.
5. If your change could affect performance, test on a low-end device if you can, and say what you measured.
6. Be patient and responsive in review. Maintainers review on a best-effort basis, since everyone is a volunteer.

**Commit messages:** a short imperative summary (about 70 characters or fewer), for example `Fix gap between road chunks`, followed by a blank line and more detail if needed.

## Code style

- GDScript follows the [official GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html): `snake_case` for functions and variables, `PascalCase` for classes.
- Use static typing where practical.
- [`gdtoolkit`](https://github.com/Scony/godot-gdscript-toolkit) (`gdformat` and `gdlint`) is recommended.
- Comment the **why**, not the obvious **what**.
- Keep scripts and scenes small and focused.

## Performance expectations

Viet Roads must stay playable on weak hardware. As a guide, aim for:

| Item | Guideline |
|---|---|
| Player vehicle | about 3,000 to 8,000 triangles |
| AI vehicle | about 500 to 2,000 triangles |
| Buildings, trees, signs | a few hundred triangles each |
| Textures | 128 to 512 px, combined into atlases where possible |
| Repeated objects (trees, poles, fences) | use `MultiMesh` |
| Meshes | provide LODs where it helps |
| Shadows and lights | prefer baked or vertex-colour lighting; real-time options must be optional |

These numbers are guidelines, not hard limits. If you need to go beyond them, explain why in your pull request.

## Contributing map data

- Road data comes from **OpenStreetMap (OSM)**. If a road is wrong in OSM, the best fix is usually to **correct OSM itself**, which helps everyone. Then regenerate the region.
- Game-specific corrections that do not belong in OSM can be stored as overrides next to the region data.
- **Do not use** Google Maps, other proprietary maps, or satellite imagery from sources that forbid it, and do not copy from copyrighted maps. Tracing from sources whose license allows it is fine; if in doubt, ask.
- Local knowledge is valuable: speed limits, road surface, signs, junction layouts. Tell us what you saw and where.
- The region pack format will be documented in `docs/`. Until then, please discuss in an issue before starting a new region.

## Contributing assets

- Make assets **original**, or use sources that are **CC0, CC BY or CC BY-SA 4.0 compatible**.
- Record the author, source, and license for each asset in [LICENSE-ASSETS.md](LICENSE-ASSETS.md).
- **No ripped assets** from other games, and no copyrighted material.
- **No real brands, logos or trademarks**, and no models of real vehicle makes or transport companies. Use original or generic designs.
- Follow the performance guidelines above and the naming rules in `docs/` once they exist.

## Licensing of contributions

- Code you contribute is licensed under **GPL-3.0**, the same as the project.
- Assets you contribute are licensed under **CC BY-SA 4.0** unless a different compatible license is agreed and recorded in `LICENSE-ASSETS.md`.
- Map data derived from OpenStreetMap remains under the **ODbL**.

## Reporting bugs

Open an issue and include:

- Game version or commit
- Operating system and device (for phones, the model and Android version)
- Graphics hardware, if known
- What you expected, what happened, and the steps to reproduce it
- Screenshots, video or logs, if they help

## Communication

- English and Vietnamese are both welcome in issues, pull requests and discussions.
- Be kind and assume good faith. Everyone here is a volunteer. See the [Code of Conduct](CODE_OF_CONDUCT.md).

Thank you for helping put Vietnam's roads into a game.
