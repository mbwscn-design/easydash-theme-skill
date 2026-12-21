# 2023 款领克 03（CS11 地图模式 1920×720）硬件覆盖定位与高定设计指南

2023 款领克 03（CS11，高通 8155 + 外置 DIM 仪表 ECU）切至全屏地图模式后，EasyDash 通过副屏 `Display 2` 占据 `1920×720`（`DisplayPreset.LYNK_03_2023`，1:1 物理像素对齐）。外置 DIM 硬件会在 LVDS 视频流**最顶层**强制合成原厂车速、转速条、挡位、温度、时钟、指示灯、油量、水温条、右上返回菜单键及总里程，无法由车机关闭。

本技能内置了经过实车像素校准网格（残差 `<1px`）与双背景解析抠图提取的**日常行车态（无胎压界面）定位蓝图、1:1 透明覆盖层、像素占用掩码、27 个独立透明硬件元素及精确坐标表**，全部位于 `presets/lynk03-2023-cs11/`。

![2023 款领克 03 地图模式硬件覆盖定位蓝图](../presets/lynk03-2023-cs11/blueprint_1920x720.png)

---

## 1. 预设文件清单（`presets/lynk03-2023-cs11/`）

| 相对路径 | 用途 |
| --- | --- |
| `presets/lynk03-2023-cs11/layout.json` | 机器可读的精确坐标表（安全区、27 个日常硬件覆盖元素坐标、原厂高定美学规范与相对图标路径） |
| `presets/lynk03-2023-cs11/blueprint_1920x720.png` | `1920×720` 日常行车态定位蓝图（绿=安全区、红=常驻元素、黄=动态灯位、青=右上返回菜单键，不显示胎压界面） |
| `presets/lynk03-2023-cs11/overlays/dim_overlay_collapsed_rgba_1920x720.png` | **1:1 透明硬件覆盖层（日常行车态，不显示胎压界面）**，验收预览与 EasyDash Studio 实时叠层共用 |
| `presets/lynk03-2023-cs11/overlays/dim_occupancy_mask_collapsed_1920x720.png` | 1:1 像素占用热力掩码（用于程序化检测元素零碰撞） |
| `presets/lynk03-2023-cs11/icons_contact_sheet.png` | 全部 27 个提取透明元素的平铺索引预览图 |
| `presets/lynk03-2023-cs11/icons/*.png` | 27 个独立透明硬件元素 PNG（与 `layout.json` 一一对应） |

---

## 2. 画布与安全区坐标（`1920 × 720`，左上角原点）

```json
"canvas": { "width": 1920, "height": 720, "fit": "contain" },
"orientation": "landscape"
```

| 安全区 ID | 坐标 `(x, y)` | 尺寸 `w × h` | 覆盖范围 `x2, y2` | 使用说明 |
| --- | --- | --- | --- | --- |
| `center_primary_safe` | `(455, 150)` | `1000 × 455` | `455..1455, 150..605` | **黄金主舞台（最推荐）**：极简高定主题优先将主焦点（如大号线性增压 + 下方 4 列无框工况带）全部收敛于此，留出充裕呼吸感 |
| `left_upper_pocket` | `(115, 10)` | `280 × 235` | `115..395, 10..245` | **左上安全区**（避开左车速尺 `<=109`、安全带灯 `>=408`、车速数字 `>=259`），适合放极简品牌蚀刻标识 |
| `right_upper_pocket` | `(1475, 10)` | `335 × 155` | `1475..1810, 10..165` | **右上安全区**（避开右上绿灯 `<=1456`、右转速尺 `>=1815`、菜单键 `>=176`），适合放对称状态微标或轻量工况 |
| `right_menu_left_slot` | `(1475, 170)` | `215 × 78` | `1475..1690, 170..248` | **右上返回菜单键左侧区**（避开菜单键 `1697..1761, 176..243`），可按需放行车计时 (`run_time_std`) |
| `right_bay_safe` | `(1475, 254)` | `330 × 236` | `1475..1805, 254..490` | **右侧中下可选扩展区**（位于返回菜单键 `y<=243` 下方、`x1000r/min` `y>=501` 上方），既可留白衬托高级景深，也可按需扩展次级遥测 |
| `center_wide_safe` | `(455, 255)` | `1350 × 240` | `455..1805, 255..495` | 中央与右侧贯通宽幅安全区 |
| `left_mid_clear_column` | `(115, 250)` | `85 × 355` | `115..200, 250..605` | 左侧车速尺与车速大数字之间的细竖条（3 位数车速会向左扩至 `x≈225`，`x<=200` 保持安全） |

