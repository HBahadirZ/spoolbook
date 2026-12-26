# Spoolbook: 3D Print Cost Calculator

A web app that reads filament use and print time from sliced files (`.gcode`, `.3mf`), works out what each 3D print really costs, helps you price it, and tracks your spools.

**Open it:** https://hbahadirz.github.io/spoolbook/

## Run locally

There is no build step. Serve the folder with any static server and open the address it prints:

```bash
npx serve .
```

## Layout

- `index.html`, `css/`, `js/` – the app
- `js/gcode.js` – reading sliced files
- `js/calc.js` – cost calculation
- `samples/` – sample files
- `sw.js`, `manifest.webmanifest` – offline use and installation
- `store-assets/` – store screenshots
