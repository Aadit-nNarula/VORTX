![VORTX](logo.png)

# VORTX CFD
### Trishul Racing · External aerodynamics for Apple Silicon

[Download for Mac](https://github.com/Aadit-nNarula/VORTX/releases/download/v0.1.0/Vortx-CFD-0.1.0-macOS.dmg) · [4K launch film](https://github.com/Aadit-nNarula/VORTX/releases/download/v0.1.0/Trishul-Racing-VORTX-4K.mp4) · [Source archive](VORTX-Source.zip)

## First run
1. On macOS 15 or newer, open the DMG and drag Vortx into Applications. This build is ad-hoc signed and has no Apple notarization.
2. Install OpenFOAM v2606 for simulations and ParaView for rendering. See the README in the source archive for setup instructions.
3. Start a new project with Aero v3.3. Check geometry, reference area and speed before running the solver.
4. Review mesh quality and convergence before comparing drag and lift.

## Build
Extract VORTX-Source.zip and run `bash Scripts/build.sh` in the extracted folder with the Swift toolchain installed.

The SwiftUI desktop app requires Apple Silicon. Windows is currently unsupported.
