# Reproducibility Guide

This guide separates a software smoke test from reproduction of the manuscript
protocol. The former can be run directly from a recursive clone. The latter
also requires an identified thermal backend/checkpoint and a recorded seed
schedule; those details must never be inferred from helper-script defaults.

## 1. Retrieve the pinned source

```bash
git clone --recurse-submodules \
  https://github.com/sunyinghuan723/Thermal-ChipletPart.git
cd Thermal-ChipletPart
git submodule status --recursive
```

The exact revisions are recorded as gitlinks in each overview commit. Inspect
them with `git ls-tree HEAD ChipletPart DeepOHeat`; a leading `+` in
`git submodule status` means a submodule worktree is not at its recorded pin.

## 2. Prepare dependencies

Install a C++17 compiler, CMake, Boost (at least 1.71), Eigen3, and OpenMP.
METIS and GKlib are included in the ChipletPart submodule, and pugixml is built
from its vendored source. See [`ENVIRONMENT.md`](ENVIRONMENT.md) for the
observed machine and Python package versions.

For the closest reconstruction of the captured Python environment:

```bash
conda env create -f DeepOHeat/environment.yml
conda activate deepoheat-py38
```

For a smaller virtual environment containing only direct runtime dependencies,
use Python 3.8 and `DeepOHeat/requirements-core.txt`. See the DeepOHeat README
for CPU/GPU installation notes.

Confirm the effective runtime rather than assuming CUDA is usable:

```bash
python - <<'PY'
import numpy
import torch
print("numpy", numpy.__version__)
print("torch", torch.__version__)
print("cuda_available", torch.cuda.is_available())
print("cuda_devices", torch.cuda.device_count())
PY
```

`DeepOHeat/environment.yml` is a named, pinned Linux environment with its local
export prefix removed. It remains more platform-specific than
`requirements-core.txt` because it records CUDA and transitive packages.

## 3. Build and test

```bash
cmake -S ChipletPart -B ChipletPart/build -DCMAKE_BUILD_TYPE=Release
cmake --build ChipletPart/build --target chipletPart thermal_mvp_test -j 4
ctest --test-dir ChipletPart/build -R thermal_mvp_test --output-on-failure
```

ChipletPart currently compiles with `-march=native`; rebuild on each target
machine instead of redistributing the resulting binary.

Cost-only and mock smoke runs:

```bash
cd ChipletPart
./run_chiplet_test.sh ga100 --seed 1
./run_chiplet_test.sh ga100 --thermal-mock \
  --thermal-budget 300 --thermal-lambda-peak 0.01 \
  --thermal-grid 21 --thermal-cache --seed 1
```

The mock model tests encoding, objective plumbing, dumping, and caching. Its
temperatures are synthetic and must not be compared with the paper table.

## 4. Manuscript protocol

The manuscript describes five benchmarks and four modes:

| Manuscript name | Submodule testcase | Modes |
| --- | --- | --- |
| WS1 | `48_1_14_4_1600_1600` | Hom-Cost, Hom-Therm, Het-Cost, Het-Therm |
| WS2 | `48_2_14_4_1600_1600` | Hom-Cost, Hom-Therm, Het-Cost, Het-Therm |
| MP | `mempool_group` | Hom-Cost, Hom-Therm, Het-Cost, Het-Therm |
| EPYC | `epyc7282` | Hom-Cost, Hom-Therm, Het-Cost, Het-Therm |
| GA100 | `ga100` | Hom-Cost, Hom-Therm, Het-Cost, Het-Therm |

Reported protocol details:

- homogeneous modes use 7 nm;
- heterogeneous modes search `{7 nm, 10 nm, 45 nm}`;
- heterogeneous search uses 50 generations and population 50;
- each configuration is evaluated with ten random seeds, with the best result
  reported;
- cost-only final solutions are post-evaluated by DeepOHeat for a direct
  temperature comparison;
- thermal runs use `T_budget = 300 K`, `lambda_peak = 0.01`,
  `lambda_avg = 0`, and a `21 x 21` thermal grid.

The manuscript does not list the ten seed values. Consequently, the table can
be audited as a transcription, but an exact seed-level replay requires the
original run manifest. Do not substitute the helper's default seed and call the
result an exact reproduction.

## 5. Real backend template

For the intended multi-channel path, first obtain or train a compatible
`package_thermal` checkpoint. Then use explicit settings and relative paths:

```bash
cd ChipletPart
PACKAGE_CHECKPOINT=../artifacts/checkpoint_best.pt
./run_chiplet_test.sh ga100 \
  --thermal --thermal-backend package_thermal \
  --thermal-model "$PACKAGE_CHECKPOINT" \
  --thermal-python ../.venv/bin/python \
  --thermal-script ../DeepOHeat/package_thermal/infer_package.py \
  --thermal-budget 300 --thermal-lambda-peak 0.01 \
  --thermal-grid 21 --thermal-cache --seed 1
```

For heterogeneous search, add:

```text
--genetic --tech-nodes 7nm,10nm,45nm --generations 50 --population 50
```

The legacy backend uses `DeepOHeat/scripts/infer_package.py` and the original
2D power-map checkpoint. It ignores the package geometry/material/boundary
channels during prediction and is a compatibility/debug path, not an
interchangeable replacement for `package_thermal`.

## 6. What to record for every run

Record at minimum:

- overview commit and both submodule commits;
- benchmark, mode, technology set, seed, generations, and population;
- backend, exact checkpoint digest, Python/PyTorch/CUDA device information;
- budget, both penalty coefficients, grid size, ambient and HTC;
- whether the temperature is in-loop or final-only post-evaluation;
- base cost, objective, predicted peak/average temperature, partition count,
  technology assignment, runtime, and thermal instance/cache directory;
- build type, compiler version, CPU thread allocation, and GPU model.

Generated instances, checkpoints, raw logs, and result directories are not part
of this overview repository. Store them in an artifact archive with checksums
and publish only when their data and model licenses permit it.
