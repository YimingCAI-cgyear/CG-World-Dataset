# CG-World Schema

本目录定义数据底座的契约、模板和字段说明。只描述世界事实、来源和能力，不包含任务定义、prompt、问答、任务标签、split 或训练分片。

## 三个平面

- 资产平面 `assets/`：全局、可复用、带 revision 的 CG 定义。
- 片段世界平面 `segments/<segment>/`：实例出现、交付相机、时间轴、来源、能力和逐帧/逐区间数据。
- 任务消费平面：位于底座之外，由上层任务编译器读取底座后生成。

片段内有四类实体层：

- `instance`：画面中可见的物理场景对象，包含被遮挡但投影落在画面内的对象；保存身份、资产引用、生命周期、静态基底和 track 引用。
- `effect`：可见非物理现象，写 `effects.jsonl`；可引用 FX 资产和轨迹，但不是实例，不进入实例掩码。
- `light`：灯光参数，写 `lights.jsonl`；不是可见物体，不进入掩码。
- `camera`：交付相机标定、镜头参数、位姿约定和 track 引用。

`capabilities.json` 不是实体层，它是片段的通道注册表和能力描述，同时索引已有数据和显式声明缺失数据。

## 目录结构

```text
template/
  catalog.json
  assets/
    index.json
    _asset.json
    topology/
      _topology.json
    rig/
      _rest_pose.json
      _bind_pose.json
  segments/
    _segment/
      manifest.json
      timeline.json
      sources.json
      world_from_source.json
      instances.jsonl
      effects.jsonl
      lights.jsonl
      camera.json
      capabilities.json
      tracks/
        _track.jsonl
      annotations/
        events.jsonl
        contacts.jsonl
```

`${...}` 是待替换占位符；模板中的零值、空数组和空对象只表示结构位置，不是已观测数据。

## 实例层级

`instances.jsonl` 固定包含 `parent_instance_id`；根实例写 `null`，子实例写父实例 ID，不保存 children 数组。层级不隐含变换或可见性继承，详细规则见 `FIELD_SPEC.md` 第 10.5 节。实例按独立语义对象切分；同一对象的多个 shape/part 合并在一个实例内，集合组下的多个独立物体必须拆开。

`instance_id` 不加 `instance_` 前缀；所在文件和行结构已经表明它是实例。可见烟雾、火焰、粒子、体积和后期特效不是物理对象，写入 `effects.jsonl`，不得用 `type=fx` 混入实例。

## 关键约束

