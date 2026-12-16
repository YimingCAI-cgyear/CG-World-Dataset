# Schema 字段说明

## 1. 定位与边界

- 资产定义只在资产平面。
- 实例身份、生命周期、放置和静态基底只在实例层。
- 可见非物理特效的身份、生命周期、资产和轨迹只在特效层。
- 相机标定只在相机层。
- 逐帧和逐区间事实只在能力通道及其 payload。
- 资产来源写入 `assets/index.json#sources`，片段来源写入 `segments/<segment_key>/sources.json`。
- 任务定义、prompt、问答、任务标签、split 和训练分片全部位于底座之外。

## 2. 数据组织和物理结构

```text
dataset/v
  catalog.json
  assets/
    index.json
    <asset_id>.json
    topology/
      <asset_id>.json
      <asset_id>.indices.u32
    rig/
      <asset_id>.rest_pose.json
      <asset_id>.rest_pose.f32
      <asset_id>.bind_pose.json
      <asset_id>.bind_pose.f32
  segments/
    <segment_key>/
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
        meshes/
          <instance_id>/
            package.json
            frame_<frame:06d>.json
            frame_<frame:06d>.vertices.f32
            topologies/
              topo_<sha16>.json
              topo_<sha16>.indices.u32
        <payload files>
      annotations/
        events.jsonl
        contacts.jsonl
```

片段内有 `instance`、`effect`、`light` 和 `camera` 四类实体。`capabilities.json` 是通道注册表和能力描述，不是实体层。任务编译产物不得写回该树。

## 3. 通用约定

### 3.1 Schema 类型与目录版本

- 所有 JSON 文件通过顶层 `schema` 声明类型，类型名不带版本后缀，如 `cgw.catalog`。
- Schema 版本只由目录名区分，文件内部不写 Schema 版本。
- `instances.jsonl`、`effects.jsonl`、`lights.jsonl`、`annotations/events.jsonl`、`annotations/contacts.jsonl` 和 track payload 是片段作用域文件，行内不重复 `schema` 或 `segment_id`。
- 行类型由 `manifest.entrypoints`、`capabilities.json#channels[].value_schema` 和本说明确定。
- `${...}` 只存在于模板，交付数据不能包含未替换的占位符。

### 3.2 键和引用

- 资产键：`asset_id + revision`。
- 实例键：`segment_id + instance_id`。
- 特效键：`segment_id + effect_id`。
- 相机键：`segment_id + camera_id`。
- 能力键：`segment_id + capability_id`。
- 事件键：`segment_id + event_id`；接触键：`segment_id + contact_id`。
- 实例的 `tracks` 值是 `capabilities.json` 中的通道 ID；track payload 不保存指向其他文件的指针。

### 3.3 时间和单位

- 帧号使用 `timeline.frame_basis`，默认 `source_frame`。
- 长度使用米，速度使用米每秒；字段名使用 `_m`、`_mps` 等 SI 后缀。
- 四元数顺序固定为 `xyzw`。
- 规范世界坐标系为 `z_up_right_handed_m`。
- `fps`、`ranges`、`duration_s` 和 `frame_map` 只存在于 `timeline.json`。

### 3.4 状态、质量和原因

状态枚举为 `available`、`partial`、`missing`、`blocked`、`not_applicable`。

质量枚举为 `verified`、`unverified`、`not_available`、`blocked`。

字段值 `null`、空数组和空对象是固定结构中的“无值”占位，不是观测。数据是否可用只由 `coverage.status`、`coverage.quality` 和 `coverage.reason` 表达，不得用占位值冒充真实观测。

### 3.5 来源

- 资产来源路径、存在性、大小、时间戳和哈希集中在 `assets/index.json#sources`；片段来源集中在片段 `sources.json`。
- 资产、通道、事件和接触使用 `source_ref` 或 `source_refs` 引用来源。
- 工程声明路径和实际读取路径同时保留在对应来源文件中，不重复写入每个 payload 行。

### 3.6 派生数据

以下内容默认不落盘：世界帧导航、网格帧索引、逐帧重复的部件与材质定义、时间戳表、二维框、归一化框、面积、质心、中心点、尺寸，以及可从 payload、时间范围或资产定义推导的通道和实例汇总计数。读取器或任务编译器按需派生。

### 3.7 固定字段

- 本规范字段表中列出的字段默认全部必填。对象字段集合固定，不通过省略字段表达未知值。
- 唯一例外是稀疏对象：`instances.jsonl#base` 与 `effects.jsonl#base` 只要求 `reference_frame`，其余允许字段无实体级值时省略。
- 未知值写 `null`，空列表写 `[]`，空映射写 `{}`；稀疏对象中不存在的可选字段不得写 `null` 占位。

## 4. 数据集目录

### 4.1 `catalog.json`

| 字段 | 说明 |
| --- | --- |
| `schema` | 固定 `cgw.catalog` |
| `dataset_root` | 交付根目录标识 |
| `build` | 构建 ID、生成时间和模式 |
| `assets_index` | 资产索引相对路径 |
| `segments[]` | 片段清单路径。每项是字符串 `segments/<segment_key>/manifest.json` |

`catalog.json` 只登记数据集构建、资产索引位置，以及有哪些片段清单。片段 ID、组装状态、身份和入口写在对应的 `manifest.json`。目录键就是该清单所在目录名，不在目录或清单里再写一份。源片段号和帧率从片段 `manifest.json` 的 `identity` 与 `timeline.json` 读取。

### 4.2 `assets/index.json`

| 字段 | 说明 |
| --- | --- |
| `schema` | 固定 `cgw.asset_index` |
| `assets[]` | 资产条目 |
| `sources[]` | 资产来源记录，字段见第 8.2 节 |

资产条目固定包含 `asset_id`、`revision`、`kind`、`name`、`path`、`status`、`variants`。无变体时 `variants` 写 `[]`。

## 5. 资产平面

### 5.1 `assets/<asset_id>.json`

| 字段 | 说明 |
| --- | --- |
| `schema` | 固定 `cgw.asset` |
| `asset_id` | 稳定逻辑 ID |
| `revision` | 不可变 revision，必须由内容哈希生成 |
| `kind` | 资产类型，见 contract 枚举 |
| `identity` | 名称、别名、类别、描述、URN |
| `status` | 资产整体可用性 |
| `source_ref` | 资产来源 ID，指向 `assets/index.json#sources` |
| `units` | 长度单位、up 轴和手性 |
| `mesh_geometry` | mesh 数、拓扑引用 |
| `rig` | 骨骼根、关节数组（数组顺序即唯一关节顺序）、关节数、rest pose、bind pose |
| `materials[]` | 材质 ID、名称、shader、纹理槽和默认参数 |
| `appearance_defaults` | 默认材质绑定和外观参数 |
| `physics_defaults` | 默认碰撞、刚体、布料/毛发参数 |
| `nodes[]` | 场景或组合资产的子节点索引 |
| `dependencies[]` | 纹理、HDRI、include、reference、cache 等依赖引用 |
| `variants[]` | LOD、服装、材质或 rig 变体 |

