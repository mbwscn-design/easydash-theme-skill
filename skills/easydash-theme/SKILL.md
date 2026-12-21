---
name: easydash-theme
license: MIT
description: 根据文字、参考图或已有工程，生成和修改可在 EasyDash Studio、手机 App（iPhone / Android）与车机端导入的汽车仪表主题包，支持 12 类原生组件、多段换挡灯、三态立绘、开机扫表与动态 WebP 开场动画、开机与阈值音效、灵动岛避让、23 款领克 03 地图模式硬件覆盖精确避让/融合预设及多屏比例适配。用户需要主题设计、换肤或可编辑的 .easydash.json 时使用。
---

# EasyDash 仪表主题生成器

交付用户能直接打开、模拟、微调并发布到主题市场的 `.easydash.json`。使用者只需要本技能与自己的想法或素材。以下相对路径均以含本文件的技能目录为起点，生成结果放在用户当前工程或指定的交付目录。

## 能做出哪些高级视觉与交互效果

在规划方案前，充分运用 EasyDash 渲染引擎（手机端 + 车机端 + Studio 全端兼容）已原生支持的 8 大能力，而不是只堆基础方块：

1. **开机动画与开机音效（`bootAnimation`）**
   - **仪表满量程扫表（`gaugeSweep`）**：启动时所有指针表、弧形表、条形表、分段 LED（`rpmImage`）甚至数字卡片（`metricRoll: true`）从最小值拉满再回落到实时车况；车速 > 5 km/h 自动跳过（`skipWhenDriving: true`）确保安全。
   - **元素错峰入场（`entrance`）**：支持 `fade` / `fadeScale` / `slideUp` / `slideDown` / `slideLeft` / `slideRight`，可按图层顺序（`layer`）或中心向外波纹扩散（`centerOut`）。
   - **电影级全屏动效开场（`intro.image`）**：传入无文字的全屏 PNG 或动态 WebP（如 60 帧机甲觉醒动画、`loopCount=1`），开场透明铺满播放完毕后自然淡出切入主仪表；也可搭配 1–3 行机甲终端扫描线文案（`scanlineFadeOut`）。
   - **开机专属音效（`bootAnimation.sound`）**：将 16 位 PCM WAV 放入 `audioResources`，开机动画启动瞬间同步播放（与导航/音乐混音不抢焦点）。
2. **多段变色换挡灯 & 能量块阵列**
   - 用多段 `barGauge`（如 0–5000 绿 / 5000–7000 黄 / 7000–9000 红）或一排 `rpmImage` 灯珠/八边形能量块，精准复刻赛车顶置换挡灯、转速尺或机甲能量槽。
3. **三态角色立绘 / 动态 WebP 随转速切换（`rpmImage`）**
   - 绑定 `rpm`（或车速/增压），按 `idleThreshold` 与 `redlineThreshold` 在三张同构图静态图或动态 WebP 间无抖动切换（例如怠速闭眼 -> 巡航睁眼 -> 高转觉醒爆气）。
4. **双通道折角条 & 多通道同轴指针盘**
   - `barGauge` 设置 `layout: "elbow"`：绘制左侧副通道竖条（`sideParameter`）+ 主通道弯折横条（`parameter`），一组件同显双遥测。
   - `radialGauge` 配置 `series` 数组：在同一表盘内渲染多根独立配色的指针与进度弧，适合转速 + 节气门、水温 + 油温同盘对比。
5. **俯视车身状态图 & 实时遥测历史曲线**
   - `vehicleDiagram`：自带矢量俯视轿车轮廓（`standard` / `outline` 线框 / `compact` 紧凑列表），环绕车身同时展示最多 4 路车辆数据。
   - `traceChart`：支持多条自定义配色实时采样波形曲线，直观呈现车速、增压或节气门历史走势。
6. **底图与动态卡片无缝贴合（`fixedLayout: true`，彻底杜绝换通道重名）**
   - **黄金法则**：如果使用自定义底图（画框、斜切机甲边框、纹理、小图标），**严禁把通道标题和单位画死在底图里**（否则用户在 App 里替换通道时会出现旧底图字 + 新动态字重叠！）。
   - 正确做法：底图只保留框线、底色和装饰，使用 `metric` 的 `fixedLayout: true` + `labelX/Y/Width/Height` + `valueX/Y/Width/Height` + `unitX/Y/Width/Height` + `autoLabel: true` + `autoUnit: true` 精确对齐框内坐标。
7. **阈值报警着色 & 声音触发联动闪屏**
   - 任意数值卡/仪表开启 `alarmEnabled: true` + `lowThreshold` / `highThreshold` / `dangerThreshold`，超限自动变色提醒。
   - `soundCues` 到达阈值（带回差 `hysteresis` 与冷却 `minIntervalMs`）时播报 WAV 提示音，并可联动同 `cueId` 的 `image`（`focusUrl`）在响铃瞬间弹出警示徽章或高光图层。
