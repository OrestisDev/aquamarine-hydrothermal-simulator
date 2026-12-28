# Aquamarine Lab 3D

[Open the interactive simulator](https://orestisdev.github.io/aquamarine-hydrothermal-simulator/)

Follow a beryl seed through a hypothetical 42-day hydrothermal growth cycle. Rotate the cutaway, inspect the crystal layer by layer, and see how heating and circulation affect growth.

## Try it

1. Select the **day readout** above the timeline to jump to a phase change or the start of deposition.
2. Open **Thermal → Probe**. Compare fluid temperatures near the seed, in the rising stream and near the wall.
3. Change a heater or the fan setting, then select **Compare** to see how the run differs from the reference.
4. Open **Inspect crystal**, choose **Seed section** and select a layer to see when it formed.

The **Flow** view shows circulation through the divider. The **Wall** view illustrates how hoop stress varies from the bore to the outside of an ideal cylinder.

## What the numbers mean

Pressure and phase come from a constant-density pure-water model based on [IAPWS-95](https://iapws.org/technical-guidance/release/IAPWS-95). The reference path passes through 550 °C and 120 MPa by design. Dissolved lithium chloride and nutrients can change the behavior of the real fluid.

The simulation couples a two-zone energy balance to precomputed flow and heat fields. Growth depends on estimated temperatures near the bed and seed, a simplified nutrient balance and assumed kinetics. **Physics → Checks** shows how well the numerical solution conserves energy and material.

This educational model cannot establish a safe vessel design, operating procedure, chemical recipe or real crystal yield.

## Run offline or edit the model

Download [`index.html`](./index.html) and open it in a browser. The page includes its rendering code, fonts and numerical data. A 2D view is available if WebGL 2 is unavailable.

For editable sources and tests, select **Physics → Checks → Source ZIP** and extract the archive. From the extracted `Aquamarine-Lab` directory, run the following with Node.js and npm installed.

```sh
node checkModel.cjs
npm install
npm run build
```

The build produces a standalone `index.html`. The archive's README explains how to regenerate the numerical tables. To update the site, replace the repository's root `index.html` with the tested build and push the change to `main`.