资产只保存可复用定义。位置、生命周期、可见性、当前姿态、相机标定、镜头位姿、掩码和任务标签不属于资产。

### 5.2 `mesh_geometry`

`mesh_geometry` 只描述可复用的静态网格几何，字段为 `mesh_count` 和 `topology_ref`。大网格和拓扑数据写入外部 blob，`topology_ref` 是引用，不把顶点数组嵌入 JSON。

### 5.3 `rig`

固定字段：`root`、`joint_count`、`rest_pose_ref`、`bind_pose_ref`、`joints`。无骨骼资产写 `root: null`、`joint_count: 0`、两个引用为 `null`、`joints: []`。`joints` 的数组顺序就是唯一关节顺序，`joint_count` 必须等于数组长度；rest pose、bind pose 和逐帧关节姿态都按该顺序解码，不另写 `joint_order_ref`。

### 5.4 `nodes`

`nodes[]` 是场景资产中唯一可寻址的几何根或分部入口。每项固定包含 `node_id`、`role`、`path`、`mesh_count`、`material_ids`；无材质写 `material_ids: []`。实例通过 `asset_ref.node_id` 选择子资产。

### 5.5 `materials` 和 `appearance_defaults`

`materials[]` 每项对应一个源工程材质绑定单元，固定包含 `material_id`、`name`、`shader`、`textures`、`parameters`。

| 字段 | 说明 |
| --- | --- |
| `material_id` | 由源材质绑定名生成的资产内稳定 ID |
| `name` | 源工程中的材质绑定名，例如 Maya shadingEngine |
| `shader` | 实际表面 shader 节点名 |
| `textures[]` | 纹理槽、实际文件路径、色彩空间和源纹理节点 |
| `parameters` | 从源材质节点读取的默认参数；由纹理驱动的参数用 `<名称>_source: "connected"` 标记，不写伪常量 |

`textures[]` 每项固定包含 `slot`、`path`、`color_space`、`node`。纹理文件是否存在、大小和时间戳写入资产 `dependencies[]`，不在纹理槽中重复。

`appearance_defaults.material_bindings[]` 把资产材质 ID 绑定到 shader；`nodes[].material_ids` 记录每个资产几何分部使用的材质集合。`appearance_defaults` 始终表示资产材质默认值。外观恒定的实例（无论几何是否动态）把视觉外观结论写入 `base.appearance_vlm`，字段固定为 `description`、`colors`、`materials`、`finish`、`origin`、`confidence`、`evidence_frames`；没有画面证据时省略该字段，不回退为伪造值。

`base.appearance_vlm.colors` 是非空的语义色名数组，例如“米白色”“藏青色”“浅木色”。它由 LLM 根据 `evidence_frames` 推断，只表达粗粒度视觉外观；不得把 RGB 数组、平均像素色、材质底色、色彩空间或逐帧颜色轨迹写入该字段。色名不要求采用固定枚举，但每项必须是非空字符串且同一实例内不得重复。`materials`、`finish` 和 `description` 也必须是带画面证据的语义描述。

资产 `materials[]` 是可跨片段复用的静态材质定义；片段网格包的 `package.json#parts[].material[]` 是该实例实际解析到的材质快照。每项都是完整记录，包含 `material_id`、`name`、`shader`、`textures` 和 `parameters`；一个部件可使用多个材质，无材质时写 `[]`。材质快照只在网格包中保存一次，不逐帧重复，读取器读取实际部件材质时不需要回查资产文件；两者使用同一 `material_id`，且快照必须与资产默认记录一致。

### 5.6 `variants`

每项固定包含 `variant_id`、`description`、`payload_ref`。无描述或引用时写 `null`。实例通过 `asset_ref.variant_id` 固定变体。

## 6. 片段清单

### 6.1 `manifest.json`

| 字段 | 说明 |
| --- | --- |
| `schema` | 固定 `cgw.segment` |
| `segment_id` | 片段 ID。只在这里登记，目录不重复 |
| `root_family_id` | 根族 ID |
| `status` | 片段组装状态，不替代能力状态。只在这里登记 |
| `identity` | 项目、集、场、镜、源片段、内容类型、交付相机 ID |
| `entrypoints` | 片段内固定入口的相对路径 |

`entrypoints` 只保存短相对路径，不重复片段目录前缀。相机 ID 必须与 `camera.json` 一致。目录键是 `segments/<segment_key>/` 的目录名。构建 ID、生成时间和模式只写在 `catalog.json` 的 `build`。

## 7. 时间轴

### 7.1 `timeline.json`

| 字段 | 说明 |
| --- | --- |
| `schema` | 固定 `cgw.timeline` |
| `segment_id` | 片段 ID |
| `fps` | 帧率 |
| `frame_basis` | 帧基准 |
| `ranges` | `source`、`observed`、`canonical`、`video` 范围 |
| `duration_s` | 时长，秒 |
| `frame_map` | 源帧到视频帧标签的压缩映射 |
| `alignment` | 对齐状态和方法 |

`frame_map.runs[]` 每项包含 `source_start`、`video_start`、`count`、`status`。连续且线性的映射使用一个 run，不逐帧展开。

## 8. 来源

### 8.1 `segments/<segment_key>/sources.json`

顶层字段：`schema`、`segment_id`、`checked_at`、`path_map`、`sources[]`。

每个 source 包含 `source_id`、`kind`、`declared_path`、`path`、`status`、`method`、`exists`、`size_bytes`、`mtime`、`sha256`、`note`。

`path_map` 保存盘符或挂载映射。`declared_path` 保留工程声明路径，`path` 保存实际解析路径。缓存路径、纹理路径和源文件路径不在 payload 行重复。

### 8.2 `assets/index.json#sources`

资产来源与资产条目写在同一份 `assets/index.json`，不单独存放，也不依赖任何片段。每项固定包含 `source_id`、`kind`、`declared_path`、`path`、`status`、`method`、`exists`、`size_bytes`、`mtime`、`sha256`、`note`；无哈希、大小或时间戳时写 `null`。

资产文件中的 `source_ref` 只解析到 `assets/index.json#sources`；片段通道、事件和接触的 `source_ref` / `source_refs` 只解析到片段 `sources.json`。两个来源命名空间独立，不允许跨层解析，`source_id` 只需在各自命名空间内唯一。

## 9. 世界变换

`world_from_source.json` 保存源坐标系到规范坐标系的单一 4x4 变换。字段为 `schema`、`segment_id`、`source_frame`、`canonical_frame`、`matrix_4x4`、`matrix_layout`、`determinant`、`status`。

矩阵默认行优先；实例、相机和 track 不重复世界变换。

## 10. 实例层

### 10.1 `instances.jsonl`

每个实例一行。

实例是本片段内具有稳定 `instance_id`、独立几何或物理代理、明确生命周期 `span`，并可作为追踪、资产绑定或语义标注主体的物理场景对象。实例至少在一帧内与交付相机视锥相交，且几何投影落在画面范围内；完全被遮挡但满足该条件的对象保留。烟雾、粒子、体积光、合成层等可见非物理现象属于效果，不是实例。