- Schema 默认采用固定字段集合：字段存在性固定，未知值写 `null`、空数组或空对象。唯一例外是 `instances.jsonl#base` 和 `effects.jsonl#base`：它们是稀疏对象，只要求 `reference_frame`，无实体级值的可选字段直接省略。
- `mesh_geometry` 只表示表面网格几何。
- `nodes[]` 是场景资产中唯一可寻址的几何根或分部入口。
- 每个片段只有一个交付相机，由 `manifest.identity.delivery_camera_id` 指定。相机写 `camera.json`，灯光写 `lights.jsonl`，可见非物理特效写 `effects.jsonl`；三者都不写 `instances.jsonl`。
- `instances.jsonl` 只写至少一帧与交付相机视锥相交、且几何投影落在画面内的物理场景对象；完全遮挡但仍满足该条件的对象保留，所有帧都在视锥外、画面外或在镜头后方的对象不写入。`effects.jsonl` 只保存可见非物理现象，不参与实例身份或实例掩码。
- `capabilities.json` 是唯一能力来源。`available` / `partial` 通道必须有 `data` 和编码；`missing` / `blocked` / `not_applicable` 通道不得有 payload，并必须有原因。
- 实例的 `base` 只保存实例级常量值，且是稀疏对象。`transform`、`appearance_vlm`、`physics` 仅在存在明确值时写入；无值省略，不写 `null`。外观恒定的实例，无论几何是否动态，都把 VLM 语义外观写入 `base.appearance_vlm`；`appearance_defaults` 仍只表示资产材质默认值。灯光状态不属于实例 `base`。
- `span` 只表示实例、灯光和特效的生命周期。正式交付不保存工程显示状态或逐帧可见性；当前帧画面覆盖由 Mask 和 Depth 表达。
- 实例颜色只在 `base.appearance_vlm.colors` 中保存 LLM 推断的非空语义色名列表。它不是 RGB、平均像素色、材质底色或逐帧颜色通道；没有图像证据时省略整个 `appearance_vlm`。
- “首帧存在”不等于“静态”。只有来源能证明生命周期内不变时，才能写入 `base`。
- 骨骼姿态使用资产 `rig.joints` 的数组顺序和局部关节变换，不重复关节名、关节顺序引用或世界绝对位置。
- 掩码、深度和大型变形网格使用外部二进制 payload；网格使用目录级包，帧号由 `channel.time` 推导，不写帧索引 JSONL。小规模语义通道使用 columnar JSONL。
- 数据行不保存来源链；资产来源集中在 `assets/index.json` 的 `sources`，片段来源集中在片段 `sources.json`，通过 `source_ref` / `source_refs` 引用。
- 资产默认拓扑写入 `assets/topology/<asset_id>.json`，索引为 `u32le`、`part_major`、`triangle_indices_only`，只由资产 JSON 的 `mesh_geometry.topology_ref` 引用。
- 片段内实际生效的索引写入 `tracks/meshes/<instance_id>/topologies/topo_<sha16>.json` 和同名 `.indices.u32`；`topology_id` 由索引内容 SHA-256 生成，帧元数据只写 `topology_id`，相同内容在包内只存一份。
- 网格包不保存逐帧 `indices.u32`；`frame_%06d.json` 只写顶点数量、顶点偏移和 `bounds_m`，三角形数量与索引偏移由有效拓扑清单提供。
- 角色 `rest_pose_ref` 和 `bind_pose_ref` 指向 `assets/rig/` 清单；rest pose 使用资产关节顺序的局部 TQS，bind pose 按 skinCluster 分组并允许同一关节出现不同绑定矩阵。
- 事件使用预定义分类 `cgw.embodied_actions`：`locomotion.walk`、`locomotion.turn`、`interaction.pick_up`、`interaction.hold`、`interaction.put_down`、`posture.sit`。只输出有几何证据的区间，未检出类别写入 event 通道的 `attributes.evaluated_event_types`，不得伪造事件行。
- `event` 表示动作语义，`contact` 表示成对几何关系事实。事件通过 `contact_refs` 引用接触证据，不复制接触阈值、距离或动作化接触标签；`contact` 不反向引用或编码事件。
- 深度通道必须声明 encoding、shape、layout、width_px、height_px、camera_id、near_m、far_m、invalid_value 和有效掩码路径；valid_mask 为 1 表示有几何覆盖，且掩码路径不得与 depth 路径相同。
- `mask_ids` 使用 uint8，背景 0、非背景 ID 每层 1..255；255 是单个 mask 层的编码容量，不是实例上限。实例总数不设限，超过 255 个需要掩码的实例时增加 layer_index 并做并集合并。每层的 `object_id_map` 只写在同路径旁路文件 `tracks/<mask_stem>.labels.json`，不写入 `capabilities.json`；映射只能对应物理实例，灯光、特效和相机不得占用掩码 ID。
- `documents[].path` 相对数据集根；`data.path` 相对片段根，必须在 `tracks/`；只有 event/contact 分别使用 `annotations/events.jsonl` 和 `annotations/contacts.jsonl`，存在时必须由对应 capability 登记。
- 相机位姿固定为 `camera_to_world`，局部轴为 +X 右、+Y 上、-Z 前；矩阵行主序、列向量左乘，track 四元数归一化且符号规范化为 `qw >= 0`。
- 任务编译器只能消费底座，不得向底座写入 task、prompt、target、split 或训练样本。

## 使用方式

1. 以 `template/` 为目录骨架。
2. 用实际值替换 `${...}` 占位符，并遵守 `contract.json` 的 `allowed_top_level`、`required_fields` 与 `sparse_objects`；除声明的稀疏对象外字段不得省略，未知值写 `null`、`[]` 或 `{}`。
3. 全局资产写入 `assets/index.json` 和 `assets/<asset_id>.json`。资产来源与资产条目写在同一份索引里。
4. 画面内物理对象写入 `instances.jsonl`，可见非物理特效写入 `effects.jsonl`，灯光写入 `lights.jsonl`，相机写入 `camera.json`。
5. 在 `capabilities.json` 中登记所有通道，包括缺失通道。
6. 通道 payload 写入 `tracks/`，通用事件/接触写入 `annotations/`。
7. 任务编译器读取片段契约和能力清单，在底座之外生成任务样本。

字段语义以 `FIELD_SPEC.md` 为准。
