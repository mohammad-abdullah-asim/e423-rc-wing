# Eppler 423 RC Wing: Open-Source CAD with Internal Structure

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24974520.svg)](https://doi.org/10.5281/zenodo.24974520)

A buildable SolidWorks model of a 2.1 m built-up RC wing using the high-lift **Eppler 423** airfoil. The internal structure is modelled, not just the outer shape: ribs, shear webs, aft spar, D-box, root-bay sheeting, flaps and ailerons with hinge strips, servo bays and wire routing. The carbon spar tube and the wing joiner are not modelled; the ribs have holes for the tube. Laser-cut rib files, printable 1:1 rib templates and drawings are included.

![E423 wing, full view](images/wing-full.png)

## Why this exists

Most free wing models online show only the outer skin, or a simple rib-and-spar sketch. This one models the structure piece by piece, so you can see how the parts fit together and cut real parts from it.

It was designed for the **2016 rules of DBFC** (an RC aircraft design competition held at GIKI, Pakistan): a twin-boom pusher aircraft with a maximum span of 2.5 m, a maximum weight of 3 kg, a 300 g payload, and takeoff within 60 ft. Those rules called for a lot of lift at low speed, which is why the wing uses the Eppler 423, an airfoil designed for high maximum lift at low speeds. The tail-boom attachment has been removed from this public version, so the wing can be adapted to other aircraft.

![Internal structure with the D-box sheeting hidden](images/wing-internal.png)

## Key specifications

| Item | Value |
|---|---|
| Airfoil | Eppler 423 (E423), same along the whole span, no washout |
| Panel length | 1,000 mm (two panels) |
| Span (assembled) | about 2.1 m, including a 110 mm centre section (not modelled) |
| Root chord / tip chord | 280 mm / 210 mm (straight taper, straight trailing edge) |
| Wing area | about 0.52 m² |
| Aspect ratio | about 8.6 |
| Wing thickness at the spar | about 35 mm at the root, 26 mm at the tip |
| Ribs | 14 per panel, about 78 mm apart (the tip bay is shorter; exact positions on drawing sheet 1); 3 mm thick, except the root rib (4 mm), the tip rib (5 mm) and the flap and aileron end ribs (2 mm) |
| Main spar | 16 mm carbon tube at 30% chord, full length (**not modelled**; the ribs have 17 mm holes for it) |
| Shear webs | 3 mm, one on each side of the spar-tube hole, in every bay |
| Aft spar | 3 mm web pieces at 68% chord, in every bay |
| D-box | 1 mm sheet top and bottom, from a solid leading-edge block back to the front shear web |
| Root-bay sheeting | 1 mm, top and bottom, from the root rib to rib 3, between the rear shear web and the aft spar |
| Trailing edge | 10 × 3 mm strip; the ribs stop 10 mm short of it |
| Hinge line | 72% chord, 1 mm hinge gap |
| Flaps | inboard, rib 4 to rib 9; designed for up to 40° down |
| Ailerons | outboard, rib 9 to rib 13; designed for ±20° |

## How the structure works

- **Ribs** give the wing its shape. Each one is cut to the E423 outline at its own chord length.
- **Main spar.** The design uses a 16 mm carbon tube running the full length of the panel at 30% of the chord, near where the wing is thickest. It carries most of the bending load. The tube itself is not in the model: the ribs have 17 mm holes on the spar line, and two 3 mm shear webs sit in each bay between the ribs, one on each side of the hole.
- **Aft spar.** 3 mm web pieces in each bay at 68% chord. It gives the hinge line a solid backbone.
- **D-box.** The front of the wing is sheeted with 1 mm sheet on top and bottom, back to the front shear web, around a solid leading-edge block. This closed "D"-shaped box resists twisting.
- **Root-bay sheeting.** The first two bays (root rib to rib 3) are sheeted top and bottom back to the aft spar, making the most heavily loaded part of the wing a stiff closed box.
- **Flaps and ailerons** are separate parts, hinged at 72% chord on hinge strips with slots for the hinges. Their front edges are bevelled to clear their travel: flaps designed for 40° down, ailerons for ±20°.
- **Servo bays.** One for the flap (between ribs 6 and 7) and one for the aileron (between ribs 10 and 11). Each has a removable 1.5 mm hatch on the underside of the wing with a 5 mm mounting frame on it, so the servo sits inside the wing. The flap and aileron each have a solid block next to their servo bay for the control horn.
- **Wire routing.** 10 mm holes through ribs 1 to 10 carry the servo leads from the servo bays to the root.
- **Root joint.** The panels join with a carbon joiner rod and an aft pin. The 4 mm root rib has the 17 mm spar-tube hole and a 4.7 mm hole aft of it for the pin, with a 3 mm plate just behind it that has a matching hole. The joiner rod, the pin and the centre section are not modelled. The intended joint: a straight 13.8 mm solid carbon joiner rod, 410 mm long, passing through a 110 mm centre section and 150 mm into each panel's tube, with the aft pin stopping the panel from twisting. The spar line is swept back 2.8°, so each panel sits turned 2.8° forward and one straight rod can pass through both tubes.

![Section through the spar](images/section.png)

| Root joint | Servo bay |
|---|---|
| ![Root joint](images/root-joint.png) | ![Servo bay](images/servo-bay.png) |

## Not included

- **Carbon spar tube** (not modelled; the ribs have 17 mm holes for a 16 mm tube)
- **Joiner rod, aft pin and centre section** (not modelled)
- **Tail-boom attachment** (removed from this public version; add your own to suit your aircraft)
- **Covering film** behind the D-box (not modelled)
- Off-the-shelf hardware: servos, horns, pushrods, hinges and screws

## Files

```
e423-rc-wing/
├── cad/                    SolidWorks files (zipped, with the drawing files) and a STEP file
├── rib-templates/          DXF rib outlines for laser cutting, plus printable 1:1 PDF templates
├── drawings/               PDF drawings with key dimensions
├── images/                 renders
├── e423-wing-preview.stl   3D preview (click it on GitHub to rotate the model)
├── CITATION.cff
├── LICENSE.md
└── README.md
```

- **SolidWorks:** made in SolidWorks 2026. It opens in that version or newer.
- **No SolidWorks?** Open the `.step` file in Fusion 360, Onshape, FreeCAD, CATIA or almost any other CAD program.
- The model contains one wing panel. Mirror it to make the other side.

## Building notes

- **Ribs:** laser-cut them from the DXF files (1:1 scale, millimetres), or print the PDF templates at 100% and cut by hand. Each template page has a 100 mm check square, so measure it before cutting to confirm your printer didn't scale the page. Cut 2 of each piece (one per panel).
- **Part thicknesses** (from the model):
  - ribs: 3 mm; root rib (rib 01): 4 mm; tip rib (rib 14): 5 mm; flap and aileron end ribs: 2 mm
  - shear webs and aft-spar webs: 3 mm
  - D-box and root-bay sheeting: 1 mm
  - trailing-edge strip: 10 × 3 mm
  - servo hatches: 1.5 mm
- **Also needed (not modelled):** a 16 mm carbon tube for the main spar, the 13.8 mm carbon joiner rod and the aft pin.
- **Glue:** the webs are separate short pieces, one per bay, glued between the ribs. The spar tube runs continuously through the ribs.

## Status and limitations

- **Design complete, not yet built or flight-tested.**
- Strength and weight figures from the design process are estimates. Check them for your own aircraft and loads before building.
- No washout is built in. Stall strips near the tips are an option if tip stall is a concern.

## How to cite

If you use or adapt this design, please credit it. Use the **"Cite this repository"** button on GitHub, or cite the DOI [10.5281/zenodo.24974520](https://doi.org/10.5281/zenodo.24974520), which always points to the latest version.

## License

This work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt it for any purpose, including commercially, as long as you give credit. See `LICENSE.md`.

## Credits

- **Author:** Mohammad Abdullah Asim, Islamabad, Pakistan
- **Airfoil coordinates:** Eppler 423, from Airfoil Tools (which takes them from the UIUC Airfoil Coordinates Database).
- **Acknowledgement:** design calculations and modelling guidance were worked out with the help of Claude, an AI assistant made by Anthropic. All modelling was done by the author.