| 字段 | 说明 |
| --- | --- |
| `instance_id` | 片段内唯一实例 ID |
| `parent_instance_id` | 同片段内的父实例 ID；根实例写 `null` |
| `subject_id` | 跨片段的语义主体 ID；无跨片段主体时写 `null` |
| `type` | `character`、`prop`、`environment`、`other`；特效不得作为实例类型 |
| `category` | 实例语义类别，如“人物”“椅子”“柜子”“门”；不得用 `character`、`environment`、`prop` 等结构类型代替 |
| `asset_ref` | 资产引用 |
| `span` | 生命周期帧范围；始终写入，等于片段范围时也写完整范围 |
| `attributes` | 实例级语义属性 |
| `base` | 生命周期内不变的静态基底 |
| `tracks` | 通道名到能力 ID 的映射 |

`asset_ref` 固定包含 `asset_id`、`revision`、`node_id`、`variant_id`。不需要子节点或变体时分别写 `null`。没有可复用资产的实例写 `asset_ref: null`，但不得因此复制资产定义。

实例边界取最近的独立语义 transform：一个独立可操作或可命名的场景对象写一行；同一对象的多个 shape、子网格或零件变换必须合并；集合组下的多个独立物体必须拆分。不得把一个 Maya 集合组直接当成一个实例，也不得把一张床的床架、床垫和被子拆成多个实例。

`subject_id` 用于表达同一角色或主体跨镜头的身份；`instance_id` 只表示当前片段中的一次出现。`instance_id` 不是资产节点 ID，资产节点写在 `asset_ref.node_id`。`instance_id` 使用片段内简洁稳定 ID，不加 `instance_` 前缀；所在文件和行结构已经表明它是实例。

`instances.jsonl` 只写对交付画面有贡献的物理场景对象。判定采用“至少一帧与交付相机视锥相交且几何投影落在画面内”，不是 Z-buffer 可见性：完全被其他物体遮挡但满足该条件的对象保留；所有帧都在视锥外、画面外或镜头后方的对象不写入。静态对象的包围盒只有一帧时，用这一盒对整段相机轨迹做测试。灯光写 `lights.jsonl`，可见非物理特效写 `effects.jsonl`，相机写 `camera.json`。烟雾、火焰、粒子、体积和后期层不得用 `type=fx` 混入实例表。

`attributes` 可保存实例级名称、别名、类别、场景角色和可见语义描述。物理实例必须保留 `source_project_file`、`source_project_sha256`、`source_reference_file`、`source_reference_uuid`、`source_node_uuid`、`source_node_key`、`source_node_path` 和 `source_member_files`，用于从交付 ID 回到原始工程文件、引用资产和 DAG 节点；同时保留 `classification_basis`、`classification_evidence`、`granularity_basis`、`granularity_evidence` 说明类型与实例边界依据。任务问题、答案、benchmark 标签和 split 不写入这里。

### 10.2 `base`

`base` 只保存生命周期内不变的实例级值，是稀疏对象：

| 字段 | 存在条件 | 说明 |
| --- | --- | --- |
| `reference_frame` | 必填 | 参考采样帧号；只表示参考值所在的帧 |
| `transform` | 可选 | 仅当实例有明确的常量放置时写入，包含 `position_m`、`rotation_quat_xyzw`、`scale` |
| `appearance_vlm` | 可选 | 外观恒定实例的 VLM 语义外观结论，固定包含 `description`、`colors`、`materials`、`finish`、`origin`、`confidence`、`evidence_frames`；仅由画面证据生成 |
| `physics` | 可选 | 仅当实例存在物理覆盖时写入 |

无实例级值时省略对应字段，不写 `null` 占位。资产默认外观和物理通过 `asset_ref` 解析；没有 `appearance_vlm` 或 `physics` 表示没有对应实例级结论并继承资产默认值。外观恒定的实例把 VLM 外观结论写入 `base.appearance_vlm`。

逐帧变化的变换、姿态、灯光或几何不得写入 `base`。这些事实只能通过 `tracks` 引用。局部包围盒不单独落盘，需要时从网格包的逐帧 `bounds_m` 派生。

正式交付不保存工程显示状态或逐帧 `visible` 通道。`span` 只表示节点生命周期；当前帧画面覆盖由 Mask 和 Depth 表达。工程可见性仅在 Maya 提取、实例准入和 QA 证据中保留，不进入 `instances.jsonl`、`lights.jsonl`、`effects.jsonl` 或 `capabilities.json`。

首帧采样不等于静态。如果只有首帧几何信息，使用 `sampling=single` 的通道，并用 `reference_frame` 记录帧号；除非来源明确证明生命周期内不变，否则不能写成静态值。

### 10.3 `tracks`

`tracks` 是通道到能力 ID 的映射，例如：

```json
"tracks": {
  "transform": "trk_chr_transform",
  "pose": "trk_chr_pose"
}
```

实例只保存引用。通道的时间范围、编码、数据和能力状态由 `capabilities.json` 拥有。

### 10.4 示例

动态角色：

```json
{
  "instance_id": "chr_ningchangjiu_001",
  "subject_id": "char_ningchangjiu",
  "type": "character",
  "category": "人物_主角",
  "asset_ref": {
    "asset_id": "asset_character_ningchangjiu_huitongban",
    "revision": "sha256:..."
  },
  "span": [1, 86],
  "base": {
    "reference_frame": 1
  },
  "tracks": {
    "transform": "trk_chr_transform",
    "pose": "trk_chr_pose"
  }
}
```

静态子资产实例：

```json
{
  "instance_id": "prop_chahu3",
  "type": "prop",
  "asset_ref": {
    "asset_id": "asset_scene_tangyufangjian",
    "revision": "sha256:...",
    "node_id": "ChaHu3_Jnt_con_G"
  },
  "span": [1, 86],
  "base": {
    "transform": {
      "position_m": [-1.36, 3.21, 0.62],
      "rotation_quat_xyzw": [0, 0, 0, 1],
      "scale": [1, 1, 1]
    },
    "reference_frame": 1
  }
}
```

相机、灯光和特效都不写入 `instances.jsonl`。

### 10.6 `lights.jsonl`

灯光是场景参数，不是画面中的物理实体。每个灯光一行，字段固定为 `light_id`、`name`、`light_type`、`category`、`span`、`source_ref`、`attributes`、`base`、`tracks`。`base` 是稀疏对象，只要求 `reference_frame`，可包含常量 `transform` 和 `state`；逐帧灯光变化通过 `tracks` 引用，通道主体使用 `{"kind":"light","id":light_id}`。

`state` 固定包含 `enabled`、`intensity`、`color`、`exposure`、`temperature_k`、`profile_ref`。灯光没有掩码 ID，不进入 mask labels 的 `object_id_map`，也不因可见性测试而改写为实例。

### 10.7 `effects.jsonl`

