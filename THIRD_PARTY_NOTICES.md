# Third-Party Notices and License Boundaries

This file is a conservative inventory, not legal advice. The umbrella
repository contains overview/reproducibility metadata and two Git submodule
pointers. It does not relicense either submodule or any dependency.

## Submodules

### ChipletPart

- Packaged fork: <https://github.com/sunyinghuan723/ChipletPart_new>
- Referenced upstream project: <https://github.com/ABKGroup/ChipletPart>
- License record: `ChipletPart/LICENSE` in the submodule. It is labeled BSD
  3-Clause but also contains additional review-purpose wording; do not assume
  it is an unmodified standard BSD-3-Clause grant. Confirm redistribution terms
  with the upstream copyright holders before reuse.

Thermal integration and other local changes live in the fork. No separate
license is invented for those modifications by this notice. Users should
review the fork's history, provenance, and license file before redistribution.

The ChipletPart tree also contains or builds against:

- METIS and GKlib, pinned as nested Git submodules, with Apache-2.0 notices in
  `ChipletPart/METIS/LICENSE` and `ChipletPart/GKlib/LICENSE.txt`;
- pugixml 1.14, vendored source carrying its own MIT notice;
- Eigen, Boost, and an OpenMP implementation, supplied by the build
  environment or otherwise obtained under their own upstream terms.

Retain all notices contained in the submodule when redistributing source or
binaries.

### DeepOHeat

- Packaged fork: <https://github.com/sunyinghuan723/DeepOHeat_new>
- Project: DeepOHeat, “Operator Learning-based Ultra-fast Thermal Simulation
  in 3D-IC Design” (DAC 2023)
- License record: `DeepOHeat/LICENSE` in the submodule (MIT; copyright notice
  as supplied by the repository).

The fork includes original research code/checkpoints and added package-level
integration code. This notice does not make a separate licensing claim about
individual checkpoints, training data, generated labels, or later additions;
verify their provenance and applicable terms before redistribution.

Python packages installed from `DeepOHeat/requirements.txt`, including
PyTorch, NumPy, SciPy, scikit-learn, and matplotlib, remain governed by their
respective upstream licenses.

## Items not distributed by this overview

- Local HotSpot source/build products and HotSpot experiment directories are
  excluded from the umbrella repository. HotSpot has its own upstream terms.
- Cadence Celsius is referenced by the DeepOHeat research material but is not
  distributed. It is proprietary software governed by Cadence's terms.
- 3DBlox is mentioned by the manuscript but no verified 3DBlox implementation
  is packaged or claimed here. No 3DBlox license is granted or implied.
- The manuscript source, PDFs, raw experiment outputs, generated figures,
  caches, and trained package-level artifacts are excluded.

No standalone license is declared here for the umbrella documentation itself.
Public availability alone should not be interpreted as a grant of rights beyond
the explicit licenses and permissions in each component.
