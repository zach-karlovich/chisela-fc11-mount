# Chisela FC11 light mount

A 3D-printed mount that hangs a Wurkkos FC11 flashlight under a Silca Chisela computer mount, aimed 4.2° down. It slides onto the Chisela's rail and is held by one M3 screw. The light sits in a foam-lined cradle held by two zip ties.

![The printed mount on a Silca Chisela with an FC11 tied into its cradle](images/mount-with-light.jpg)

This is version 1. It fits, holds up to hard pulls by hand, and has been ridden, but a few checks are still open (see [Status](#status)). The write-up is at [karlovich.xyz/notes/chisela-fc11-mount](https://karlovich.xyz/notes/chisela-fc11-mount).

## Files

| File | What it is |
| --- | --- |
| `print/chisela-fc11-mount.3mf` | Ready to print. Bambu Studio project, oriented, with the settings below |
| `print/chisela-fc11-mount.stl` | The same part for any slicer, standing on its nose |
| `print/foam-template.3mf`, `.stl` | Optional. A flat template for cutting the cradle's foam liner |
| `cad/chisela-fc11-mount.FCStd` | The FreeCAD model. Every dimension is in the `Params` spreadsheet |
| `cad/chisela-fc11-mount.step`, `foam-template.step` | STEP files for other CAD tools |
| `fit-test/` | Small test shoes and rings for checking the fit before printing the whole part |

<img src="images/model.png" alt="Rendered model of the mount: the shoe with its rail slot and screw hole on top, and the half-round cradle below" width="360">

## Printing

Print in PETG, standing on its nose as it is in the files, with no supports. PLA softens at much lower temperatures, so it isn't a good choice for this part.

| Setting | Value |
| --- | --- |
| Layer height | 0.16 mm, first layer 0.20 mm |
| Walls | 5 |
| Infill | 100% |
| Nozzle / bed | 250 °C / 80 °C |
| Outer wall speed | 25 mm/s |
| Elephant-foot compensation | 0.15 mm |
| XY and hole compensation | 0 (the clearances are in the model) |
| Brim | 5 mm, cleared out of the neck slot afterwards |

On a Bambu P1S with a 0.4 mm nozzle it takes about 1.5 h and 10 g.

## Hardware

- M3 socket head screw. Start with M3×8 and check the length (below)
- M3 washer, 6.9 mm OD
- 1 mm closed-cell foam for the liner
- 2 zip ties, 4.4 mm wide
- Recommended: 1.5 mm Dyneema cord for a lanyard

**Screw length:** turn a long screw into the Chisela's empty hole by hand and count full turns until it stops. Each turn is 0.5 mm. The screw reaches 4.65 mm less than its length past the rail, so an M3×8 goes 3.35 mm in. Aim for at least 2.5 mm without bottoming out.

## Assembly

1. Slide the shoe onto the rail from the nose until it stops. The screw hole should line up.
2. Put the washer on the screw and tighten it to snug, **0.3 N·m at most**. Don't use threadlocker or strong solvents. They can crack PETG.
3. Cut the foam to line the cradle (the template makes this easy), with a hole over the screw so you can reach it later, and stick it in.
4. Snap the light in from below with the switch at 3 or 9 o'clock, and fit the two zip ties in their channels.
5. Tie a lanyard from the rear tie around the Chisela, with under 20 mm of slack, as a backup in case the screw snaps.
6. Retighten the screw after 24 hours and after the first ride. PETG settles a little under a clamped screw.

## Fit test

The rail's shape was measured where possible and estimated from photos elsewhere, so a print from a different printer or spool may fit differently. Print the fit test (`fit-test/fit-test.3mf`) first, find the piece that fits best on your rail, and set the matching values in the model's `Params` sheet. The part regenerates when a cell changes.

The shoes change one thing at a time from S1. The released part uses S2 and R1.

| Piece | Change | Params |
| --- | --- | --- |
| S0 | The shoe's floor only, to check its outline and screw hole against the rail | |
| S1 | Baseline: 0.35 mm side clearance, 1.9 mm slot, 1.2 mm lips with 1.1 mm overhang | `c_side` 0.35 |
| S2 | Tighter sides | `c_side` 0.25 |
| S3 | Looser sides | `c_side` 0.50 |
| S4 | Lower slot, 1.5 mm | `c_z` 0.10 |
| S5 | Thinner lips | `lip_t` 0.8 |
| S6 | Shorter lip overhang | `lip_over` 0.7 |
| S7 | The most forgiving: S3, S5 and S6 together | |
| R1 | 22.8 mm cradle bore, with 1 mm foam | `bore_clear` 0 |
| R2 | 23.2 mm | `bore_clear` 0.4 |
| R3 | 23.6 mm | `bore_clear` 0.8 |

## Status

Still open in version 1:

- The aim hasn't been checked against a wall. At 5 m the center of the beam should land about 367 mm below the light.
- Heat hasn't been measured with the light on turbo.
- The lips are thin. Check them for whitening or cracks after the first rides.
- The zip ties get in the way of charging the light, and the mount has to come off to reach the screw. Both are planned for version 2.

## License

[CC BY-SA 4.0](LICENSE). You can print, change and share this design, including commercially, as long as you credit it and share changed versions under the same license.

This design comes with no warranty. A mount that fails while you ride can drop the light, so check it before each ride. Not affiliated with Silca or Wurkkos.
