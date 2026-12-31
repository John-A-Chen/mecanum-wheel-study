# MecanumWheelStudy

**A 3D-printable mecanum wheel you can resize and repair: printed hub plates, printed rollers and plain M3 hardware.**

![The wheel, from CAD to first print](images/demo.gif)

[Geometry calculator (try it in your browser)](https://john-a-chen.github.io/projects/mecanum-geometry.html) · [Findings so far](docs/findings.md) · [Project page](https://john-a-chen.github.io/projects/mecanum-wheel-study.html)

> **Status: in progress.** The hubs print cleanly; the rollers don't yet. Nothing here has been driven on a robot or load-tested. See [docs/findings.md](docs/findings.md) for what's known and what isn't.

## Why

When I took the subject that used mecanum wheels, I couldn't afford a set. My friends later paid about AUD 90 for four. Wheels are cheaper now, but you still can't pick the size, fix a broken roller, or see how the geometry works. This repo is the open version: the CAD, the maths and the print results, good and bad.

## Get it

[Download the repo as a ZIP](https://github.com/John-A-Chen/MechanumWheelStudy/archive/refs/heads/main.zip), or:

```sh
git clone https://github.com/John-A-Chen/MechanumWheelStudy.git
```

Then open the files you need:

| You want to | Open |
| --- | --- |
| Print the latest hub | `cad/hub-plate-10-roller-curved.3mf` (Bambu Studio) or `.STEP` |
| Print a roller | `cad/roller-31mm-arc.STEP` |
| Edit the design | `cad/*.SLDPRT` and `cad/*.SLDASM` (SolidWorks 2025) |
| Size a wheel of your own | the [geometry calculator](https://john-a-chen.github.io/projects/mecanum-geometry.html) |

The `print/` folder holds older v1 exports, which are kept for history.

## The wheel

| | |
| --- | --- |
| Diameter | 84.4 mm |
| Rollers | 8 or 10 at 45°, 15 mm across, on M3 axles |
| Hub | Two 2.5 mm printed plates with bent-up tabs, clamped by 4 × M3 on a 40 mm PCD |
| Drive | 15 mm square bore |
| Printer | Bambu P1S: PLA hubs; TPU recommended for the rollers |

Hardware per wheel (10 rollers):
- 10 × M3 × 45 partly threaded socket cap screws, class 8.8. The roller should ride on the smooth shank, not the thread.
- 10 × M3 nylock nuts.
- 20 × M3 washers.
- 4 × M3 hub bolts with nylock nuts.

Estimated cost: about A$4.70 per wheel with bulk fasteners. The full BOM and the load check are in [docs/findings.md](docs/findings.md).

## Repository layout

```
cad/      SolidWorks parts and assemblies, plus STEP and 3MF exports
print/    older print exports (v1)
images/   renders, sketches and print photos
docs/     findings: geometry, print results, load check, BOM
```

## Roadmap

- [ ] Rollers that print cleanly (orientation, TPU settings)
- [ ] Choose between 8 and 10 rollers
- [ ] Reshape the hub tabs so full-length rollers clear the floor
- [ ] FEA at the 6 kg design load
- [ ] Test chassis and a first strafe on a real floor
- [ ] A MakerWorld page with print profiles

## Contributing

Print reports are the most useful thing you can send, including failed prints. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE). Use it, change it, sell robots with it.