---

## 3. 全部 27 个原厂硬件覆盖元素坐标表

### 3.1 顶部黑槽、状态与动态指示灯
| ID | 中文名 | 坐标 `(x, y)` | 尺寸 `w × h` | 区域 `x2, y2` | 出现时机 | 切图 (`presets/lynk03-2023-cs11/`) |
| --- | --- | --- | --- | --- | --- | --- |
| `top_center_notch_gradient` | 顶部中央黑色半透明凹槽 | `(460, 0)` | `1001 × 137` | `460..1461, 0..137` | `always` | `icons/top_center_notch_gradient.png` |
| `top_outside_temp` | 车外温度 (`12°C`) | `(717, 36)` | `77 × 35` | `717..794, 36..71` | `always` | `icons/top_outside_temp.png` |
| `top_gear` | 当前挡位 (`P/R/N/D/M`) | `(943, 25)` | `38 × 56` | `943..981, 25..81` | `always` | `icons/top_gear.png` |
| `top_clock` | 时钟 (`05:00`) | `(1107, 37)` | `111 × 35` | `1107..1218, 37..72` | `always` | `icons/top_clock.png` |
| `lamp_seatbelt` | 安全带未系指示灯 | `(408, 30)` | `34 × 44` | `408..442, 30..74` | `dynamic_lamp` | `icons/lamp_seatbelt.png` |
| `lamp_park_brake` | 电子手刹指示灯 (`P`) | `(580, 92)` | `50 × 39` | `580..630, 92..131` | `dynamic_lamp` | `icons/lamp_park_brake.png` |
| `lamp_low_beam` | 近光灯指示灯 | `(642, 97)` | `48 × 31` | `642..690, 97..128` | `dynamic_lamp` | `icons/lamp_low_beam.png` |
| `lamp_position_light` | 示宽灯指示灯 | `(699, 101)` | `50 × 23` | `699..749, 101..124` | `dynamic_lamp` | `icons/lamp_position_light.png` |
| `lamp_lane_keep` | 车道保持指示灯 | `(1301, 95)` | `30 × 35` | `1301..1331, 95..130` | `dynamic_lamp` | `icons/lamp_lane_keep.png` |
| `lamp_top_right_adas` | 右上绿灯位（辅助/灯光） | `(1414, 29)` | `42 × 44` | `1414..1456, 29..73` | `dynamic_lamp` | `icons/lamp_top_right_adas.png` |

### 3.2 左侧车速、智驾三联与油量区
| ID | 中文名 | 坐标 `(x, y)` | 尺寸 `w × h` | 区域 `x2, y2` | 出现时机 | 切图 (`presets/lynk03-2023-cs11/`) |
| --- | --- | --- | --- | --- | --- | --- |
| `left_speed_scale_bar` | 左侧车速纵向刻度尺 (`0–260`) | `(8, 118)` | `101 × 529` | `8..109, 118..647` | `always` | `icons/left_speed_scale_bar.png` |
| `left_speed_readout` | 车速大数字 + `km/h`（3 位数预留 `x=225..423`） | `(290, 259)` | `68 × 126` | `290..358, 259..385` | `always` | `icons/left_speed_readout.png` |
| `left_adas_selector_group` | 巡航/限速三联图标组整体 | `(212, 381)` | `225 × 84` | `212..437, 381..465` | `always` | `icons/left_adas_selector_group.png` |
| `left_adas_icon_lim` | 限速子图标 (`LIM`) | `(231, 388)` | `56 × 71` | `231..287, 388..459` | `always` | `icons/left_adas_icon_lim.png` |
| `left_adas_icon_acc` | 巡航/智驾居中子图标 | `(286, 382)` | `77 × 83` | `286..363, 382..465` | `always` | `icons/left_adas_icon_acc.png` |
| `left_adas_icon_follow` | 跟车/车距子图标 | `(362, 388)` | `56 × 70` | `362..418, 388..458` | `always` | `icons/left_adas_icon_follow.png` |
| `left_fuel_gauge` | 油量表 + 油枪 + 续航里程 | `(212, 553)` | `241 × 76` | `212..453, 553..629` | `always` | `icons/left_fuel_gauge.png` |
| `icon_fuel_pump` | 油枪单独图标 | `(260, 553)` | `42 × 40` | `260..302, 553..593` | `always` | `icons/icon_fuel_pump.png` |

