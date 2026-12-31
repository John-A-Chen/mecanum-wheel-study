# Findings so far

Status as of 21 Nov 2026: one print done, the second print is tonight, and there's no robot to test on yet.

Each number below is labelled with where it comes from:

- **CAD:** measured in SolidWorks.
- **Calculator:** from the [geometry calculator](https://john-a-chen.github.io/projects/mecanum-geometry.html).
- **Hand calc:** worked out by hand.
- **FEA:** from the finite element run described in section 5.
- **Print:** seen on a real part.

Nothing here has been load-tested.

![Latest wheel assembly](../images/wheel-assembly-latest-iso.png)

## 1. The wheel at a glance

| | Value | Source |
| --- | --- | --- |
| Wheel OD | 84.4 mm | Calculator: 2 × (d + r0) |
| Roller axis offset, d | 34.686 mm | CAD |
| Roller Ø at the middle | 15 mm | CAD |
| Roller angle | 45° | CAD |
| Hub | Two 2.5 mm plates with bent-up tabs; each roller sits between one tab from each plate | CAD |
| Roller axle | One M3 screw per roller, through a Ø3.2 roller bore and Ø3.4 tab holes | CAD |
| Hub bolts | 4 × M3 on a 40 mm PCD | CAD |
| Drive | 15 mm square bore | CAD |

![Front view](../images/wheel-assembly-latest-front.png) ![Side view](../images/wheel-assembly-latest-right.png)

## 2. Roller profile: trial and error, then the maths

**First attempt.** The roller profile was drawn as the lens between two Ø145 mm circles, which gives a 72.5 mm arc. The rollers were 15 mm across and about 32.5 mm long. The length was then trimmed until a roller fitted between the tabs, which sit 32.62 mm apart face to face. That gave the 31 mm roller that was printed.

![Roller profile from two circles](../images/roller-profile-45deg-geometry.png)
![Tab-to-tab gap measured in the assembly](../images/roller-mount-clearance-measurement.png)

**Then the maths.** The calculator models the roller axis tilted at 45° and checks three things:

- whether each roller covers its share of the circle;
- how much the rolling radius drops between rollers;
- whether the hub tabs clear the floor.

| Configuration | Coverage per roller | Drop in rolling radius | Gap between rollers | Tab clearance to floor |
| --- | --- | --- | --- | --- |
| 8 rollers, 31 mm (as printed) | 32.5° of 45° | 0.34 mm | 5.56 mm | **−0.03 mm** |
| 10 rollers, 31 mm | 32.5° of 36° | 0.13 mm | 1.25 mm | +0.06 mm |
| 10 rollers, 34.4 mm (exact) | 36° of 36° | 0 | 1.21 mm | **−0.27 mm** |
| 9 rollers, 38.3 mm (exact) | 40° of 40° | 0 | 3.11 mm | **−0.80 mm** |

Source: calculator presets.

What this means:

- **The 31 mm roller is too short for 8 rollers.** Each one covers only 32.5° of its 45° share, so the wheel bumps by 0.34 mm per roller, eight times a turn. Full coverage with 8 rollers needs 43.15 mm rollers.
- **On the 8-roller hub the tabs reach the floor** (−0.03 mm), so the wheel would ride on a tab corner between rollers.
- **Going to 10 rollers** brings the bump down to 0.13 mm with the same 31 mm roller, and the tabs just clear.
- **Full-coverage rollers** (34.4 mm for 10) remove the bump, but the tabs then hit the floor by 0.27 mm. The tab or flange needs reshaping before the exact rollers can work.

Exact-coverage roller sizes from the calculator (`roller_configs.json`):

| Rollers | Length | Arc radius |
| --- | --- | --- |
| 8 | 43.15 mm | 78.3 mm |
| 9 | 38.26 mm | 77.98 mm |
| 10 | 34.37 mm | 77.76 mm |

All three are 15 mm across with a 3.2 mm bore.

## 3. Hub design history

![Earlier assembly](../images/wheel-assembly-earlier-iso.png)

1. **v1–v3:** hex drive bore.
2. **v2:** added raised bosses for the clamp bolts.
3. **v4:** square drive, the version that was printed.
4. **v5 and the curved hubs (8 and 10 rollers):** the current work. The website commit "Chamfer the hub flange between tabs" is part of this.

![Hub plate, hi4](../images/part-hi4-front.png) ![Hub plate, hi5](../images/part-hi5-iso.png)

**Four bolts:** symmetrical, and they line up with the square drive.

## 4. First print

![Print plate in Bambu Studio](../images/bambu-plate-hub-plates-and-rollers.png)

Printed on a Bambu P1S, all ten parts on one plate, with the hub plates flat and the rollers standing on end.

![First print](../images/first-print-hub-plates-and-rollers.jpg)

| Part | Result |
| --- | --- |
| Hub plates | Clean. The bosses, tabs and square bore all formed. |
| Rollers (upright) | Stringy, with uneven ends. Not usable. |

The second print is tonight. Add the settings and results here afterwards.

## 5. Load check (FEA and hand calc)

**Target:** a 6 kg robot. A rigid four-wheel chassis rocks onto two diagonal wheels, so the design load is 29.4 N per wheel, all on one roller. The FEA load is twice that, 58.9 N, which puts 29.4 N on each plate's tab when the roller touches at its middle.

### Hub plate (FEA)

Linear static FEA of the 10-roller curved hub plate, run 24 Nov 2026: PLA (E = 3500 MPa, ν = 0.36), bore and bolt holes fixed, load on one tab hole, 51,000 quadratic tetrahedra. Solved with gmsh and scikit-fem, not SolidWorks Simulation. Two mesh sizes agree within 1%.

![FEA of the whole plate](../images/fea-plate-isometric.png)
![FEA close-up of the tab root](../images/fea-tab-root-close.png)

Colours run from 0 (blue) to 50 MPa (red). The shape is exaggerated 12 times.

| Case | Peak stress | FOS against 50 MPa |
| --- | --- | --- |
| All four wheels down (14.7 N per wheel) | 12 MPa | 4.1 |
| Design: two diagonal wheels (29.4 N per wheel) | 24 MPa | 2.1 |
| Design, contact at the roller's end | 48 MPa | 1.0 |

**Finding:** the weak spot in the plate is the **end of the relief slot at the tab root**. The tab hole sits 4.94 mm above the plate, so the load bends the 2.5 mm arm about its thin direction, and the slot end concentrates it. The plate meets FOS 2 for the design case with nothing to spare, and has no margin when a roller touches at its end. Printed PLA may also be weaker than 50 MPa.

An earlier hand calculation in this repo put the tab root at 1.7 MPa. That was wrong: it assumed the tab bends about its strong direction.

**Fixes to try:** a larger radius at the end of the relief slot, a thicker or wider arm, or a lower tab hole.

### Roller axle (hand calc)

| Item | Stress at 29.4 N | FOS |
| --- | --- | --- |
| M3 axle, 8 rollers, fully threaded zinc (4.8) | 262 MPa | **1.3** |
| M3 axle, 8 rollers, 8.8 cap screw on its plain shank | 132 MPa | 4.8 |
| M3 axle, 10 rollers, fully threaded zinc (4.8) | 214 MPa | 1.6 |
| M3 axle, 10 rollers, 8.8 on its plain shank | 108 MPa | 5.9 |

Use partly threaded M3 socket cap screws, class 8.8 or better, so the roller sits on the plain shank. That also stops the roller wearing on threads.

## 6. BOM and cost (10-roller wheel, estimate)

| Part | Qty | Spec |
| --- | --- | --- |
| Hub plate | 2 | PLA |
| Roller | 10 | TPU 95A for grip (PLA slips) |
| Roller axle | 10 | M3 × 45 socket cap, 8.8, partly threaded (M3 × 55 for 8 rollers) |
| Axle nut | 10 | M3 nylock |
| Washer | 20 | M3 flat, one each side of each roller |
| Hub bolt and nut | 4 + 4 | M3 socket cap and nylock; length from the assembly |

The estimate is **about A$4.70 per wheel** with bulk fasteners. Check the prices against a real cart.

For comparison, retail wheels on 21 Nov 2026 cost $5.07 each (48 mm, set of four) to $9.95 (60 mm, single). The printed wheel costs about the same as the cheapest set, and it's 84 mm across.

## 7. Open questions and next steps

- [ ] Second print: roller orientation and settings, and whether the ends come out clean.
- [ ] Pick 8 or 10 rollers. The 10-roller wheel is ahead on coverage, axle span and tab clearance.
- [ ] Reshape the tabs or flange so the exact-coverage rollers clear the floor.
- [x] Run the FEA at 58.9 N (done 24 Nov 2026: see section 5).
- [ ] Enlarge the relief-slot radius at the tab root, then rerun the FEA.
- [ ] Build a simple four-wheel test chassis. Nothing has been driven yet.
- [ ] Measure the real rolling smoothness and side slip on a floor.
