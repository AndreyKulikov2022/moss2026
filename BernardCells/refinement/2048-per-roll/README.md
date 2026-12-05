# BernardCells at 2048 × 2048 cells per roll

This profile uses 4096 × 2048 cells across two rolls, six MPI ranks, and a steady-state residual target of `1e-9`. It writes a checkpoint every 100 iterations.

Use Foundation OpenFOAM v13 and the reconstructed iteration 1885 of the converged 1024 × 1024-per-roll case. From the repository root, copy the base case and apply the overrides in a fresh directory.

```sh
(
    set -e
    source_case=/absolute/path/to/the/1024-per-roll-case
    target_case=/absolute/path/to/a/new/2048-per-roll-case

    mkdir "$target_case"
    cp -R BernardCells/0 BernardCells/constant BernardCells/system "$target_case/"
    cp BernardCells/Allrun BernardCells/Allclean "$target_case/"
    cp BernardCells/refinement/2048-per-roll/system/* "$target_case/system/"

    cd "$target_case"
    blockMesh > log.blockMesh 2>&1
    mapFields -consistent -sourceTime 1885 -mapMethod cellPointInterpolate \
        -noFunctionObjects "$source_case" > log.mapFields 2>&1
    ./Allrun
)
```

`mapFields` initializes time 0 from the coarser checkpoint. The coded temperature conditions in `0/T` evaluate the analytical profiles at the target plate faces when OpenFOAM updates the boundaries. `Allrun` decomposes the mapped fields, runs the six ranks, and reconstructs the latest output on success.
