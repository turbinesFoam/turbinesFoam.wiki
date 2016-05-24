Compared with NREL's SOWFA, turbinesFoam

* Uses object orientation, so code for actuator lines (as a distinct class) can be reused in various contexts: cross- and axial-flow (a.k.a. vertical- and horizontal-axis) turbines, as well as standalone actuator lines.
* Uses OpenFOAM's `fvOptions` framework so the ALM can be "plugged in" to standard OpenFOAM solvers without customization.
* Is compatible with OpenFOAM 3.0.x, rather than 2.4.x.
* Uses OpenFOAM's `cellPointInterpolation` to detect actuator line element inflow velocity at an arbitrary point in a cell.
* Does not couple with NREL's FAST code.
* Has a lifting-line based end effects model.
* Does not have the Glauert tip loss correction, but this [should be added soon](https://github.com/turbinesFoam/turbinesFoam/issues/207).
* Implements four Leishman--Beddoes dynamic stall model variants.
* Has an added mass model.
* Contains two flow curvature corrections for cross-flow turbines.
* Does not model generators, pitch, or yaw controllers.
* Uses the single `fvOptions` dictionary to define all turbines or actuator lines.

For some ideas on making turbinesFoam and SOWFA work together, see this issue: https://github.com/turbinesFoam/turbinesFoam/issues/212.