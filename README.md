# GridMind, smart city energy for Algeria

The website of our entry for Huawei Tech4Connect 2026, where it won first place. It shows how a district could share the energy of its solar panels and of floors that turn footsteps into electricity.

## What is on the page

| Section | What it shows |
| :-- | :-- |
| Dashboard | A 48-hour view of solar production, footstep energy and demand, for 15 buildings |
| Floor | A walking character on a floor of tiles that sink and light up under each step |
| Power grid | How energy moves between the floor, the panels, the battery and the city |
| City and battery | 3D models that load only when they are on screen |
| Map | 20 regions of Algeria, with a score for each season |

The dashboard and the map run on example data inside the page. No real building is connected to it.

## Run it

```bash
npm install
npm run dev
```

Built with React, Vite, Three.js through React Three Fiber, and Recharts. [docs.tex](docs.tex) describes every component.
