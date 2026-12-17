# CG-World Dataset

[**📄 Paper**](https://arxiv.org/abs/2607.26452) | [**🤗 Dataset**](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo) | [**📊 Benchmark**](https://github.com/YimingCAI-cgyear/CG-World-Benchmark) | [**🤖 Application**](https://github.com/YimingCAI-cgyear/CG-World-Bumi-Motion-Tracking) | [中文版](readme_zh.md)

CG-World is a large-scale world-state dataset derived from industrial computer-graphics production pipelines, introduced in [CG-World: A Large-Scale World-State Dataset for World Model Research](https://arxiv.org/abs/2607.26452). This repository provides the world-state data protocol and executable schema; the dataset files are hosted on [Hugging Face](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo).

## 🔔 News

- **[2026-12-16]** The world-state schema, field specification, machine-readable contract, and segment delivery template are available in [`schema/`](schema/).
- **[2026-12-15]** The CG-World Dataset Demo is released on [Hugging Face](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo), containing one shot (`Ep007_sc004_106`, 170 frames, 6.8 s, 25 fps).

## Introduction

CG-World consists of three parts: **a protocol, a dataset, and a benchmark**. The protocol defines how world states, observations, actions, events, relations, and intervention branches are represented and verified. The dataset instantiates the protocol on industrial CG production projects. The benchmark defines evaluation tasks, data splits, metrics, and reference baselines on a specific subset of the dataset.

This repository covers the dataset and protocol side:

- **World-state protocol**: explicit, temporally aligned records that separate underlying states, observations, events, relations, and branch metadata.
- **Executable schema**: field-level specification (`FIELD_SPEC.md`), machine-readable node contract (`contract.json`), and a segment delivery template (`template/`).
- **Dataset hosting**: actual data files following this schema are published on [Hugging Face](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo).

## Dataset

### Hugging Face Dataset

The released data is hosted at [YimingCAI-cgyear/CG-World-Dataset-Demo](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo).

The demo contains one shot (`Ep007_sc004_106`, 170 frames, 6.8 s, 25 fps) delivered by the CG-World pipeline: third-person full-frame delivery, stereo first-person deliveries (left and right), and the original production media with per-frame point clouds.

| Directory | Description |
| --- | --- |
| `Ep007_sc004_106/` | Third-person delivery: `catalog.json`, `assets/`, `segments/`, `verification_report.md`, `visual/` |
| `Ep007_sc004_106_ego_L/` | Left-eye first-person delivery |
| `Ep007_sc004_106_ego_R/` | Right-eye first-person delivery |
| `original/exo/` | Source rendered video (mp4) and Maya scene (`.mb`) |
| `original/LREgo/` | Stereo first-person scene (`.ma`) and left/right videos (`.mov`) |
| `original/pointcloud/` | Per-frame `.ply` point clouds (170 frames) and `export.log` |

### Data Conventions

- **World frame**: Z-up, right-handed, meters (`z_up_right_handed_m`).
- **Time**: source frame numbers; fps and ranges are recorded in each segment's `timeline.json`.
- **Camera**: `camera_to_world`, quaternions `xyzw`.
- **Depth**: positive-forward meters in camera space (`f32le`), with a separate `u8` valid mask.
- **Instance masks**: `u8`, background 0, per-layer IDs 1..255, with labels in the sibling `*.labels.json`.

## Schema

The schema describes the data foundation only: world facts, provenance, and capabilities. It does not include task definitions, prompts, question answering, task labels, splits, or training shards.

```text
schema/
  README.md          Schema overview: planes, entity layers, and key constraints
  FIELD_SPEC.md      Field-level specification of the world-state schema
  contract.json      Machine-readable node contract
  template/          Delivery directory skeleton for segments
    catalog.json
    assets/          Global asset definitions (assets, rig, topology)
    segments/
      _segment/      Per-segment world state, capabilities, tracks, annotations
```

Three planes are defined:

- **Asset plane (`assets/`)**: globally reusable CG definitions with revisions.
- **Segment world plane (`segments/<segment>/`)**: instance occurrences, delivery camera, timeline, sources, capabilities, and per-frame or per-interval data.
- **Task consumption plane**: outside the data foundation; task compilers read the foundation and generate task samples.

Within a segment, four entity layers are distinguished: `instance` (physical scene objects in `instances.jsonl`), `effect` (visible non-physical phenomena in `effects.jsonl`), `light` (lighting parameters in `lights.jsonl`), and `camera` (delivery camera calibration and per-frame pose). `capabilities.json` is the single channel registry and capability declaration of a segment.

See [`schema/README.md`](schema/README.md) and [`schema/FIELD_SPEC.md`](schema/FIELD_SPEC.md) for details.

## Getting Started

1. Visit the [Hugging Face dataset](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo) and open `catalog.json` for the segment list.
2. Read `assets/index.json` for global asset definitions, revisions, and sources.
3. Read `segments/<segment>/manifest.json` for the segment entry and delivery camera, then `timeline.json` for fps and frame ranges.
4. Read `segments/<segment>/capabilities.json` to resolve each channel's subject, time range, status, encoding, and `data.path`.
5. Load payloads under `tracks/` by following `instances.jsonl#tracks` and capability IDs. Do not infer frame numbers or semantics from file names.
6. To produce new data conforming to the schema, start from [`schema/template/`](schema/template/) and replace the `${...}` placeholders with actual values while following [`schema/contract.json`](schema/contract.json).

## Availability and License

The dataset release follows the plan and terms stated in the CG-World paper. The official CG-World v1 release includes industrial CG projects that have passed rights review and permit academic research use. L1/L2 and selected L3 data are distributed under a noncommercial academic research license; raw L3 data require controlled access. Dataset materials and their license will be added as the dataset is released.

## Related Repositories

- [**CG-World-Benchmark**](https://github.com/YimingCAI-cgyear/CG-World-Benchmark): evaluation tasks, data splits, metrics, and reference baselines.
- [**CG-World-Bumi-Motion-Tracking**](https://github.com/YimingCAI-cgyear/CG-World-Bumi-Motion-Tracking): an application of CG-World motion-capture data to BUMI robot motion tracking policy training and simulation evaluation.

## Citation

If you use CG-World in your research, please cite:

```bibtex
@article{cai2026cgworld,
  title   = {CG-World: A Large-Scale World-State Dataset for World Model Research},
  author  = {Cai, Yiming and Yu, Fangjie and Yu, Meiqing and Shi, Ziyue and Guo, Yong and Yuan, Pengfei},
  journal = {arXiv preprint arXiv:2607.26452},
  year    = {2026}
}
```