8. **全设备比例、灵动岛与实车硬件覆盖预设适配**
   - 通用横屏 `1280×520`、手机全面屏横屏 `1280×590`、**iPhone 灵动岛横屏 `1320×608`**（设 `"avoidCutout": true` 且主元素保持 `x >= 104`）、车机中控屏 `1920×952`（扣除底部 128px 空调栏）或 `1280×720`、**车机 8:3 全液晶仪表屏 `1920×720`**、手机竖屏 `390×760`。
   - **23 款领克 03（CS11 地图模式 `1920×720`）硬件覆盖避让与高定美学预设**：内置实车光学标定定位蓝图、日常行车态（不显示胎压界面）1:1 透明覆盖层、像素占用掩码、27 个独立透明硬件元素及精确坐标 JSON（见 [23 款领克 03 仪表定位指南](references/lynk03-2023-cluster.md) 与 `presets/lynk03-2023-cs11/layout.json`）。制作该车型主题时必须避让顶部黑槽/指示灯、左右竖条刻度、左车速/ADAS/油量、右上返回菜单键 (`1697..1761, 176..243`)、`x1000r/min`/右下水温与底部黑栏；**禁止重复绘制原厂已有的车速表与转速大盘**；推荐采用原厂北欧极简无圆无框高定风格（精选 4–6 项核心通道、大留白、90/10 烟熏钛灰与领潮青配色，拒绝满屏硬边框卡片），并叠加 `presets/lynk03-2023-cs11/overlays/dim_overlay_collapsed_rgba_1920x720.png`（或在 EasyDash Studio 开启「23款03原厂叠层」）完成 1:1 验收。

## 从设计到可编辑主题

1. **先定目标屏幕、硬件避让与视觉主次**：已有工程沿用原画布；新作按用户设备选择上述画布比例（未指定时默认横屏 `1280×520`）。若目标为 **23 款领克 03（CS11 地图模式 `1920×720`）**，先读取 [23 款领克 03 仪表定位指南](references/lynk03-2023-cluster.md) 与 `presets/lynk03-2023-cs11/layout.json`：坚持**少即是多、无圆无框、零重复**原则，将核心视觉焦点（如大号线性涡轮增压 + 下方 4 列无框机油/变速箱/水温/电压）收敛在黄金主舞台 `455..1455, 150..605`，左上 `115..395, 10..245` 与右上 `1475..1810, 10..165` 仅放轻量品牌蚀刻，右侧中下可选扩展区（`1475..1805, 254..490`，避开右上返回菜单键 `1697..1761, 176..243` 与 `x1000r/min`）默认留白或仅按需加次级遥测，用拉丝细线与烟熏玻璃景深自然衔接原厂硬件，绝不画满屏硬边方框。参考图用于提取构图、刻度、配色与动效逻辑；实时读数一律由原生组件驱动。
2. **严格遵守格式与通道规范**：查 [主题格式与通道表](references/theme-format.md) 选用真实支持的组件、参数 ID、单位与资源字段。需要起点时可参考 [无外部素材的示例清单](assets/starter.json)。新作品使用独立 `id`；修订旧作时保留原 `id`、已有 `slot`、多通道顺序及既有素材。需要联动换绑的两个组件（例如转速数字与转速环）共用同一个 `slot`。
3. **选对外观与动态标签**：每个可替换的 `metric` 默认设置 `"autoLabel": true, "autoUnit": true` 并配清晰中文 `slotLabel`。按场景选 `gaugeStyle`（如车速用 `timing` 计时数字，电压用 `nameplate` 铭牌卡，转速环用 `trackArc`/`blockArc`，进度条用 `blockCells`/`dotMatrix`）。根据目标车型合理设置 `min`/`max` 与报警阈值，不把某款车的红线硬套给所有车。
4. **合理嵌入离线素材**：图片（PNG/JPEG/WebP）放外层 `resources`，音频（16 位 PCM WAV）放外层 `audioResources`，严禁混放。用户只给了文字风格且无本地图片时，优先纯用原生矢量组件做出精致可用的完整主题，不编造不存在的 `resource:` 引用。

## 打包、校验与交付

运行随附的 Python 3 打包脚本（已支持自动校验并打包 `bootAnimation.intro.image` 与 `bootAnimation.sound`），Windows 将 `python3` 换为 `py -3`：

```sh
python3 "<技能目录>/scripts/pack_theme.py" "./manifest.json" --out "./赛道主题.easydash.json"
```

有本地图片或 WAV 时，加上 `--assets "./素材"`。修订带素材的导出包时，复制原文件到工作目录，只修改副本中的 `watchface`，再以该副本作为输入重新打包，即可无损保留原资源、ID 与槽位。

交付前务必核对：
- 所有元素在画布边界内（`x >= 0, y >= 0, x + width <= canvas.width, y + height <= canvas.height`），无遮挡且留足长数字与 `--` 占位空间；
- 所有颜色为 `#RRGGBB` 或 `#AARRGGBB`，所有 `metric` 已设 `autoLabel: true`；
- 告知用户导入方式：新版 EasyDash Studio（0.2.8+）可直接点顶部 **「AI 创作 / JSON → 粘贴导入 → 校验并应用到画布」** 或 **「打开工程」** 播放模拟数据与开机动画；手机端从 **「主题中心 → 导入主题」** 导入。

普通聊天工具（豆包、DeepSeek、ChatGPT）用户可直接复制 [完整对话提示词](references/通用对话提示词.txt)；各场景范例见 [开始使用与提示词](使用与提示词.md)。
