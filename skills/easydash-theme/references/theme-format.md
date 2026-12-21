# EasyDash 主题格式速查（完整规范）

## 1. 最小完整 `manifest.json` 示例

下面是一份无素材的横屏主题清单，包含开机扫表与动态标签，可在 EasyDash Studio、手机 App 与车机端直接运行：

```json
{
  "schemaVersion": 1,
  "id": "pitlane-voltage",
  "title": "维修区电压表",
  "description": "工业风高对比仪表，支持一键换绑通道与开机扫表",
  "orientation": "landscape",
  "avoidCutout": false,
  "backgroundColor": "#101719",
  "canvas": {"width": 1280, "height": 520, "fit": "contain"},
  "bootAnimation": {
    "enabled": true,
    "preset": "sweep",
    "durationMs": 1500,
    "skipWhenDriving": true,
    "gaugeSweep": {
      "enabled": true, "startMs": 100, "upMs": 550, "holdMs": 120, "downMs": 520,
      "easing": "easeOutCubic", "targets": "all", "metricRoll": true
    }
  },
  "elements": [
    {
      "type": "metric", "gaugeStyle": "nameplate",
      "x": 40, "y": 40, "width": 480, "height": 210,
      "parameter": "battery_voltage", "slot": "electrical", "slotLabel": "电压",
      "label": "电压", "unit": "V", "decimals": 1,
      "autoLabel": true, "autoUnit": true,
      "color": "#63D3CB", "labelColor": "#B6C7CA", "backgroundColor": "#172527"
    }
  ]
}
```

### 顶层元数据规则
- `id`：1–128 位英文字母、数字、下划线、点或连字符，首字符为字母或数字，禁止连续两点 `..`。
- `title`：最多 120 字符；`description`：可选，最多 500 字符。
- `orientation`：`landscape`（横屏）或 `portrait`（竖屏，注意车机端仅支持横屏）。
- `canvas.fit`：`contain`（等比完整显示，推荐）、`cover`（等比铺满可能裁边）、`fill`（拉伸填满）、`fitWidth`、`fitHeight`。
- `avoidCutout`：布尔值，设为 `true` 时在 iPhone 横屏自动避让灵动岛（单侧动态缩进，车机端自动忽略）。
- `preview`：可选对象 `{ "text", "color", "backgroundColor", "borderColor" }` 用于主题列表标记。
- **颜色规范**：一律使用 `#RRGGBB` 或 `#AARRGGBB` 十六进制格式。
- **边界与数量限制**：画布单边最多 `8192`，总面积最多 `33,554,432`；`elements` 数量 `1–128`，按数组顺序从底到顶绘制；可选 `rotation`（绕元素中心顺时针角度）。

### 推荐设备画布比例与安全区
| 目标设备 | 推荐画布尺寸 | `orientation` | 关键布局建议 |
| --- | --- | --- | --- |
| 通用横屏（默认） | `1280 × 520` | `landscape` | 兼顾手机横屏与宽屏车机 |
| 全面屏手机横屏 (19.5:9) | `1280 × 590` | `landscape` | `fit: "contain"`，大字主读数居中或偏左 |
| iPhone 灵动岛横屏 (19.5:9) | `1320 × 608` | `landscape` | 设 `"avoidCutout": true`，核心元素保持 `x >= 104` 避开左侧灵动岛 |
| 车机中控屏（领克 / 安卓） | `1920 × 952` 或 `1280 × 720` | `landscape` | `1920×952` 精准贴合扣除底部 128px 空调栏后的有效区 |
| 车机全液晶仪表屏 (8:3 通用) | `1920 × 720` | `landscape` | 无外置硬遮挡时可用经典左转速 + 中央行车信息 + 右车速三段式布局 |
| **23 款领克 03 地图模式 (CS11)** | `1920 × 720` | `landscape` | 存在不可关闭的外置 DIM 硬件覆盖，详见 [23 款领克 03 定位指南](lynk03-2023-cluster.md) 与 `presets/lynk03-2023-cs11/layout.json`：双态核心安全区 `455..1455, 150..605`、左上 `115..395, 10..245`、右上 `1475..1810, 10..165`；勿重复原厂车速与转速表盘 |
| 手机竖屏 | `390 × 760` | `portrait` | 仅手机端显示，车机端不加载竖屏主题 |

