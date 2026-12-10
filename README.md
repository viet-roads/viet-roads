# Viet Roads

**An open-source, community-built driving game of Vietnam.**

English | [Tiếng Việt](README.vi.md)

> **Status: pre-alpha, early development.** There is no playable build yet. Star or watch the repository to follow progress, and see [CONTRIBUTING.md](CONTRIBUTING.md) if you would like to help.

---

## What is Viet Roads?

Viet Roads is a free, open-source driving game set in Vietnam. It is inspired by games such as Euro Truck Simulator 2, but it is built in the open, by the community, for the roads of Vietnam.

You will start behind the wheel of a **truck**. Later versions aim to add **buses, coaches and taxis**, as well as a **free-roam** mode where you simply drive. The map is built **region by region** from real-world data and community knowledge, then stitched together until it covers the whole country.

## Goals

- **Vietnam first.** Real roads, real junctions, real speed limits, built from open data and local knowledge.
- **Runs on modest hardware.** A low-poly, PS2-era look (think GTA: San Andreas) so that old laptops and low-end Android phones can play. Powerful machines get optional extra quality settings.
- **Built by the community.** You do not need to be a programmer to help. Mapping a region, making a model or testing a build all count.
- **Free and open.** Code under GPL-3.0, assets under CC BY-SA 4.0.
- **Made by people.** We do not accept AI-generated code. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Planned features

None of the following is implemented yet. This list describes where the project is heading.

- Truck driving with believable weight, suspension, gears and braking
- Buses, coaches and taxis, each with their own kind of work
- Free-roam driving
- A region-based map of Vietnam, built from OpenStreetMap data plus community corrections
- Day and night, weather
- Jobs, cargo and a simple economy
- Keyboard, gamepad and touch controls
- Scalable graphics settings, from low-end phones to strong PCs
- Mod support

## Roadmap

- [ ] **Phase 0:** repository, licenses, contribution rules, empty Godot project
- [ ] **Phase 1:** a truck that feels good to drive on flat ground, including on a low-end Android phone
- [ ] **Phase 2:** a pipeline that turns OpenStreetMap data into drivable roads (a 5-20 km test route first)
- [ ] **Phase 3:** first public demo build, with video and screenshots
- [ ] **Phase 4:** community launch, first complete region, documented region pack format
- [ ] **Later:** more vehicle types, economy, AI traffic, region stitching, modding

## Tech

| | |
|---|---|
| Engine | [Godot](https://godotengine.org/) 4.7.x (standard build, not .NET) |
| Language | GDScript, with C++ (GDExtension) for performance-critical parts if needed |
| Renderer | Compatibility (OpenGL), so the game runs on low-end hardware |
| Map data | [OpenStreetMap](https://www.openstreetmap.org/) |
| Target platforms | Windows, Linux, Android |

## Getting started (for developers)

The project skeleton is still being set up, so this section will grow. For now:

```bash
git clone https://github.com/viet-roads/viet-roads.git
cd viet-roads
git lfs install
git lfs pull
```

Then open `project.godot` with **Godot 4.7.2** (the standard, non-.NET build) once it exists in the repository.

## Contributing

All kinds of help are welcome: code, 3D models, textures, sound, map data, testing, documentation and translation. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. In short:

- Pull requests must **not** contain AI-generated code.
- Every commit must be signed off (`git commit -s`), following the Developer Certificate of Origin.
- Please be kind. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Map data and attribution

Road and map data comes from **OpenStreetMap**: © OpenStreetMap contributors, available under the [Open Database License (ODbL)](https://www.openstreetmap.org/copyright). Other data sources, where used, are listed in [LICENSE-ASSETS.md](LICENSE-ASSETS.md).

## License

- **Code:** GNU General Public License v3.0, see [LICENSE](LICENSE).
- **Assets** (models, textures, audio and similar): Creative Commons Attribution-ShareAlike 4.0, see [LICENSE-ASSETS.md](LICENSE-ASSETS.md), which also lists asset sources.
- **Map data derived from OpenStreetMap** stays under the ODbL.

## Disclaimer

Viet Roads is an independent project. It is not affiliated with or endorsed by SCS Software, any vehicle manufacturer, or any transport company. All product names, brands and logos belong to their respective owners. Vehicles and signage in this game use original designs.

## Community

- Issues and Discussions: on this repository
- Discord: _coming soon_

English and Vietnamese are both welcome everywhere in the project.
