<p align="center"><sub>BARROS SPATIAL &nbsp; / &nbsp; RESIDENTIAL VISUALIZATION</sub></p>
<h1 align="center">Solace — Arroyo</h1>
<p align="center"><strong>How much of a garden can you see from a 543-square-foot home?</strong></p>
<p align="center"><a href="https://barros-arroyo.netlify.app/"><img src="docs/badges/launch.svg" alt="Explore in browser"></a> &nbsp; <a href="https://apotheosys1982.github.io/solace-arroyo/watch.html"><img src="docs/badges/watch.svg" alt="Watch 47 seconds"></a> &nbsp; <a href="https://github.com/Apotheosys1982/solace-arroyo/raw/refs/heads/main/docs/index.html"><img src="docs/badges/download.svg" alt="Download 16.13 MB"></a></p>

[![A timber and plaster garden home framed by palms](docs/cover.jpg)](https://barros-arroyo.netlify.app/)

Walk past the citrus planters and look through the glass beside the porch chairs. Step inside, turn toward the garden and compare the view through the window with the reflections you saw outside.

<table><tr><td width="33%"><img src="docs/one.jpg" alt="Porch glazing"><br><sub>Porch glazing</sub></td><td width="33%"><img src="docs/two.jpg" alt="Living room"><br><sub>Living room</sub></td><td width="33%"><img src="docs/three.jpg" alt="Bedroom"><br><sub>Bedroom</sub></td></tr></table>

**Website update** · Share the live link for a scene preview or use Add to Home Screen to save its icon. To rebuild the Netlify edition, run `python3 build-site.py` with Python 3.10 or newer in a fresh checkout. Publish only `site-dist/`. The downloadable edition in `docs/` is unchanged.

## First steps

| | Controls |
|---|---|
| Begin | Choose **Guided tour** to follow the camera or **Explore home** to take control. |
| Walk | Drag to look around. Move with **W A S D** or the arrow keys. Press **H** to hide the controls. |
| Compare rooms | Open **Floor plan** to jump to another room or adjust the canopy and quality settings. |

## Inside the build

The video uses the full edition. The browser and download buttons open the compact edition of the same one-bedroom plan. Fine surface details can differ between the two.

**RenderForge V2** · WebGL 2 · Single-file HTML · [Walkthrough MP4](https://apotheosys1982.github.io/solace-arroyo/walkthrough.mp4)

For offline use, [download the HTML file](https://github.com/Apotheosys1982/solace-arroyo/raw/refs/heads/main/docs/index.html) and open it in desktop Chrome with hardware acceleration enabled. If GitHub shows a file preview, choose **Download raw file**. No local server or package installation is needed.

This showcase contains the playable build, in-engine captures and an edited walkthrough. [File checksums](SHA256SUMS) · [Third-party notices](THIRD-PARTY.txt) · [ShieldCN badges](docs/badges/sources.txt)

---

**More from BARROS Spatial** &nbsp; [Frontier Ground](https://github.com/Apotheosys1982/frontier-ground) · [Aether Observatory — Ascendant](https://github.com/Apotheosys1982/aether-observatory) · [WHITEOUT — Beyond the Ridge](https://github.com/Apotheosys1982/whiteout-beyond-the-ridge)

## Public presentation

[Open Solace — Arroyo](https://barros-arroyo.netlify.app/) · [Install identity and release notes](presentation/RELEASE.md)

[![Public preview for Solace — Arroyo](presentation/files/barros-card-7f80310ece.jpg)](https://barros-arroyo.netlify.app/)

## Shared renderer

This offline edition embeds [RenderForge v2.0.0-rc.2](https://github.com/Apotheosys1982/barros-renderforge/releases/tag/v2.0.0-rc.2). The scene owns the architectural plan, glazing regions, material images and camera route. See [engine lock](renderforge.lock.json) and [recovery evidence](BLACKBOX.json). The compact and full texture profiles are compared separately.