特效是画面中可见但没有物理刚体或可操作对象身份的现象。每行固定包含 `effect_id`、`subject_id`、`effect_type`、`category`、`asset_ref`、`span`、`source_ref`、`attributes`、`base`、`tracks`。`effect_type` 使用 `mesh`、`particle`、`volumetric`、`simulation`、`compositing`、`other`。`base` 是稀疏对象，只要求 `reference_frame`，可包含常量 `transform`；逐帧变形、发射率、密度或其他状态通过 `tracks` 引用，通道主体使用 `{"kind":"effect","id":effect_id}`。

特效可以引用可复用 FX 资产、拥有网格和 AABB，但不属于物理实例，不分配实例掩码 ID，不进入 mask labels 的 `object_id_map`，也不参与实例计数。若任务需要特效掩码，应作为独立的 effect layer 注册，不能复用物理实例掩码。

### 10.5 实例层级关系

实例通过 `parent_instance_id` 指向同一片段内的另一个实例；根实例写 `null`。方向为“当前实例 → 父实例”，不保存 `children` 数组，由读取器反向建立子列表。

```jsonl
{"instance_id":"group_001","type":"other","attributes":{"name":"JiuBei"}}
{"instance_id":"cup_001","type":"prop","parent_instance_id":"group_001"}
{"instance_id":"cup_002","type":"prop","parent_instance_id":"group_001"}
{"instance_id":"rim_002","type":"other","parent_instance_id":"cup_002"}
```

实例层级不隐含变换、可见性或物理状态继承，不改变通道坐标空间，也不能对世界空间数据重复乘父变换。父 ID 不能指向资产节点 ID 或关节 ID。

## 11. 相机层

### 11.1 `camera.json`

| 字段 | 说明 |
| --- | --- |
| `schema` | 固定 `cgw.camera` |
| `camera_id` | 片段内交付相机 ID |
| `delivery` | 必须为 `true`；每个片段只有一个交付相机 |
| `calibration` | 标定状态、质量和内参 |
| `lens` | 镜头和传感器参数 |
| `pose_convention` | 固定 `camera_to_world`，不允许 `world_to_camera` |
| `tracks` | 相机通道引用 |
| `source_ref` | 来源 ID |

### 11.2 `calibration`

可用时字段：

| 字段 | 说明 |
| --- | --- |
| `status` | 标定状态 |
| `quality` | 标定质量 |
| `image_size` | `[width_px, height_px]` |
| `intrinsics.fx` | 水平焦距，像素 |
| `intrinsics.fy` | 垂直焦距，像素 |
| `intrinsics.cx` | 主点 x，像素 |
| `intrinsics.cy` | 主点 y，像素 |
| `intrinsics.convention` | 固定 `pixel_center` |
| `distortion` | 固定包含 `model` 和 `coefficients`；无畸变时写 `model: "none"`、`coefficients: []` |
| `reason` | 不可用时的原因 |

不可用时仍须保留全部固定字段：`image_size` 和 `intrinsics` 的五个字段写 `null`，`distortion` 写 `model: null`、`coefficients: []`，并写 `reason`。不得填写伪造的内参数值。

### 11.3 `lens`

固定字段：`focal_length_mm`、`sensor_width_mm`、`sensor_height_mm`、`film_fit`、`horizontal_film_offset_mm`、`vertical_film_offset_mm`、`lens_squeeze_ratio`、`overscan`、`near_clip_m`、`far_clip_m`、`f_stop`、`focus_distance_m`、`depth_of_field`。未知参数写 `null`。镜头变焦或对焦导致内参变化时，增加 `camera_intrinsics` track。

### 11.4 相机 track

- `pose`：逐帧相机位姿，值为位置和四元数，不含内参。
- `camera_intrinsics`：仅在逐帧内参变化时存在。
- 2D 观测通过能力描述中的 `camera_id` 关联交付相机。
- 相机局部轴固定为 `+X` 右、`+Y` 上、`-Z` 前；track 四元数为 `xyzw`，表示 `camera_to_world`，归一化并规范化为 `qw >= 0`。
- `matrix_4x4` 和源相机矩阵按行主序存储，采用列向量约定；相机局部到规范世界为 `world_from_source * M_source_camera`。
- 源相机局部轴不同时，组装阶段先乘固定的局部轴转换矩阵；不得直接组合 Euler 角。
- 任务编译器需要 view matrix 时自行对 `camera_to_world` 求逆，不把 `world_to_camera` 写入底座。

## 12. 能力清单和通道

### 12.1 `capabilities.json`

顶层字段：`schema`、`segment_id`、`channels[]`、`derivations[]`。

`channels[]` 是片段唯一的通道注册表。已有数据、部分数据、缺失数据、阻塞数据和不适用的数据都在这里声明。

每个通道字段：

| 字段 | 说明 |
| --- | --- |
| `id` | 片段内唯一能力 ID，通常等于 track ID |
| `subject` | 归属对象，固定包含 `kind` 和 `id`；segment 主体写 `id: null` |
| `channel` | 语义通道，见 contract 枚举 |
| `value_schema` | 值的语义结构 |
| `time` | `range` 和 `sampling` |
| `data` | payload 描述；不可用通道写 `null`；可用通道只写适用字段，`path` 和 `encoding` 必填 |
| `coverage` | 固定包含 `status`、`quality`、`reason`；无原因写 `null` |
| `source_ref` | 来源引用；无来源写 `null` |
| `derived_from` | 派生通道的来源和方法 |
| `attributes` | 附加描述；无内容写 `{}` |

`subject.kind` 为 `instance`、`camera`、`light`、`effect` 或 `segment`。`segment` 主体必须写 `id: null`；其余主体必须写非空字符串 `id`，并解析到对应注册表或交付相机。主体分组始终使用 `(kind, id)` 二元组；只有 `kind: instance` 的通道可以进入实例 `tracks`。事件和接触的参与者可以有多个，因此通常使用 segment 主体。

### 12.2 `data`

可用通道的 `data` 是稀疏对象，固定包含 `path` 和 `encoding`，其余字段只在对应编码或数据类型适用时出现：

| 字段 | 说明 |
| --- | --- |
| `path` | 相对片段根的 payload 路径 |
| `encoding` | `jsonl_columns`、`jsonl_sparse`、`jsonl_interval`、`f32le`、`u8` 或 `external` |
| `layout` | 二进制布局；不适用时省略 |
| `columns` | columnar JSONL 的列顺序；不适用时省略 |
| `shape` | 二进制维度；不适用时省略 |
| `space` | 坐标空间；不适用时省略 |
| `width_px` / `height_px` | 栅格像素尺寸；不适用时省略 |
| `near_m` / `far_m` | 深度有效范围；不适用时省略 |
| `invalid_value` | 深度或掩码无效值；不适用时省略 |
| `valid_mask` | depth 有效掩码；不适用时省略 |
| `background_id` | mask_ids 背景值；不适用时省略 |
| `layer_index` / `layer_count` | mask_ids 层信息；不适用时省略 |
| `unit` | 物理单位；不适用时省略 |
| `camera_id` | 交付相机；不适用时省略 |
| `format` | 外部网格或缓存格式；不适用时省略 |
| `deformation_kind` | 静态、蒙皮或烘焙变形类型；不适用时省略 |

