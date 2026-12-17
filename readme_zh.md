# CG-World Dataset

[**📄 论文**](https://arxiv.org/abs/2607.26452) | [**🤗 数据集**](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo) | [**📊 基准**](https://github.com/YimingCAI-cgyear/CG-World-Benchmark) | [**🤖 应用**](https://github.com/YimingCAI-cgyear/CG-World-Bumi-Motion-Tracking) | [English Version](README.md)

CG-World 是基于工业级计算机图形制作管线构建的大规模世界状态数据集，出自论文 [CG-World: A Large-Scale World-State Dataset for World Model Research](https://arxiv.org/abs/2607.26452)。本仓库提供世界状态数据协议与可执行 Schema，数据文件托管在 [Hugging Face](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo)。

## 🔔 更新

- **[2026-12-16]** 世界状态 Schema、字段规范、机器可读契约及片段交付模板已在 [`schema/`](schema/) 中发布。
- **[2026-12-15]** CG-World Dataset Demo 在 [Hugging Face](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo) 发布，包含一个镜头（`Ep007_sc004_106`，170 帧，6.8 秒，25 fps）。

## 简介

CG-World 由三个部分组成：**协议、数据集和基准**。协议定义世界状态、观测、动作、事件、关系与干预分支的表示和校验方式；数据集将协议实例化到工业级 CG 制作项目中；基准则基于数据集的特定子集，定义评测任务、数据划分、指标和参考基线。

本仓库覆盖数据集与协议部分：

- **世界状态协议**：在统一时空索引下分离底层状态、观测、事件、关系与分支元数据的显式记录。
- **可执行 Schema**：字段级规范（`FIELD_SPEC.md`）、机器可读节点契约（`contract.json`）以及片段交付模板（`template/`）。
- **数据集托管**：遵循该 Schema 的实际数据文件发布在 [Hugging Face](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo)。

## 数据集

### Hugging Face 数据集

数据托管在 [YimingCAI-cgyear/CG-World-Dataset-Demo](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo)。

Demo 包含由 CG-World 管线交付的一个镜头（`Ep007_sc004_106`，170 帧，6.8 秒，25 fps）：第三人称全画幅交付、立体第一人称交付（左/右眼），以及带有逐帧点云的原始制作素材。

| 目录 | 说明 |
| --- | --- |
| `Ep007_sc004_106/` | 第三人称交付：`catalog.json`、`assets/`、`segments/`、`verification_report.md`、`visual/` |
| `Ep007_sc004_106_ego_L/` | 左眼第一人称交付 |
| `Ep007_sc004_106_ego_R/` | 右眼第一人称交付 |
| `original/exo/` | 原始渲染视频（mp4）及 Maya 工程（`.mb`） |
| `original/LREgo/` | 立体第一人称工程（`.ma`）及左/右视频（`.mov`） |
| `original/pointcloud/` | 逐帧 `.ply` 点云（170 帧）及 `export.log` |

### 数据约定

- **世界坐标系**：Z 轴向上、右手系、单位米（`z_up_right_handed_m`）。
- **时间**：源帧号；fps 与帧范围记录在各片段的 `timeline.json` 中。
- **相机**：`camera_to_world`，四元数顺序 `xyzw`。
- **深度**：相机空间前向为正、单位米（`f32le`），并附带独立的 `u8` 有效掩码。
- **实例掩码**：`u8`，背景为 0，每层 ID 为 1..255，标签位于同路径的 `*.labels.json`。

## Schema

Schema 只描述数据底座：世界事实、来源与能力，不包含任务定义、prompt、问答、任务标签、split 或训练分片。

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

Schema 定义三个平面：

- **资产平面（`assets/`）**：全局、可复用、带 revision 的 CG 定义。
- **片段世界平面（`segments/<segment>/`）**：实例出现、交付相机、时间轴、来源、能力及逐帧/逐区间数据。
- **任务消费平面**：位于数据底座之外，由任务编译器读取底座后生成任务样本。

片段内区分四类实体层：`instance`（物理场景对象，写入 `instances.jsonl`）、`effect`（可见非物理现象，写入 `effects.jsonl`）、`light`（灯光参数，写入 `lights.jsonl`）和 `camera`（交付相机标定与逐帧位姿）。`capabilities.json` 是片段的唯一通道注册表与能力声明。

详见 [`schema/README.md`](schema/README.md) 与 [`schema/FIELD_SPEC.md`](schema/FIELD_SPEC.md)。

## 快速开始

1. 访问 [Hugging Face 数据集](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo)，打开 `catalog.json` 获取片段清单。
2. 读取 `assets/index.json`，获取全局资产定义、revision 和来源索引。
3. 读取 `segments/<segment>/manifest.json` 获取片段入口与交付相机，再从 `timeline.json` 获取 fps 与帧范围。
4. 读取 `segments/<segment>/capabilities.json`，解析每个通道的 subject、时间范围、状态、编码和 `data.path`。
5. 按 `instances.jsonl#tracks` 与 capability ID 加载 `tracks/` 下的 payload；不要按文件名猜测帧号或语义。
6. 如需按 Schema 生成新数据，从 [`schema/template/`](schema/template/) 开始，并在遵循 [`schema/contract.json`](schema/contract.json) 的前提下用实际值替换 `${...}` 占位符。

## 可用性与许可

数据集发布遵循 CG-World 论文中的发布计划与条款。官方 CG-World v1 仅包含通过权利审核并允许学术研究使用的工业 CG 项目；L1/L2 及部分 L3 数据采用非商业学术研究许可发布，原始 L3 数据需受控访问。数据集材料及其许可将在数据集发布时补充。

## 相关仓库

- [**CG-World-Benchmark**](https://github.com/YimingCAI-cgyear/CG-World-Benchmark)：评测任务、数据划分、指标与参考基线。
- [**CG-World-Bumi-Motion-Tracking**](https://github.com/YimingCAI-cgyear/CG-World-Bumi-Motion-Tracking)：基于 CG-World 动捕数据的 BUMI 机器人运动跟踪策略训练与仿真评测应用。

## 引用

如果使用 CG-World 开展研究，请引用：

```bibtex
@article{cai2026cgworld,
  title   = {CG-World: A Large-Scale World-State Dataset for World Model Research},
  author  = {Cai, Yiming and Yu, Fangjie and Yu, Meiqing and Shi, Ziyue and Guo, Yong and Yuan, Pengfei},
  journal = {arXiv preprint arXiv:2607.26452},
  year    = {2026}
}
```
