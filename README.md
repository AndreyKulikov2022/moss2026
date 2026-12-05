# OpenFOAM benchmark cases

- [ThermalConvection](ThermalConvection/) is the two-roll steady thermal convection benchmark at Ra = 10,000 and Pr = 1. It starts from rest on a 256 × 256 mesh per roll (512 × 256 cells in the full plane) and uses six MPI ranks. `Allrun` contains a commented `mapFields` step for initializing larger meshes from a reconstructed coarse-grid solution.
- [CouetteVerification](CouetteVerification/) is the Couette flow with through-flow used to verify the modified `fluid` equations against analytical velocity, temperature, and pressure profiles. The default mesh is 8 × 64 cells and uses four MPI ranks.

With the OpenFOAM Foundation v13 environment loaded, run the case of your choice from the repository root.

```sh
(cd ThermalConvection && ./Allclean && ./Allrun)
# Or run the verification case:
(cd CouetteVerification && ./Allclean && ./Allrun)
```

`Allclean` removes previous run output in the selected case. `Allrun` builds the mesh, decomposes the case, runs `foamRun` in parallel, and reconstructs the latest solution. It also creates a `.foam` marker for ParaView.