`data` 使用 `space` 表达坐标空间；payload 行仍不重复该字段，也不使用旧的 `coordinate_frame` 键。

不适用字段不得用 `null`、`[]` 或 `{}` 占位。只写读取器解码该 payload 实际需要的字段；`missing`、`blocked` 和 `not_applicable` 通道仍在通道级写 `data: null`。

`missing`、`blocked` 和 `not_applicable` 通道必须写 `data: null`，并写 `coverage.reason`。不得省略 `data` 字段。

### 12.3 `coverage`

`coverage.status` 表示可用性，`coverage.quality` 表示可信度或验证程度。`partial` 表示只有部分主体、部分帧或部分值可用，必须在 `reason` 或 `attributes` 中说明覆盖边界。

### 12.4 `derivations[]`

用于声明可由底座事实稳定派生的能力，例如二维框由 `aabb`、相机内参和图像尺寸派生。每项固定包含 `id`、`status`、`inputs`、`method`、`coverage`、`reason`；无原因写 `null`。

派生声明不是派生数据存储。二维框、归一化框和像素统计仍由任务编译器生成。

### 12.5 可用变换示例

```json
{
  "id": "trk_chr_transform",
  "subject": {"kind": "instance", "id": "chr_ningchangjiu_001"},
  "channel": "transform",
  "value_schema": "transform_tqs",
  "time": {"range": [1, 86], "sampling": "dense"},
  "data": {
    "path": "tracks/trk_chr_transform.jsonl",
    "encoding": "jsonl_columns",
    "columns": ["frame", "tx", "ty", "tz", "qx", "qy", "qz", "qw", "sx", "sy", "sz"]
  },
  "coverage": {"status": "available", "quality": "verified"}
}
```

## 13. Track payload

### 13.1 通用规则

- payload 行只保存帧、时间和值，不保存 `schema`、`segment_id`、`instance_id`、`coordinate_frame`、单位、质量或来源。
- `dense` 通道在 range 内每帧正好一行；二进制密集通道可用行号推导帧号。
- `sparse` 通道只保存变化帧或有效帧，帧号必须递增。
- `interval` 通道保存有效区间，起止帧必须满足 `start_frame <= end_frame`。
- `single` 通道只保存一个参考样本。
- 数据路径相对片段根，不使用绝对路径。

### 13.2 `jsonl_columns`

每行是数组，列顺序由 `data.columns` 决定。数组首列通常是 `frame`。适用于变换、相机位姿等中小规模通道。

### 13.3 `jsonl_sparse`

每行是对象，固定包含 `frame`，并按该 value schema 写入本行实际变化的字段。适用于稀疏灯光状态等逐帧变化数据。

### 13.4 `jsonl_interval`

每行是一个区间记录。事件和接触采用该编码。

### 13.5 `f32le`

原始 little-endian float32 数组。`shape`、`layout` 和 `value_schema` 必须完整声明。密集骨骼姿态和大型变形数据优先使用该编码。

### 13.6 `u8`

原始 uint8 掩码层。编码为 `u8`，`layout` 固定为 `frame_major_row_major`，`shape` 为 `[frame, height, width]`；背景为 0，非背景值为 1 到 255。同路径旁路文件 `tracks/<mask_stem>.labels.json#object_id_map` 将当前层的值映射到物理实例 ID，灯光和特效不得映射，`camera_id` 必须指向交付相机。一个 u8 层最多编码 255 个非背景实例，但这不限制片段实例总数；超过时增加 `layer_index` 不同的 mask 层，读取端按并集合并。连续帧的偏移由图像尺寸、帧范围和 dtype 推导，不单独保存 offset 表。

### 13.7 常见通道语义

| 通道 | 值 |
| --- | --- |
| `transform` | 位置、四元数和缩放，使用 `transform_tqs` |
| `joint_pose` | 按资产关节顺序排列的局部 TQS |
| `camera_pose` | 相机位置和四元数 |
| `light_state` | 灯光强度、颜色、曝光等状态 |
| `mesh_geometry` | 外部表面网格或变形缓存引用，不含关节变换 |

`mesh_geometry` 使用 `value_schema=mesh_geometry_external` 时，外部引用固定包含 `path`、`format`、`deformation_kind`。`path` 指向 `tracks/meshes/<instance_id>/` 网格包目录，不是帧索引文件；`format`、`deformation_kind` 只在通道声明一次。资产默认拓扑仍由资产 JSON 的 `mesh_geometry.topology_ref` 引用；通道不重复该引用。关节层级和逐帧关节姿态由资产 `rig.joints` 与 `joint_pose` 通道承担，不写入 `mesh_geometry`。

网格包目录固定使用 `package.json`、`frame_%06d.json`、`frame_%06d.vertices.f32`、`topologies/topo_<sha16>.json` 和 `topologies/topo_<sha16>.indices.u32`。帧号由 `channel.time.range` 与 `channel.time.sampling` 推导，不写 `_mesh_geometry.jsonl` 一类索引，也不保存逐帧 `frame_%06d.indices.u32`。`package.json#parts[]` 只保存不变信息：`part_index`、`dag_path`、`polygon_count` 和完整 `material[]`；`frame_%06d.json` 通过 `topology_id` 引用有效拓扑，`parts[]` 只保存 `part_index`、顶点的数量/偏移和 `bounds_m`；拓扑清单的 `parts[]` 只保存 `part_index`、`triangle_count` 和 `index_offset`。有效索引按内容哈希去重，同一网格包内相同索引只保存一份，并可由多帧复用。空间、实例、格式和材质由通道或包级清单解析，不在每帧重复。
| `aabb` | `min_m` 和 `max_m` |
| `mask_ids` | uint8 实例 ID 掩码 |
| `depth` | 相机空间深度图 |
| `pose_metrics` | 根速度、根高、髋高、肩部偏航、关节活动量 |

同一通道不保存可推导的中心、尺寸、面积、质心和归一化值。

## 14. 事件和接触

### 14.1 底座事件

事件是片段级、可复用、有来源证据的时间事实，写入 `annotations/events.jsonl`。

字段：`event_id`、`event_type`、`taxonomy`、`start_frame`、`end_frame`、`participants`、`contact_refs`、`attributes`、`origin`、`method`、`confidence`、`source_refs`、`quality`。

`origin` 可为 `source`、`derived`、`observed`、`human` 或 `unknown`。多个参与者只写一行，不在每个实例下复制。

事件示例：

```json
{
  "event_id": "evt_walk_001",
  "event_type": "locomotion.walk",
  "taxonomy": "cgw.embodied_actions",
  "start_frame": 2,
  "end_frame": 20,
  "participants": ["chr_ningchangjiu_001"],
  "contact_refs": [],
  "attributes": {"speed_mps": 1.2},
  "origin": "source",
  "method": "animation_source",
  "confidence": 1.0,
  "source_refs": ["src_animation"],
  "quality": "verified"
}
```

任务问题、答案、prompt、benchmark 标签、标签映射、split 和样本窗口不写入底座。

### 14.2 底座接触

