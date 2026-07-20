# prism-guided-microgavage

Custom fabrication files for prism-guided microgavage of awake larval zebrafish during two-photon imaging.

These design files accompany the protocol:

> Arinel M., Matos-Fernández K.M., Naumann E.A. Microgavage of awake larval zebrafish for precise gut stimulus delivery during two-photon imaging. *STAR Protocols* (in preparation).

and the associated research article:

> Arinel M., et al. Gut distension evokes rapid neural dynamics in vagal and hindbrain populations of larval zebrafish. *iScience* (2026). https://doi.org/10.1016/j.isci.2026.116206

For the full step-by-step protocol, refer to the STAR Protocols manuscript above. This repository provides the source and print/cut-ready files for the custom hardware used in that protocol.

## Contents

| Folder | File | Format | Description |
|---|---|---|---|
| `stage/` | `custom-stage.ai` | Adobe Illustrator | Laser-cutter design for the custom plexiglass two-photon microscope stage. Includes the 1.625 in petri dish hole and the four micromanipulator mounting holes (0.0625 in). |
| `syringe-adapter/` | `syringe-adapter.stl` | STL mesh | Print-ready 3D-printable adapter to hold the Metcal syringe barrel on the Sutter MP-865 motorized micromanipulator. |
| `syringe-adapter/` | `syringe-adapter-assembly.f3z` | Autodesk Fusion archive | Editable source for the complete adapter, combining the base and collar bodies below. Use this to modify the full part. |
| `syringe-adapter/` | `syringe-adapter-base.f3d` | Autodesk Fusion | Editable source for the base that slides into the micromanipulator. |
| `syringe-adapter/` | `syringe-adapter-collar.f3d` | Autodesk Fusion | Editable source for the circular collar that the syringe is held by and passes through. |
| `syringe-holder/` | `narishige-syringe-holder.stl` | STL mesh | Print-ready 3D-printable holder to mount the syringe on the Narishige M-152 manual micromanipulator during needle calibration. |
| `syringe-holder/` | `narishige-syringe-holder.f3d` | Autodesk Fusion | Editable source for the syringe holder. |

## Usage notes

- **Stage (`.ai`):** Open in Adobe Illustrator or any vector editor that reads `.ai`/`.pdf`. Send to a laser cutter using your facility's standard cut/engrave settings. Material used in the protocol: plexiglass (acrylic). Verify the petri dish-hole diameter is smaller than your petri dish before cutting.
- **3D-printed parts (`.stl`):** Slice the `.stl` files with your printer's standard settings. No support-critical overhangs; orient for strength across the mounting interface.
- **Editing the 3D parts (`.f3d` / `.f3z`):** Open the Autodesk Fusion sources to modify tolerances or dimensions. For the syringe adapter, `syringe-adapter-assembly.f3z` is the combined part; `syringe-adapter-base.f3d` and `syringe-adapter-collar.f3d` are its two component bodies, provided separately so each can be adjusted independently. Re-export to `.stl` after editing to reprint.

## How to cite

If you use these designs, please cite the STAR Protocols manuscript above. A citable archived version with a DOI is available via Zenodo (see badge/DOI).

## License

These design files are released under the [Creative Commons Attribution 4.0 International License (CC-BY 4.0)](LICENSE). You are free to share and adapt the material for any purpose, provided you give appropriate credit.

## Contact

Technical questions on the hardware or protocol: Minel Arinel (marinel@salk.edu).
Lead contact: Eva A. Naumann (eva.naumann@duke.edu).
