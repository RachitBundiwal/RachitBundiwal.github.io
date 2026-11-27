# Web3D portfolio

Interactive 3D projects for the browser, built with Three.js and custom GLSL shaders. Every model is generated in code; there are no 3D asset files.

| Project | What it shows |
| --- | --- |
| [`approval/`](approval/) | Photometric approval workspace: IES LM-63 parser (all symmetry types, TILT=INCLUDE) feeding a candela texture atlas, drag-and-drop placement in a street or office, GO / CONDITIONAL / NO-GO checks, house-side shields, GLB import, approval pack. Sample IES files in `approval/ies/` |
| [`luminaire/`](luminaire/) | Product page for a fictional LED roadway luminaire: scroll story, exploded parts, Type II–V optics with polar plot and isolux map, catalogue-number configurator, night-street integration with photometry |
| [`keyboard/`](keyboard/) | Product configurator: colourways, switch sounds synthesised with Web Audio, real-keyboard typing, hotspots, exploded layer stack, build code in the URL |
| [`lighting/`](lighting/) | Photometric layout tool: street and office scenes, IES-type candela distributions, per-fragment illuminance (inverse-square and cosine law), false colour, probe, uniformity and LPD |
| [`pintle/`](pintle/) | Scroll-driven story of a 15 kN LOX/methane pintle engine: explode, section cut, hot-fire with plume shaders and live telemetry |
| [`furnace/`](furnace/) | Blast furnace digital twin: shell temperature field from a data texture, cutaway shader, process controls, alarms and trends |
| [`gearbox/`](gearbox/) | Two-stage gearbox: involute gears generated from module and tooth count, phase-locked meshing, explode, x-ray, isolation |

Each project is a single `index.html`. Three.js 0.160 loads from jsDelivr through an import map, so there is no build step.

## Run locally

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Notes

- The pintle engine is an illustrative design point sized from first principles. The furnace uses a generic profile and simulated data. The luminaire, gearbox and keyboard are fictional products, and the keyboard's prices are sample values.
- Tested in Chrome on desktop and phone viewports.
