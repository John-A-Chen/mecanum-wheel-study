# Contributing

Thanks for looking. This is a small study project, so contributions are simple.

## Most useful: print reports

If you print any part, open a **Print report** issue. Failures help as much as successes. Include:

- the printer, filament and slicer settings (layer height, walls, infill, orientation, supports);
- which file you printed;
- a photo of the result;
- whether it fitted, and what you had to file, drill or force.

## Found a design problem?

Open a **Design problem** issue with the part, what's wrong (fit, clearance, strength, geometry) and a screenshot or measurement if you have one.

## Changing the CAD

1. Fork the repo and make a branch.
2. Edit in SolidWorks 2025 or later. If you use something else, add a STEP export alongside your change.
3. Export a **STEP** of every part you change, and a 3MF if it's meant to be printed.
4. Give files descriptive names, like the existing ones: `hub-plate-10-roller-curved`, not `Part3`.
5. Open a pull request saying what changed, why, and whether you've printed it.

Please don't commit SolidWorks lock files (`~$*`). The `.gitignore` already skips them.

## New to this?

Issues labelled **good first issue** don't need SolidWorks. Most are printing, measuring or documentation jobs.
