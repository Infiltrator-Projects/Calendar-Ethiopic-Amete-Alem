> Historical notes for the previous implementation at `b1092cb7c8eb`. See the [current design](../README.md#design).

# Ethiopian Amete Alem Calendar

Amete Alem calendar semantics and display rules remain solely in this repository. Common 1.19.81 (a99ef676b0e43c7e645c81756e3fd38be0a54406) owns neutral arithmetic, coordinate conversion and public provider ABI. This provider builds the actual Common static library via its exact submodule, removing duplicate Common copies. Native releases embed the pinned source for offline builds, preserving regression tests.