### 3.3 右侧转速条、返回菜单键与水温区
| ID | 中文名 | 坐标 `(x, y)` | 尺寸 `w × h` | 区域 `x2, y2` | 出现时机 | 切图 (`presets/lynk03-2023-cs11/`) |
| --- | --- | --- | --- | --- | --- | --- |
| `right_rpm_scale_bar` | 右侧转速纵向刻度尺 (`0–8 + OFF`) | `(1815, 117)` | `102 × 530` | `1815..1917, 117..647` | `always` | `icons/right_rpm_scale_bar.png` |
| `right_menu_button_collapsed` | 右上角返回菜单图标 | `(1697, 176)` | `64 × 67` | `1697..1761, 176..243` | `always` | `icons/right_menu_button_collapsed.png` |
| `right_rpm_unit` | 转速单位标签 (`x1000r/min`) | `(1528, 501)` | `129 × 23` | `1528..1657, 501..524` | `always` | `icons/right_rpm_unit.png` |
| `right_coolant_gauge` | 水温表 (`C / 图标 / H` + 进度条) | `(1480, 551)` | `237 × 78` | `1480..1717, 551..629` | `always` | `icons/right_coolant_gauge.png` |
| `icon_coolant_temp` | 水温单独图标 | `(1580, 551)` | `45 × 40` | `1580..1625, 551..591` | `always` | `icons/icon_coolant_temp.png` |

### 3.4 底部羽化黑栏与状态区
| ID | 中文名 | 坐标 `(x, y)` | 尺寸 `w × h` | 区域 `x2, y2` | 出现时机 | 切图 (`presets/lynk03-2023-cs11/`) |
| --- | --- | --- | --- | --- | --- | --- |
| `bottom_gradient_vignette` | 底部全宽黑色半透明羽化条 | `(0, 600)` | `1920 × 120` | `0..1920, 600..720` | `always` | `icons/bottom_gradient_vignette.png` |
| `bottom_odometer` | 底部总里程 (`49504 km`) | `(440, 654)` | `167 × 49` | `440..607, 654..703` | `always` | `icons/bottom_odometer.png` |
| `bottom_drive_mode` | 底部驾驶模式 (`舒适/运动`等) | `(1246, 671)` | `56 × 30` | `1246..1302, 671..701` | `always` | `icons/bottom_drive_mode.png` |
| `bottom_adas_road_icon` | 底部车道/辅助图标 | `(1618, 648)` | `71 × 65` | `1618..1689, 648..713` | `always` | `icons/bottom_adas_road_icon.png` |

---

## 4. 原厂高定避让与极简美学铁律

1. **禁止重复原厂已有元素 & 忌堆砌满屏方框**：
   - 原厂已常驻左 `0–260` 车速竖条 + 左大数字 `km/h`、右 `0–8 ×1000r/min` 转速竖条、顶部挡位/车外温/时钟、左下油量、右下水温槽、底部总里程/驾驶模式。
   - **不要**再画重复车速表、大转速圆盘或 10+ 格塞满屏幕的 BI 卡片；默认精简至 **4–6 项核心原厂缺失工况**（如：涡轮增压主读数 + 机油温度、变速箱油温、精准冷却液温度、系统电压），把大量留白与烟熏景深留给视觉呼吸感。
