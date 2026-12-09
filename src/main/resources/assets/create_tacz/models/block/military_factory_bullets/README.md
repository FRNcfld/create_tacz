# 军工厂：子弹 —— 模型资源

所有模型与贴图都集中在本目录及其对应的贴图目录，后续改外观不需要动 Java。

## 模型

- `model.json`：主方块模型。Blockbench 可直接导入
  （File → Import → Minecraft Model）。
- `rotating_bullet.json`：玻璃罩内旋转的弹壳组（PartialModel）。
- `shaft_stub.json`：底部 1/8 节传动杆（PartialModel）。

## 贴图

目录：`assets/create_tacz/textures/block/military_factory_bullets/`

- `body.png`：32×32 机体图集，包含顶板、机身、四角柱和底座。
- `glass.png`：16×16 玻璃，已从机体图集中独立出来。
- `platform.png`：16×16 子弹站立的银灰平台（带中央安装凹槽）。
- `port.png`：16×16 底部应力输入口，复制自 Create 可编程齿轮箱的输入口贴图。
- `shaft.png` / `shaft_top.png`：传动杆侧面 / 端面，复制自 Create 的
  `axis` / `axis_top`。
- `bullet.png`：弹壳贴图。

## 引用位置

- 方块状态：`assets/create_tacz/blockstates/military_factory_bullets.json`
  → `create_tacz:block/military_factory_bullets/model`
- 物品模型：`assets/create_tacz/models/item/military_factory_bullets.json`
  → parent 指向同一个 `.../model`
- 局部模型：`client/ModPartialModels.java` 中的
  `block/military_factory_bullets/shaft_stub` 与
  `block/military_factory_bullets/rotating_bullet`

## 修改提示

- `body.png` 仍然是共享 UV 的图集；改某个面时按 `model.json` 里的 `uv`
  坐标定位。玻璃的面已经改用 `glass.png`（`body.png` 里原来的玻璃像素
  不再被引用，可忽略或覆盖）。
- `platform.png`、`port.png`、`shaft.png`、`shaft_top.png`、`bullet.png`
  都是独立文件，改其中一个不会影响其它部件。
- 应力接口板 `stress_port`：y1..y2，底面（y1）相对方块底面 y0 内凹 1 像素；
  底面用 `port.png`，顶面（子弹站立面）用 `platform.png`。
- 传动杆是 2 像素（1/8 节）：y0..2，其中 y0..1 露在接口外，y1..2 埋在接口板里。
- 平台是 12×12，外圈机壳框 2 像素。
