# Supersonic Shock-Capturing Solver

## Overview
`shockCapturingFoam` is a custom density-based, compressible fluid dynamics solver built in OpenFOAM. It is designed for high-speed aerodynamics (Mach > 1) and features a custom C++ diagnostic field to dynamically detect and visualize shock waves and Mach disks.

## Core Modifications
This solver extends the standard `rhoCentralFoam` engine (which utilizes Kurganov-Tadmor central-upwind schemes for supersonic shock stabilization). 

A custom `shockSensor` variable (`volScalarField`) was injected into the primary C++ solution loop. At every time step, it calculates the absolute magnitude of the pressure gradient (`mag(fvc::grad(p))`). When the flow becomes discontinuous across a shock front, the gradient spikes, allowing for precise 3D visualization of the shock structure in ParaView without relying on post-processing density gradients.

## Validation Case
Included is a modified `forwardStep` validation case simulating a Mach 3 wind tunnel impacting a physical step. The custom solver successfully captures the bow shock and subsequent reflection waves, writing the exact shock locations to the time directories.