2. **去框去圆，用建筑级层次融接原厂**：
   - **不要**用硬边亮色描边方框把数据或原厂覆盖“圈起来”；
   - 推荐采用**烟熏光学玻璃底板 + 微颗粒抗色带**，顶部用拉丝金属双翼线自然贴合原厂黑槽下缘 (`y=102 -> 141`)，底部用柔光地平线 (`y=602`) 过渡进原厂深黑里程栏，左右边缘以微弱垂线 (`x=446 / 1474`) 与极淡红区光晕（对应右侧 6–8k RPM `y=118..242`）建立三区座舱感；
   - **90/10 配色纪律**：90% 深黑烟熏钛灰与银白数字 (`#F2F6FA`)，仅 10% 领潮青 (`#00D4E8`) 用于增压焦点与零点基准，赛道红 (`#F03848`) 留给红区刻度与超限报警；
   - 中央黄金主舞台可采用**无圆建筑排版**：顶部黑槽下藏超细 10 颗光学换挡光带 (`x=680..1240, y=150..164`) + `6500 RPM` 换挡提示音，正中放置大号增压读数 (`112px`) 与 `880px` 贯穿式光学线性增压条 (`-0.8..+1.5 bar`，`0.0` 青色零点三角 + `+1.2..+1.5` 红色超压线)，下方一字排开 4 列无框工况带（单色线图标 + `autoLabel: true` + `50px` 数字 + `3px` 实心银灰进度条）。
3. **车机性能与换绑规范**：
   - 23 款 CS11 车机为 Android 9（API 28），换挡灯优先用静态 PNG 分层 `rpmImage` 与原生矢量组件，避免常驻高帧率动态 WebP。
   - 所有工况 `metric` 必须设置 `autoLabel: true, autoUnit: true` 与唯一 `slot`，底图严禁把中文标题和单位画死，确保用户在 App/车机端一键自由换绑不重字。
4. **仿真验收流程**：
   - 将 `presets/lynk03-2023-cs11/overlays/dim_overlay_collapsed_rgba_1920x720.png`（或在 EasyDash Studio 打开「23款03原厂叠层」开关）1:1 叠在最上层验收，确认零压字、零挡灯、3 位数车速留白充足。

---

## 5. 23 款领克 03 推荐实车通道（三端通用）

| 用途 | `parameter` | 建议 `slot` | 原始单位与换算说明 |
| --- | --- | --- | --- |
| 涡轮增压（表压 bar，视觉主焦点） | `turbo_std` | `boost` | 原始 `kPa`（`20..250`）；`metric` 设 `valueScale: 0.01, valueOffset: -1.0, decimals: 2` 显示 `-0.80..+1.50 bar`；条形表用原始 `min: 20, max: 250`，报警建议 `highThreshold: 215 / dangerThreshold: 230` |
| 机油温度 | `oil_temp_lufi1` | `oil_temp` | `°C`，车机端自动映射 `lufi_VOLVO_oil_t1`（预警 115 / 报警 125） |
| 变速箱油温 | `gearbox_temp_cma_t2` | `atf_temp` | `°C`，车机端自动映射 `lufi_VOLVO_at_oilt2`（预警 110 / 报警 122） |
| 精准冷却液温度 | `coolant_temp_std` | `coolant_temp` | `°C`（`40..130`，预警 105 / 报警 112，补足右下原厂无数字水温条） |
| 系统电压 | `battery_voltage` | `voltage` | `V`（`9..16`，1 位小数，低 11.8 / 高 15.2 / 危 15.8） |
| 换挡灯转速 | `rpm` | `rpm` | `RPM`，仅供顶部隐藏式 `rpmImage` 换挡光带与 `soundCues`（4200/5200/5900/6500） |
| 可选次级扩展通道 | `intake_temp_std` / `maf_std` / `throttle_std` / `engine_load_std` / `afr_std` / `ign_advance_std` / `run_time_std` / `ltft_std` | 对应独立 `slot` | 如需高信息密度遥测，可按需布局于右侧可选扩展区 (`1475..1805, 254..490`) 或菜单键左侧 (`1475..1690, 170..248`) |
