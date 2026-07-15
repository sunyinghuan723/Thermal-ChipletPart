# Thermal-ChipletPart

Thermal-ChipletPart is a research prototype for thermal-aware early design
exploration of 2.5D chiplet systems. It connects ChipletPart's partitioning,
technology-assignment, cost, and floorplanning flow to a DeepOHeat-based
thermal surrogate, allowing predicted temperature to influence candidate
selection before detailed physical design.

> 中文摘要：本项目在 ChipletPart 的成本驱动划分流程中加入 DeepOHeat
> 热代理模型，用于联合探索芯粒划分、工艺节点、封装布局、成本与预测温度。

This repository is the public overview and reproducibility entry point. The
implementations are kept as two pinned Git submodules:

| Path | Responsibility |
| --- | --- |
| [`ChipletPart/`](ChipletPart/) | Partitioning and technology search, system-cost evaluation, floorplanning, package-level thermal encoding, objective integration, caching, and the C++/Python surrogate adapter. |
| [`DeepOHeat/`](DeepOHeat/) | The original DeepOHeat research code and checkpoints, plus the package-level multi-channel surrogate training, evaluation, and inference code used by the integration. |

The overview repository intentionally contains no manuscript source, PDF,
raw experiment outputs, HotSpot checkout, or generated thermal artifacts. See
[`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md),
[`docs/ENVIRONMENT.md`](docs/ENVIRONMENT.md), and
[`docs/RESULTS.md`](docs/RESULTS.md) for the public record.

## Clone

Clone with both implementations at the commits recorded by this repository:

```bash
git clone --recurse-submodules \
  https://github.com/sunyinghuan723/Thermal-ChipletPart.git
cd Thermal-ChipletPart
```

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

To minimize history transfer when only the release snapshot is needed, use
`--depth 1 --shallow-submodules` together with `--recurse-submodules`.

## Method

For a block-level netlist, a candidate consists of partition `pi`, technology
assignment `omega`, and an I/O-feasible floorplan `F`. ChipletPart first
computes the base system cost `C_sys`. The integration then encodes the
candidate as a fixed-grid package instance, including geometry, scaled compute
power, cut-induced I/O power, material context, ambient temperature, and heat
transfer coefficient. A frozen surrogate predicts `T_max` and `T_avg`.

The relaxed search objective is:

```text
J = C_sys
    + lambda_peak * max(0, T_max - T_budget)^2
    + lambda_avg * T_avg
```

Thermal evaluation is associated with valid floorplanning states and repeated
candidates can reuse cached predictions. In the manuscript experiments,
`lambda_avg = 0`, so average temperature is reported but does not affect
selection. The temperature budget is relaxed, not a hard constraint; a selected
candidate can therefore remain above it.

## Quick start

Build and run the integration smoke test:

```bash
cmake -S ChipletPart -B ChipletPart/build -DCMAKE_BUILD_TYPE=Release
cmake --build ChipletPart/build --target chipletPart thermal_mvp_test -j 4
ctest --test-dir ChipletPart/build -R thermal_mvp_test --output-on-failure
```

Run a cost-only example:

```bash
cd ChipletPart
./run_chiplet_test.sh ga100 --seed 1
```

Run a dependency-light thermal plumbing check with the deterministic mock
surrogate and the manuscript objective/grid settings:

```bash
./run_chiplet_test.sh ga100 --thermal-mock \
  --thermal-budget 300 --thermal-lambda-peak 0.01 \
  --thermal-grid 21 --thermal-cache --seed 1
```

The mock run checks integration only; it does **not** reproduce a reported
temperature. Real inference requires the Python environment and an appropriate
checkpoint. Backend-specific commands are documented inside
[`ChipletPart/docs/thermal_integration.md`](ChipletPart/docs/thermal_integration.md).

## Paper configuration versus code defaults

The manuscript reports `T_budget = 300 K`, `lambda_peak = 0.01`,
`lambda_avg = 0`, and a `21 x 21` grid. Pass these values explicitly. The
current `run_chiplet_test.sh` helper instead defaults to `330 K`, `0.001`,
`20 x 20`, and `legacy_2d_power_map`; direct C++ defaults differ again. Running
with no explicit thermal flags is therefore not a paper-configured run.

The two real backends are materially different:

- `legacy_2d_power_map` consumes only the top 2D power-density map and
  resamples it to the 21 x 21 sensor expected by the original pretrained
  checkpoint. Geometry, material, and boundary-condition channels remain in
  the JSON but are not consumed. This is a compatibility/debug backend.
- `package_thermal` consumes the full multi-channel package tensor and is the
  intended research path. The package-level implementation currently relies on
  labels from a simplified reference solver and needs a compatible trained
  checkpoint; it is not thermal signoff.

Do not compare or combine results from the two backends without naming the
backend and checkpoint. The manuscript table is transcribed in
[`docs/paper-results.csv`](docs/paper-results.csv); temperatures there are
surrogate predictions, not signoff measurements.

## Current limitations

- Predicted temperatures are early-stage proxy estimates. They are not
  validated thermal signoff, silicon measurements, or a substitute for a
  calibrated high-fidelity solver.
- Intra-chiplet block placement is a deterministic synthetic treemap because
  detailed placement is not available during partitioning.
- The package-level surrogate's simplified reference labels and checkpoint
  provenance limit quantitative conclusions; archive backend, checkpoint,
  data, and seed metadata for every new result.
- The published table is a manuscript transcription. Raw runs are deliberately
  not stored here, and the manuscript does not enumerate its ten seed values.
- The public submodules do not contain a verified 3DBlox parser/conversion
  implementation. This repository makes no claim of implemented 3DBlox
  support; current examples use ChipletPart's XML/text inputs.
- The demonstrated scope is early 2.5D exploration, not a complete 3D-stack
  physical-design or verification flow.

Licensing and upstream boundaries are summarized in
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