接触写入 `annotations/contacts.jsonl`，字段为 `contact_id`、`start_frame`、`end_frame`、`participants`、`kind`、`attributes`、`origin`、`method`、`confidence`、`source_refs`、`quality`。接触是成对几何关系证据，不是动作标签；`attributes.contact_role` 用于区分 `grasp`、`support` 等关系角色，`attributes.pair_type` 区分 `dynamic_dynamic` 与 `dynamic_static`。

事件与接触不是两份平行事件。事件回答“发生了什么语义动作”，接触回答“哪两个实例在何时保持何种物理邻近关系”。事件通过 `contact_refs` 指向接触证据，不复制接触阈值、测量方法或 contact ID。没有接触证据时写空数组，不得为了对齐区间伪造接触。

### 14.3 事件归属判断

| 内容 | 归属 |
| --- | --- |
| 几何接触、支撑、抓握关系 | 底座 `contact`，成对关系事实 |
| 源动画中的走、坐或由姿态轨迹派生的动作 | 底座 `event`，记录 method/confidence |
| 多实例共同参与的动作 | 底座 `event`，segment 级 annotation |
| 任务问答、prompt、答案 | 任务编译层 |
| benchmark 专用标签体系 | 任务编译层 |
| split、采样窗口、训练样本 | 任务编译层 |

## 15. 唯一权威矩阵

| 事实 | 唯一权威 |
| --- | --- |
| 资产定义 | `assets/<asset_id>.json` |
| 资产 revision | 资产文件及 `assets/index.json` |
| 实例身份和生命周期 | `instances.jsonl` |
| 实例父子层级 | `instances.jsonl#parent_instance_id` |
| 实例静态基底 | `instances.jsonl#base` |
| 实例 track 引用 | `instances.jsonl#tracks` |
| 特效身份、生命周期和轨迹 | `effects.jsonl` |
| 相机标定和镜头 | `camera.json` |
| 通道描述和能力 | `capabilities.json#channels` |
| 逐帧/逐区间 payload | `tracks/` |
| 世界变换 | `world_from_source.json` |
| 时间事实 | `timeline.json` |
| 资产来源 | `assets/index.json#sources` |
| 片段来源 | `segments/<segment_key>/sources.json` |
| 动作语义事件 | `annotations/events.jsonl` |
| 几何接触关系 | `annotations/contacts.jsonl` |
| 帧导航 | 不存储，按 time 和 capabilities 派生 |
| 二维框和归一化观测 | 不存储，任务编译时派生 |
| 任务样本 | 底座之外 |

## 16. 读取流程

1. 读取 `catalog.json` 找到 `assets/index.json` 和片段 `manifest.json`。
2. 读取 `manifest.entrypoints` 定位片段入口。
3. 读取 `timeline.json` 和 `world_from_source.json` 确定时间与坐标。
4. 读取 `instances.jsonl`、`effects.jsonl`、`lights.jsonl` 和 `camera.json` 建立实体视图。
5. 读取 `capabilities.json`，按 subject、channel、time 和 coverage 选择所需通道。
6. 资产通过 `source_ref` 到 `assets/index.json#sources` 解析来源；片段通道通过 `source_ref` 到片段 `sources.json` 解析来源。
7. 按能力描述读取 `tracks/` payload，并应用对应 value schema。
8. 任务编译器根据能力清单决定可用输入、缺失模态和可派生视图，在底座之外生成样本。

## 17. 校验不变量

1. 所有 JSON 和 JSONL 可解析；模板占位符不得进入交付数据。
2. 资产引用解析到存在且 revision 精确匹配的资产。
3. 实例 ID 在片段内唯一；相机 ID 与 manifest 一致。
4. 每个片段恰好一个 `delivery=true` 的相机。
5. `capabilities.json` 中能力 ID 唯一。
6. `available` 和 `partial` 通道必须有 `data`、`encoding` 和 coverage；`missing`、`blocked`、`not_applicable` 通道不得有 `data`，并必须有 reason。
7. 深度缺失必须是显式能力声明，不得出现伪深度 payload。
8. 实例 `tracks` 中的每个能力 ID 必须解析到 `capabilities.json`，且 subject 匹配。
9. 通道帧范围必须位于实例 span 或片段范围内。
10. dense 通道行数必须等于帧范围长度；sparse 帧号必须严格递增。
11. 四元数已归一化，AABB 满足 `min_m <= max_m`。
12. 关节姿态的关节顺序只解析到对应实例资产的 `rig.joints` 数组顺序；通道、rest pose 清单和 bind pose 清单不重复关节顺序字段。
13. 相机位姿固定为 `camera_to_world`，四元数为 `xyzw`；二维观测引用交付相机。
14. payload 行不得出现 `schema`、`segment_id`、`instance_id`、`coordinate_frame`、`quality`、`provenance` 等重复元数据。
15. 事件和接触不得包含 prompt、question、answer、task_id、split 或任务专用标签映射。
16. 底座不得包含 `world_state`、逐帧展开的 frame map、二维框、归一化框、面积、质心或训练分片。
17. 资产来源引用必须解析到 `assets/index.json#sources`，片段来源引用必须解析到片段 `sources.json`；数据行不得复制绝对路径。
18. 不在底座中的 task 产物不得被引用为世界事实。
19. depth 通道必须声明 shape、layout、width_px、height_px、camera_id、near_m、far_m、invalid_value 和 valid_mask；valid_mask 与 depth 的形状和布局一致，且 `valid_mask.path` 必须与 depth 路径不同。
20. depth 的 valid_mask=1 表示有几何覆盖，0 表示无覆盖；读取端不得用 depth 值本身判断有效性。
21. mask_ids 固定为 `[frame, height, width]`、`frame_major_row_major`、uint8；背景为 0，非背景 ID 每层为 1..255。片段实例总数不设上限；需要掩码的实例超过 255 个时增加 mask 层，不得丢弃实例或让实例 ID 复用。
22. `data.path` 必须位于 `tracks/`；只有 `event` 和 `contact` 可以分别指向 `annotations/events.jsonl` 和 `annotations/contacts.jsonl`。
23. documents 覆盖所有静态文件；tracks 行结构由 capability 的 `value_schema` 和 `data.encoding` 解析；一个 payload 文件只能对应一个能力通道。
24. 正式交付不得包含 `visibility`、`primary_ray_visibility`、`transform_tqs_visible`、`base.visible` 或把 `visible` 写入 Transform payload；节点生命周期只由 `span` 表示。
25. 相机矩阵按行主序、列向量约定；局部轴为 `+X` 右、`+Y` 上、`-Z` 前；四元数归一化且符号规范化为 `qw >= 0`；转换必须经过 `world_from_source`、刚体旋转提取和局部轴转换。
26. `annotations/events.jsonl` 和 `annotations/contacts.jsonl` 只要存在，就必须分别由唯一的 event/contact capability 登记。
27. 外部网格包只允许一份 `package.json`、逐帧 metadata 和二进制；帧地址必须由 `channel.time` 推导，不得生成 `*_mesh_geometry.jsonl` 或其他重复帧索引。
28. `effects.jsonl` 只保存可见非物理现象；特效 ID 在片段内唯一，不得作为实例 ID、不得分配实例 mask ID、不得进入 mask labels 的 `object_id_map`。
29. `mask_ids` 的 `object_id_map` 只存在于同路径旁路文件 `tracks/<mask_stem>.labels.json`，不得写入 `capabilities.json#channels[].data`；旁路文件的 `mask_path`、`camera_id`、`layer_index`、`layer_count` 和 `background_id` 必须与对应 mask 通道一致。

