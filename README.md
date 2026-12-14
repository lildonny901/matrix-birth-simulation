# Matrix Birth Simulation

**A Matrix-style, real-data simulation of every person being born, on a spinning globe.** Births are drawn from World Bank demographics (population, birth rate, fertility, life expectancy, infant mortality, urbanization and more) and placed on real population centers. Connections between people are drawn as glowing links, with a deliberately small RAM footprint.

![Globe](screenshots/v3-globe.png)

## Features

- Live, data-driven birth stream on a 3D globe with filters by region and indicator.
- Per-person profiles, life paths, careers and outcomes driven by country statistics.
- **Beyond** mode: an alternate layer of realms, civilizations and parallel universes, including the ice wall.
- Street-level and satellite zoom into a chosen city.
- Light enough to run on a small server; one static page plus a tiny Python file server.

![Beyond - ice wall](screenshots/beyond2-icewall.png)
![Links](screenshots/v3-links.png)
![Street view](screenshots/street-main-satellite.png)

## Run it

~~~bash
python3 serve.py 8088     # static server with HTTP Range support
~~~

Map assets are not stored in this repository (third-party data): place MapLibre GL JS and PMTiles in `vendor/`, and a world PMTiles basemap (for example from Protomaps) at `tiles/world.pmtiles`. Statistical inputs come from the World Bank Open Data API and Natural Earth; `data/build.py` shows how the dataset is generated.

## Source code

The source code in this repository is encrypted with [git-crypt](https://github.com/AGWA/git-crypt) so it cannot be copied or misused.
The README, documentation, screenshots and user-facing install scripts stay readable.
Access to the source is available on request: open an issue or contact the repository owner [@lildonny901](https://github.com/lildonny901).
Once you have a key file: `git clone <repo-url> && cd <repo> && git-crypt unlock /path/to/key`.

## License

Copyright (c) 2026 Donny Buford. All rights reserved. See [LICENSE](LICENSE).
