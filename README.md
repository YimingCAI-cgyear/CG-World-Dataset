# CG-World Dataset

*[中文版](readme_zh.md)*

*The dataset and protocol part of [CG-World: A Large-Scale World-State Dataset for World Model Research](https://arxiv.org/abs/2607.26452).*

## Overview

CG-World consists of three parts: a protocol, a dataset, and a benchmark. The protocol defines how world states, observations, actions, and intervention branches are represented and verified. The dataset instantiates the protocol on industrial computer-graphics production projects. The benchmark defines evaluation tasks, data splits, metrics, and reference baselines on a specific subset of the dataset.

This repository hosts the CG-World dataset protocol and data schema: the field specification, machine-readable contract, and delivery template used to organize world-state segments. Dataset release materials will be added according to the release plan in the paper.

## Dataset on Hugging Face

The actual dataset files are hosted on Hugging Face: [YimingCAI-cgyear/CG-World-Dataset-Demo](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo).

The demo contains one shot (`Ep007_sc004_106`, 170 frames, 6.8 s, 25 fps) delivered by the CG-World pipeline: third-person full-frame delivery, stereo first-person deliveries (left and right), and the original production media with per-frame point clouds. This GitHub repository provides the dataset protocol and schema; the data files follow the schema and are stored in the Hugging Face repository.

## Repository Structure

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

`schema/template/` contains placeholders in the form of `${...}`. Zero values, empty arrays, and empty objects in the template only mark structural positions and do not represent observed data.

## Schema Overview

The schema defines the data foundation rather than tasks: it describes only world facts, provenance, and capabilities, and does not include task definitions, prompts, question answering, task labels, splits, or training shards.

Three planes are defined:

- **Asset plane (`assets/`)**: globally reusable CG definitions with revisions.
- **Segment world plane (`segments/<segment>/`)**: instance occurrences, delivery camera, timeline, sources, capabilities, and per-frame or per-interval data.
- **Task consumption plane**: outside the data foundation; upper-level task compilers read the foundation and generate task samples.

Within a segment, four entity layers are distinguished: `instance` (physical scene objects in `instances.jsonl`), `effect` (visible non-physical phenomena in `effects.jsonl`), `light` (lighting parameters in `lights.jsonl`), and `camera` (delivery camera calibration and per-frame pose). `capabilities.json` is the channel registry and capability declaration of a segment; it indexes available data and explicitly declares missing data.

Detailed field semantics and constraints are specified in [`schema/FIELD_SPEC.md`](schema/FIELD_SPEC.md) and [`schema/README.md`](schema/README.md).

## Availability and License

The dataset release follows the plan and terms stated in the CG-World paper: the official CG-World v1 release includes industrial CG projects that have passed rights review and permit academic research use; L1/L2 and selected L3 data are distributed under a noncommercial academic research license, while raw L3 data require controlled access. Dataset materials and their license will be added when the dataset is released.

## Related Repositories

- Benchmark: [CG-World-Benchmark](https://github.com/YimingCAI-cgyear/CG-World-Benchmark)
- Application example (motion tracking on BUMI robot): [CG-World-Bumi-Motion-Tracking](https://github.com/YimingCAI-cgyear/CG-World-Bumi-Motion-Tracking)

## Citation

If you use CG-World in your research, please cite the CG-World paper:

```bibtex
@article{cai2026cgworld,
  title   = {CG-World: A Large-Scale World-State Dataset for World Model Research},
  author  = {Cai, Yiming and Yu, Fangjie and Yu, Meiqing and Shi, Ziyue and Guo, Yong and Yuan, Pengfei},
  journal = {arXiv preprint arXiv:2607.26452},
  year    = {2026}
}
```