## 18. 交付边界

- `template/` 只是结构模板，不是可交付数据。
- 底座只交付资产、片段世界事实、观测、能力、来源、时间和通用 annotation。
- QA、叠图、校验报告、prompt、问答、任务标签、split 和训练分片放在独立目录。
- 任务编译器可以读取底座 revision 并生成自包含样本，但不得写回底座。

## 19. 闭合约束

### 19.1 depth payload

depth 通道的 `data` 固定包含以下字段：

| 字段 | 约束 |
| --- | --- |
| `path` | 位于 `tracks/` 的相对路径 |
| `encoding` | `f32le` |
| `shape` | `["frame", "height", "width"]` |
| `layout` | `frame_major_row_major` |
| `width_px` / `height_px` | 与相机 `calibration.image_size` 一致 |
| `unit` | `m` |
| `space` | `camera_space_positive_forward` |
| `camera_id` | 必须等于通道 `subject.id` 和交付相机 |
| `near_m` / `far_m` | 有效深度范围，`near_m < far_m` |
| `invalid_value` | 固定 `0` |
| `valid_mask` | 必填，指向 `tracks/` 下的 u8 掩码 |

`valid_mask` 的 `shape` 和 `layout` 必须与 depth 相同，`valid_value=1`、`invalid_value=0`。`valid_mask.path` 必填，必须与 `data.path` 不同，且不能被其他 capability 复用。有效掩码是权威：`valid_mask=1` 时 depth 必须是有限值并位于 `[near_m, far_m]`；`valid_mask=0` 表示无几何覆盖，depth 的 `0` 不得解释为合法深度；有效掩码只能取 0 或 1。depth 为 `missing` 时不得写 `data`。

depth 值 `d` 是沿相机前向的正距离。像素约定为 `origin_top_left_u_right_v_down`，相机局部轴为 `+X` 右、`+Y` 上、`-Z` 前。按相机内参反投影到相机局部坐标时使用 `p_camera_local = [(u-cx)*d/fx, -(v-cy)*d/fy, -d]`。

### 19.2 mask_ids payload

`mask_ids` 的 `data` 固定包含 `path`、`encoding`、`shape`、`layout`、`width_px`、`height_px`、`camera_id`、`background_id`、`layer_index` 和 `layer_count`；其余不适用字段直接省略。`object_id_map` 不属于该对象。

- `shape` 固定为 `["frame", "height", "width"]`。
- `layout` 固定为 `frame_major_row_major`，无 padding。
- `encoding` 固定为 `u8`。
- `background_id` 固定为 `0`。
- 非背景 ID 每层固定为 `1..255`；这是单个 u8 mask 层的编码容量，不是片段实例上限。
- 片段实例总数不设上限，`instances.jsonl` 中有多少实例就保留多少实例。
- 需要掩码的实例超过 255 个时，增加 `layer_index` 不同的 mask 层；每一层有自己的 labels 旁路文件和 `object_id_map`，层数不设固定上限。
- `layer_index` 从 0 开始，`layer_count` 在同一相机的所有 mask 层中必须一致。
- 同一实例在同一相机下最多映射到一个 mask 层。
- 各层的非背景像素必须互斥；读取端取所有层的并集，若同一像素出现不同实例则数据无效。
- `tracks/<mask_stem>.labels.json#object_id_map` 的键只能是 `1..255`，值必须是当前层对应的物理 `instance_id`；同一层内实例 ID 不得重复。灯光、特效和相机不得出现在映射中。
- mask 像素值只能是 `0` 或当前层 labels 文件的 `object_id_map` 中存在的 ID。
- `camera_id` 必须等于通道 `subject.id` 和交付相机。

每个 `mask_ids` 通道对应一个同路径旁路标签文件。把 mask payload 的最终扩展名替换为 `.labels.json` 即得到该文件路径。文件固定包含：

| 字段 | 说明 |
| --- | --- |
| `schema` | 固定 `cgw.mask_labels` |
| `segment_id` | 片段 ID |
| `mask_path` | 对应 mask payload 的片段相对路径 |
| `camera_id` | 交付相机 ID |
| `layer_index` / `layer_count` | 与 mask 通道一致 |
| `background_id` | 与 mask 通道一致 |
| `object_id_map` | 当前层的 uint8 值到物理 `instance_id` 映射 |

### 19.3 documents 和 payload 路径

`contract.json#documents` 定义静态 JSON/JSONL 文件的路径、schema 和行键。`instances.jsonl`、事件和接触在行内不重复 `schema`，其行结构由 documents 和 capabilities 共同确定。

`contract.json#payloads` 定义动态 payload：

- `documents[].path` 是相对于数据集根的路径；`data.path` 和 `valid_mask.path` 是相对于片段根的路径。
- `data.path` 必须使用 `/`，不得是绝对路径，不得包含 `..`。
- 普通通道只能使用 `tracks/`。
- `channel=event` 只能指向 `annotations/events.jsonl`，`value_schema=event_interval`。
- `channel=contact` 只能指向 `annotations/contacts.jsonl`，`value_schema=contact_interval`。
- `encoding=external` 的网格通道，`data.path` 是目录锚点；帧号由 `time.range` 和 `sampling` 推导，目录内不得再写帧索引 JSONL。
- `tracks/` 文件的行结构由 `capabilities.channels[].value_schema` 和 `data.encoding` 共同决定。
- 一个 payload 文件只能被一个 capability 引用；`annotations/events.jsonl` 和 `annotations/contacts.jsonl` 只要存在，就必须分别由唯一的 event/contact capability 登记。
- `available` 和 `partial` 通道的 `data.path` 必须存在，且文件大小、shape 和帧范围一致。
- `missing`、`blocked` 和 `not_applicable` 通道不得有 `data`。

### 19.4 相机轴和四元数

相机位姿固定为 `camera_to_world`，表示从相机局部坐标到规范世界坐标的刚体变换。相机局部轴固定为 `+X` 右、`+Y` 上、`-Z` 前；规范世界为 `z_up_right_handed_m`。

矩阵约定：

- `world_from_source.json#matrix_4x4` 和源相机矩阵都按 `row_major` 存储。
- 采用列向量约定，变换写作 `p_canonical = M_world_from_source * M_source_camera * p_camera`。
- `M_source_camera` 必须是相机局部到源世界的 `camera_to_world` 矩阵；若源工程相机局部轴不是 `+X` 右、`+Y` 上、`-Z` 前，组装阶段先乘固定的局部轴转换矩阵 `A`：`M_source_camera = M_source_camera_raw * A`。
- 只提取刚体平移和旋转。若矩阵含缩放或剪切，先剔除并记录，不得把非刚体矩阵直接当作旋转。