> 最新车机端（EasyDash Headunit）已原生兼容全部 **12 种横屏组件**（含 `vehicleDiagram`、`barGauge` 折角条 `elbow`、`radialGauge` 多指针 `series`）以及 `bootAnimation` 开机动画与开机音效。

---

## 2. 全部 12 种组件与高阶外观效果

省略 `gaugeStyle` 或设为 `"standard"` 时使用组件默认外观。

| `type` | 用途 | 可选 `gaugeStyle` 与核心能力字段 |
| --- | --- | --- |
| `metric` | 数值、挡位、计时卡片 | `timing` 计时数字、`scanline` 扫描数字、`sideBand` 侧标卡、`nameplate` 铭牌卡。支持 `format`: `"number"` / `"gear"` / `"timer"`、`decimals`(0–3)、`autoLabel`、`autoUnit`、`valuePrefix`、`valueSuffix`、`valueScale`、`valueOffset`、`valueFormula`、`fixedLayout`、`inlineDrivingLayout` |
| `arcGauge` | 弧形/环形进度仪表 | `segmented` 分段环、`minimal` 细环、`trackArc` 赛道粗弧、`blockArc` 断块环。支持 `min`、`max`、`startDegrees`(135)、`sweepDegrees`(270)、`segments`、`strokeWidth`、`showValue`、`color`、`trackColor` |
| `radialGauge` | 指针表 / 多通道同轴表盘 | `classic` 机械盘、`minimal` 简刻盘。支持 `showNeedle`、`needleStyle` (`"triangle"` 或线型)、`needleColor`、`needleWidth`、`needleLength`、`hubRadius`、`majorTicks`、`minorTicks`、`showTickLabels`、`tickLabelDivisor`、`ranges`（分段色带 `[{"from":7000,"to":9000,"color":"#FF4433","width":10}]`）、多通道 `series` (`[{"parameter","slot","slotLabel","color","label"}]`) |
| `barGauge` | 水平/竖直/折角进度条 | `solid` 连续条、`graduated` 阶梯条、`blockCells` 方格条、`dotMatrix` 点阵条。`layout`: `"horizontal"` / `"vertical"` / `"elbow"`（双通道折角条：主通道 `parameter` + 左侧副通道 `sideParameter`/`sideSlot`/`sideMin`/`sideMax`/`sideColor`/`outlineColor`/`outlineWidth`）；`segments`、`dotColumns`、`dotRows`、`showHeader` |
| `vehicleDiagram` | 俯视车身轮廓 + 4 路读数 | `standard` 标准左右分布、`outline` 线框车身、`compact` 左侧车身+右侧紧凑列表。数组字段 `parameters`、`slots`、`slotLabels`、`labels`、`units`、`decimals`（或 `decimalPlaces`）按通道索引一一对齐（最多 4 路）；`color`（车身线色）、`activeColor`（高亮色） |
| `traceChart` | 多通道实时遥测波形图 | `padding`、`borderRadius`、`backgroundColor`、`borderColor`、`gridColor`、`series` (`[{"parameter","slot","slotLabel","label","color"}]`) |
| `image` | 静态背景、装饰或音效联动图 | `url: "resource:xxx.webp"`、`fit` (`"fill"` / `"cover"` / `"contain"`)；若配合阈值音效，填 `cueId` 与 `focusUrl` 实现响铃瞬间弹出 |
| `rpmImage` | 随转速/数据三态切图或分段灯珠 | 绑定 `parameter`（默认 `rpm`），通过 `idleUrl`、`focusUrl`、`redlineUrl` 与 `idleThreshold`、`redlineThreshold` 切换 3 种状态（支持 PNG / 动态 WebP） |
| `panel` | 背景卡片与色块容器 | `backgroundColor`、`borderColor`、`borderWidth`、`borderRadius` |
| `label` | 静态标题/装饰文案 | `text`、`fontSize`、`color`、`align` (`"left"` / `"center"` / `"right"`)、`bold` |
| `line` | 分隔线与装饰细条 | `color`（横线设 `height: 1~4`，竖线设 `width: 1~4`） |
| `grid` | 兼容保留（渲染器默认隐藏） | 需要可见网格线时请用局部 `line` 或背景图绘制 |

