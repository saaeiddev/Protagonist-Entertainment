# Protagonist Entertainment

Official website for Protagonist Entertainment — an independent entertainment group spanning film, animation, games, music and creative technology.

## Website

GitHub Pages URL: https://saaeiddev.github.io/Protagonist-Entertainment/

The site is a static HTML/CSS/JavaScript experience. GitHub Actions deploys the contents of the repository to GitHub Pages whenever changes are pushed to `main`.

## Experience and technology

- Responsive dark interface with orange accents and cinematic typography.
- Interactive 3D models powered by Google's `<model-viewer>`.
- Scroll reveals, animated ticker, mobile navigation and responsive layouts.
- No build step is required.

## 3D model credits

The GLB assets are hosted by Mint and are published under the Creative Commons CC0 1.0 Universal dedication:

- [Sci-Fi Soldier Character](https://mint.gg/free-3d-models/sci-fi-soldier-character)
- [Armored Samurai Mech](https://mint.gg/free-3d-models/armored-samurai-mech)
- [Robot Dog](https://mint.gg/free-3d-models/robot-dog)
- [Orange Humanoid Robot](https://mint.gg/free-3d-models/orange-humanoid-robot)
- [Sci-Fi Energy Sword](https://mint.gg/free-3d-models/sci-fi-energy-sword)

The site references these hosted GLB files directly. The 3D assets, Google Fonts and model-viewer library therefore require an internet connection.

## Related brand

[Azadi Studio](https://azadistudio.ir/) — a brand within the Protagonist creative network.

## Local preview

Run the following command from the repository root:

```bash
python -m http.server 8000
```

Then open http://localhost:8000 in a browser with WebGL support.
