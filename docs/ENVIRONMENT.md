# Environment

The following profile was observed on the development server. It documents a
known working reference, not a minimum hardware requirement. Hostnames, network
addresses, user names, and machine-specific absolute paths are intentionally
omitted.

## Observed host

| Component | Observed value |
| --- | --- |
| Operating system | Rocky Linux 8.10 |
| CPU | 2 x Intel Xeon Platinum 8462Y+ |
| Hardware threads | 128 total |
| Memory | 314 GiB |
| GPU | 2 x NVIDIA GeForce RTX 4090, 24 GB each |
| CMake | 3.26.5 |
| GCC | 13.3.1 |
| Python | 3.8.16 |
| PyTorch | 2.0.0+cu117 |
| NumPy | 1.24.3 |

PyTorch's `+cu117` suffix records a CUDA 11.7 build. Successful GPU inference
also depends on a compatible NVIDIA driver and runtime visibility; always
check `torch.cuda.is_available()` in the actual job environment.

## C++ dependencies

ChipletPart requires:

- a C++17 compiler;
- CMake 3.14 or newer (3.26.5 was observed);
- Boost 1.71 or newer;
- Eigen3;
- OpenMP when parallel execution is desired;
- METIS and GKlib, included within the ChipletPart submodule;
- pugixml 1.14, vendored in the ChipletPart source tree.

Configure and build from the overview root:

```bash
cmake -S ChipletPart -B ChipletPart/build -DCMAKE_BUILD_TYPE=Release
cmake --build ChipletPart/build --target chipletPart thermal_mvp_test -j 4
```

The current CMake configuration adds `-O2 -march=native`. This improves local
optimization but makes produced binaries architecture-specific.

## Python dependencies

The full captured pip package set is maintained in
`DeepOHeat/requirements.txt`. The core observed versions for the integrated
flow are Python 3.8.16, PyTorch 2.0.0+cu117, and NumPy 1.24.3. Training,
evaluation, and plotting additionally use packages including SciPy,
scikit-learn, matplotlib, meshio, and the other exact pins in that file.

Recommended setup on a compatible Linux machine:

```bash
conda env create -f DeepOHeat/environment.yml
conda activate deepoheat-py38
```

For a smaller Python 3.8 virtual environment, install
`DeepOHeat/requirements-core.txt`; it contains only direct runtime imports.

Verify versions and accelerator visibility:

```bash
python - <<'PY'
import platform
import numpy
import torch
print("python", platform.python_version())
print("numpy", numpy.__version__)
print("torch", torch.__version__)
print("cuda_available", torch.cuda.is_available())
print("cuda_devices", torch.cuda.device_count())
PY
```

`DeepOHeat/environment.yml` has a portable environment name and no exported
absolute prefix. It is still a Linux/CUDA-oriented lock; use the smaller core
requirements when the exact captured stack is unsuitable.

## Runtime controls

For comparable runs, explicitly record and control:

- `OMP_NUM_THREADS` and any batch scheduler CPU allocation;
- `CUDA_VISIBLE_DEVICES` and the selected `--thermal-device`;
- random seed, backend, checkpoint, grid, budget, and penalty coefficients;
- compiler version and build type.

The two RTX 4090 devices are an observed resource, not a requirement for the
cost-only or mock flow. CPU fallback is supported by the Python adapters but
has different performance characteristics.
