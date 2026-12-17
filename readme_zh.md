# CG-World 数据集

*[English Version](README.md)*

*[CG-World: A Large-Scale World-State Dataset for World Model Research](https://arxiv.org/abs/2607.26452) 的数据集与协议部分。*

## 概述

CG-World 由三个部分组成：协议、数据集和基准。协议定义世界状态、观测、动作与干预分支的表示和校验方式；数据集将协议实例化到工业级计算机图形制作项目中；基准则基于数据集的特定子集，定义评测任务、数据划分、评价指标及参考基线。

本仓库提供 CG-World 的数据集协议与数据 Schema，包括字段规范、机器可读契约以及用于组织世界状态片段的交付模板。数据集发布材料将按照论文中的发布计划补充。

## Hugging Face 数据集

实际数据文件托管在 Hugging Face：[YimingCAI-cgyear/CG-World-Dataset-Demo](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo)。

Demo 包含由 CG-World 管线交付的一个镜头（`Ep007_sc004_106`，170 帧，6.8 秒，25 fps）：第三人称全画幅交付、立体第一人称交付（左/右眼），以及带有逐帧点云的原始制作素材。本 GitHub 仓库提供数据集协议与 Schema，数据文件遵循该 Schema 并存放于 Hugging Face 仓库中。

## 仓库结构

```text
schema/
  README.md          Schema 总览：平面、实体层与关键约束
  FIELD_SPEC.md      世界状态 Schema 的字段级规范
  contract.json      机器可读的节点契约
  template/          片段交付目录骨架
    catalog.json
    assets/          全局资产定义（assets、rig、topology）
    segments/
      _segment/      单片段世界状态、能力、通道与标注
```

`schema/template/` 中的 `${...}` 为待替换占位符；模板中的零值、空数组和空对象只表示结构位置，不代表已观测数据。

## Schema 概览

Schema 描述数据底座而非任务：只描述世界事实、来源和能力，不包含任务定义、prompt、问答、任务标签、split 或训练分片。

数据底座划分为三个平面：

- **资产平面（`assets/`）**：全局、可复用、带 revision 的 CG 定义。
- **片段世界平面（`segments/<segment>/`）**：实例出现、交付相机、时间轴、来源、能力和逐帧/逐区间数据。
- **任务消费平面**：位于底座之外，由上层任务编译器读取底座后生成任务样本。

片段内区分四类实体层：`instance`（物理场景对象，写入 `instances.jsonl`）、`effect`（可见非物理现象，写入 `effects.jsonl`）、`light`（灯光参数，写入 `lights.jsonl`）和 `camera`（交付相机标定与逐帧位姿）。`capabilities.json` 是片段的通道注册表与能力声明，同时索引已有数据和显式声明缺失数据。

详细字段语义与约束见 [`schema/FIELD_SPEC.md`](schema/FIELD_SPEC.md) 与 [`schema/README.md`](schema/README.md)。

## 可用性与许可

数据集发布遵循 CG-World 论文中的发布计划与条款：官方 CG-World v1 仅包含通过权利审核并允许学术研究使用的工业 CG 项目；L1/L2 及部分 L3 数据采用非商业学术研究许可发布，原始 L3 数据需受控访问。数据集材料及其许可将在数据集发布时补充。

## 相关仓库

- 基准部分：[CG-World-Benchmark](https://github.com/YimingCAI-cgyear/CG-World-Benchmark)
- 应用示例（BUMI 机器人运动跟踪）：[CG-World-Bumi-Motion-Tracking](https://github.com/YimingCAI-cgyear/CG-World-Bumi-Motion-Tracking)

## 引用

如果使用 CG-World 开展研究，请引用 CG-World 论文：

```bibtex
@article{cai2026cgworld,
  title   = {CG-World: A Large-Scale World-State Dataset for World Model Research},
  author  = {Cai, Yiming and Yu, Fangjie and Yu, Meiqing and Shi, Ziyue and Guo, Yong and Yuan, Pengfei},
  journal = {arXiv preprint arXiv:2607.26452},
  year    = {2026}
}
```