计算：

```text
M_camera_to_world = world_from_source * M_source_camera
R = normalize_rotation(M_camera_to_world[0:3, 0:3])
t = M_camera_to_world[0:3, 3]
q = matrix_to_quaternion_xyzw(R)
if qw < 0: q = -q
if qw == 0: canonicalize the first nonzero component of (qx, qy, qz) as positive
```

track 字段为 `tx,ty,tz,qx,qy,qz,qw`，平移单位米，四元数顺序 `xyzw`、长度归一化、符号规范化为 `qw >= 0`。不得直接把源 Euler 角拼成目标四元数，也不得在 track 中混入 `world_to_camera`；需要 view matrix 时由读取器或任务编译器对 `camera_to_world` 求逆。

### 19.5 资产来源作用域

资产来源写入 `assets/index.json#sources`，片段来源写入 `segments/<segment_key>/sources.json`。资产 `source_ref` 只解析到资产索引里的 `sources`；片段通道、事件和接触只解析到片段来源文件。两者使用独立命名空间，不允许跨层解析。`source_id` 只需在各自命名空间内唯一。

### 19.6 资产拓扑清单

资产默认拓扑写入 `assets/topology/<asset_id>.json`。该清单只保存资产默认的三角索引，不保存逐帧顶点、逐帧索引或材质。资产 JSON 通过 `mesh_geometry.topology_ref` 引用它；mesh 通道的 `data` 不重复 `topology_ref`。

固定字段：`schema`、`asset_id`、`status`、`index_encoding`、`coverage`、`index_count_total`、`source_mesh_count`、`source_path`、`index_layout`、`topology_state`、`winding`、`parts`、`blob`、`topology_semantics`、`source_ref`、`quality`、`topology_mesh_count`。

- `schema` 固定为 `cgw.asset_topology`。
- `index_encoding` 固定为 `u32le`；`index_layout` 固定为 `part_major`；`topology_state` 固定为 `asset_default`；`topology_semantics` 固定为 `triangle_indices_only`。
- `parts[].part_index` 从 0 连续递增；`parts[].index_offset` 从 0 连续累加；`parts[].index_count = triangle_count * 3`。
- `index_count_total` 等于所有 `parts[].index_count` 之和，也等于 `blob.byte_length / 4`。
- `blob.path` 相对拓扑清单所在目录，`blob.byte_length` 与文件大小一致，`blob.sha256` 为小写十六进制 SHA-256。
- 资产拓扑是资产默认定义。片段内实际生效的拓扑写入 `tracks/meshes/<instance_id>/topologies/<topology_id>.json` 和同名 `.indices.u32`；`topology_id = "topo_" + SHA-256(index blob) 的前 16 位十六进制`。
- 每个 `frame_%06d.json#topology_id` 解析到本网格包的有效拓扑清单。相同索引内容只保存一份并可由多帧复用；读取器不得用资产默认拓扑替换片段有效拓扑，也不存在逐帧 `indices.u32`。

### 19.7 rest pose 和 bind pose

角色有骨骼时，`rig.rest_pose_ref` 与 `rig.bind_pose_ref` 必须非空，并分别指向 `assets/rig/<asset_id>.rest_pose.json` 和 `assets/rig/<asset_id>.bind_pose.json`；无骨骼资产的两个引用均为 `null`。

rest pose：

- `schema` 固定为 `cgw.rest_pose`，`layout=joint_major`，`space=local`，`encoding=f32le`，`unit=m`。
- `fields_per_joint` 固定为 `tx,ty,tz,qx,qy,qz,qw,sx,sy,sz`，`shape=[joint_count,10]`。
- 关节顺序必须与资产 `rig.joints` 数组完全一致；rest pose、bind pose 和 joint_pose 均通过资产或实例绑定解析该顺序，不重复 `joint_order_ref` 字段。
- `binary.path` 相对 rest pose 清单所在目录，文件大小为 `joint_count * 10 * 4` 字节，并记录 SHA-256。

bind pose：

- `schema` 固定为 `cgw.bind_pose`，`layout=binding_major_joint_major`，`matrix_layout=row_major`，`matrix_convention=joint_to_canonical_world`，`vector_convention=column_vector`，`encoding=f32le`，`unit=m`。
- 绑定按 `skinCluster` 分组；每组写 `skin_cluster`、`binding_id`、`matrix_offset`、`joint_indices` 和 `matrix_count`。
- `joint_indices` 使用资产 `rig.joints` 的数组下标，并与其矩阵一一对应；允许同一关节在不同 skinCluster 中拥有不同 bind 矩阵，不得为了去重而丢弃绑定矩阵。
- `shape=[binding_entry_count,4,4]`；`binding_entry_count` 等于所有 `matrix_count` 之和；`bound_joint_count` 是不同关节数；`duplicate_joint_binding_count = binding_entry_count - bound_joint_count`。
- `matrix_offset` 从 0 连续累加；`joint_count_total` 等于资产 `rig.joint_count`；二进制大小为 `binding_entry_count * 16 * 4` 字节，并记录 SHA-256。

### 19.8 事件和接触分类

事件分类固定使用 `cgw.embodied_actions`。生产端只允许输出下列预定义类别：

| `event_type` | 参与实例 | 最小几何证据 |
| --- | --- | --- |
| `locomotion.walk` | actor | 按角色身高归一化的根节点水平位移，以及左右脚交替运动 |
| `locomotion.turn` | actor | 髋线展开 yaw 持续变化，并达到角度和持续时间阈值 |
| `interaction.pick_up` | actor, object | 角色与物体接触证据，随后物体高度持续上升 |
| `interaction.hold` | actor, object | 抬起后角色与物体保持接触证据 |
| `interaction.put_down` | actor, object | 物体从持握峰值下降并保持在接触关系内 |
| `posture.sit` | actor | 膝关节屈曲、髋踝垂直跨度下降且躯干保持直立，持续成立 |

- `origin=derived` 表示由关节、网格、AABB 或接触数据推算；直接来自工程标注时才能写 `origin=source`。
- 每个事件必须有非空 `method`、`confidence`（0..1）、可解析的 `participants` 和 `source_refs`。
- 每个事件必须声明 `contact_refs` 数组；数组元素必须是同片段 `annotations/contacts.jsonl` 中存在的 `contact_id`。无接触证据的事件写空数组。
- `contact` 行只保存成对几何关系，不使用 `interaction.*`、`locomotion.*` 或 `posture.*` 动作类型；动作语义只能写入 `event`。
- 未检出的预定义类别不得写事件行；必须在 event 通道的 `attributes.evaluated_event_types` 中记录状态、测量值和阈值。
- 接触使用固定字段的 interval 行；`kind` 描述接触类型，当前几何推算使用 `surface_proximity`。
- 事件与接触文件只在存在时存在；存在时必须由唯一的 event 或 contact capability 登记，路径分别为 `annotations/events.jsonl` 和 `annotations/contacts.jsonl`。
