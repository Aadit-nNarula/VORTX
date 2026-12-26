[![Trishul Racing · VORTX launch film](VORTX.jpg)](https://github.com/Aadit-nNarula/VORTX/releases/download/v0.1.0/Trishul-Racing-VORTX-4K.mp4)

<div align="center">

# VORTX CFD

**A local wind tunnel for Apple Silicon**

[Download for macOS](https://github.com/Aadit-nNarula/VORTX/releases/download/v0.1.0/Vortx-CFD-0.1.0-macOS.dmg)　·　[4K launch film · 48s](https://github.com/Aadit-nNarula/VORTX/releases/download/v0.1.0/Trishul-Racing-VORTX-4K.mp4)　·　[Swift source](https://github.com/Aadit-nNarula/VORTX/raw/main/VORTX-Source.zip)

</div>

VORTX brings geometry inspection, OpenFOAM simulations and force histories into one native Mac workspace. Start with the Aero v3.3 car or bring your own STL. Cases and results stay on your Mac.

## Run your first case

1. **Install VORTX.** Open the DMG on an Apple Silicon Mac running macOS 15 or later. Drag Vortx into Applications.
2. **Set up the solver.** Install OpenFOAM v2606 for simulation and ParaView for rendered figures. The source archive includes a setup script and dependency notes.
3. **Load Aero v3.3.** Keep yaw at zero for the calibrated rotating wheels. Review the moving ground, inlet speed and reference area.
4. **Run a baseline.** Check mesh quality and watch the force histories settle. Find your case in `~/vortx/Projects`.

> [!IMPORTANT]
> This preview is ad-hoc signed and has not been notarized by Apple. macOS may block it. A native Windows build is unavailable.

![Aero geometry surrounded by flow lines in the launch film](Aerodynamics.jpg)
*Launch film artwork from Trishul Racing. Use solved fields for engineering decisions.*

## Inside the workbench

| Stage | Tools |
| --- | --- |
| Geometry | Orbit, wireframe, scale, yaw and topology checks |
| Physics | Laminar, k–ω SST and k–ε models, moving ground and wheel rotation |
| Meshing | Tunnel dimensions, local refinement and boundary layers |
| Analysis | Force histories, pressure maps and wake visualizations |

<details>
<summary><strong>Build from source</strong></summary>

Extract [VORTX-Source.zip](VORTX-Source.zip) and open the extracted folder in Terminal. With the Swift toolchain available, review the dependency script before running it.

```bash
bash Scripts/setup.sh
bash Scripts/build.sh
open build/vortx.app
```

For optional OBJ and STEP conversion, use `bash Scripts/setup.sh --cad`. The included README covers solver configuration and model limitations.

</details>

[Release notes and SHA-256 checksums](https://github.com/Aadit-nNarula/VORTX/releases/tag/v0.1.0)