### `metric` 精确定位模式（`fixedLayout: true`，底图无重名黄金方案）
当使用自定义底图绘制精致边框/色块时，**切勿把通道名字和单位画死在底图里**，应只保留边框和图标，并在 `metric` 上启用 `fixedLayout: true` 精确安放动态标签、数值与单位：
```json
{
  "type": "metric",
  "x": 36, "y": 198, "width": 216, "height": 58,
  "parameter": "coolant_temp_std", "slot": "coolant", "slotLabel": "冷却液温度",
  "fixedLayout": true,
  "label": "COOLANT", "autoLabel": true,
  "labelX": 6, "labelY": 5, "labelWidth": 135, "labelHeight": 14, "labelSize": 11, "labelColor": "#68DCE5", "labelAlign": "left",
  "valueX": 56, "valueY": 11, "valueWidth": 112, "valueHeight": 41, "fontSize": 41, "align": "right", "color": "#F2F4EB",
  "unit": "°C", "autoUnit": true,
  "unitX": 172, "unitY": 26, "unitWidth": 38, "unitHeight": 22, "unitSize": 15, "unitColor": "#B5C2BE", "unitAlign": "right",
  "decimals": 0, "format": "number"
}
```
> 坐标说明：`labelX/Y`、`valueX/Y`、`unitX/Y` 均为相对于该 `metric` 元素自身 `(x, y)` 的局部偏移。用户在 App 中替换通道时，`label` 与 `unit` 自动刷新，绝不会出现双名字。

### 报警与数值换算
- `alarmEnabled: true` 配合 `lowThreshold`、`highThreshold`、`dangerThreshold`（均按原始采样单位比较），触发时自动变色警告。
- `valueScale`、`valueOffset`：`显示值 = 原始值 × valueScale + valueOffset`；也可使用 `valueFormula` 表达式。
- `format`: `"gear"`（0 显示 `N`，负数显示 `R`），`"timer"`（秒转 `MM:SS`）；无有效采样时自动显示 `--`。

---

## 3. 开机动画与开机音效（`bootAnimation`）

在 manifest 根节点配置 `bootAnimation`，支持 5 套开箱预设，也可细粒度覆写每个子模块：

| `preset` | 效果说明 | 默认时长 |
| --- | --- | --- |
| `sweep` | 经典跑车仪表满量程扫表（指针/弧/条/LED 拉满回落） | 1500 ms |
| `mecha_init` | 机甲终端扫描线开场文案 + 中心向外错峰缩放入场 + 全表扫表 + 数字滚表 | 1700 ms |
| `minimal_fade` | 极简优雅逐层淡入（无扫表） | 900 ms |
| `logo_sweep` | 开场图/Logo 缩放淡出 + 仪表淡入 + 满量程扫表 | 1800 ms |
| `none` | 关闭开机动画 | — |

### 完整配置示例（支持全屏动态 WebP 开场 + 扫表 + 开机音效）
```json
"bootAnimation": {
  "enabled": true,
  "preset": "logo_sweep",
  "durationMs": 3200,
  "skipWhenDriving": true,
  "intro": {
    "durationMs": 2050,
    "image": "resource:boot_intro.webp",
    "effect": "fadeOut",
    "textLines": []
  },
  "entrance": {
    "effect": "fadeScale",
    "startMs": 1800,
    "itemDurationMs": 300,
    "staggerMs": 40,
    "order": "centerOut"
  },
  "gaugeSweep": {
    "enabled": true,
    "startMs": 1850,
    "upMs": 550,
    "holdMs": 180,
    "downMs": 550,
    "easing": "easeOutCubic",
    "targets": "all",
    "metricRoll": true
  },
  "sound": "resource:boot_sound.wav"
}
```
- **全屏透明动效技巧**：当 `intro.image` 非空且 `intro.textLines` 为空数组（或省略）时，手机端与车机端均会**透明底全屏 `cover` 播放**该图片/动态 WebP（建议 `loopCount=1`，最后几帧渐隐），无黑底遮挡，演完无缝切入下方正在扫表的仪表！
- **有文字的开场遮罩**：填写 `textLines`（最多 3 行）时，自动以主题底色为遮罩居中展示 Logo + 终端文案；`intro.effect` 可选 `"fadeOut"` / `"zoomFadeOut"` / `"scanlineFadeOut"`。
- `entrance.effect` 可选 `"none"` / `"fade"` / `"fadeScale"` / `"slideUp"` / `"slideDown"` / `"slideLeft"` / `"slideRight"`；`order` 可选 `"layer"` / `"centerOut"`。
- `gaugeSweep.targets` 可选 `"all"` 或 `"primary"`（仅转速与车速）；`easing` 可选 `"easeOutCubic"` / `"easeInOutCubic"` / `"linear"`。
- `durationMs` 范围 `300–10000`（最长 10 秒），`intro.durationMs` 范围 `0–8000`（开场层最长 8 秒），`entrance.staggerMs` 范围 `0–500`，`skipWhenDriving: true` 表示车速 > 5 km/h 时自动跳过开机遮罩。

---

## 4. 车辆通道（`parameter`）与换绑槽位（`slot`）

`parameter` 决定默认数据源，`slot` 标识用户在 App/车机上可重新绑定的槽位，`slotLabel` 为换绑弹窗里显示的中文名。需联动换绑的组件共用同一 `slot`；需独立换绑则各自命名唯一 `slot`。

| 读数 | 推荐 `parameter` ID | 原始单位 | 备注 |
| --- | --- | --- | --- |
| 发动机转速、车速 | `rpm`、`speed` | RPM、km/h | 全车型通用 |
| 水温、进气温度、机油温度 | `coolant_temp_std`、`intake_temp_std`、`oil_temp_std` | °C | 标准 OBD |
| 电瓶电压 | `battery_voltage` | V | 建议 `decimals: 1` |
| 节气门开度、发动机负荷 | `throttle_std`、`engine_load_std` | % | `0–100` |
| 涡轮增压（表压） | `turbo_boost_std` | bar | `-1.0–2.5`，建议 `decimals: 2` |
| 进气歧管绝对压力、空气流量 | `turbo_std`、`maf_std` | kPa、g/s | `turbo_std` 为绝对压力 |
| 空燃比、发动机运行时长 | `afr_std`、`run_time_std` | λ、s | `run_time_std` 配 `format: "timer"` |
| 厂家扩展通道示例 | `gear_lufi1`、`oil_temp_lufi1`、`gearbox_temp_cma_t2` | 挡位、°C、°C | `gear_lufi1` 配 `format: "gear"`、`unit: ""` |

---

## 5. 图片、动态 WebP、音效与 `.easydash.json` 打包规则

- **图片与动态 WebP（放入顶层 `resources`）**：支持 PNG、JPEG、WebP（含动画 WebP），最多 64 张，单张 <= 8 MiB，单边 <= 8192，总像素 <= 16,777,216。文件名仅用英文字母/数字/点/下划线/连字符，首字符为字母或数字，忽略大小写唯一。引用写 `"resource:文件名"`。
- **音频（必须放入顶层 `audioResources`，严禁放进 `resources`）**：支持 8–48 kHz、16 位小端无压缩 PCM WAV（单声道或双声道），单段 <= 3 秒、<= 600 KiB，总计最多 8 份（含 `soundCues` 与 `bootAnimation.sound`）。
- **阈值音效（`soundCues`）**：
  ```json
  [
    {
      "id": "shift_cue", "slot": "engine_speed", "parameter": "rpm",
      "source": "resource:shift.wav", "threshold": 5000, "hysteresis": 300,
      "minIntervalMs": 3000, "volume": 0.45
    }
  ]
  ```
  当读数自下而上穿过 `threshold` 时触发一次，需回落至 `threshold - hysteresis` 以下且间隔 >= `minIntervalMs`（250–60000）才可再次触发。给一个 `image` 配置相同 `cueId` 与 `focusUrl` 可在播放瞬间同步点亮视觉特效。
- **整包封装**：外层 `{"format":"easydash.theme","version":1,"watchface":{...},"resources":{...},"audioResources":{...}}`，全部素材原始字节 <= 24 MiB，编码后完整 `.easydash.json` <= 32 MiB。无素材时 `resources` 为 `{}`。
