## 1. 导网表、配库

- OrCAD Capture CIS：`Tools → Create Netlist → PCB Editor`，导出网表。
- Allegro PCB Editor：`User Preferences → Paths → Library`，检查 `psmpath`（封装）和 `padpath`（焊盘）。
- `Import Netlist` 导入网表。
- Grid：布局用 5 mil，布线改成 1 mil。

## 2. 板框、布线边界和摆件

1. 选 `Board Geometry / Outline`，用 Shape 画板框。
2. Z-Copy，目标层选 `Route Keepin`，往板框内缩 20 mil。框选 Outline，确认生成的边界在板框里面。
3. `Place → Quickplace` 先把器件放出来，再手动调整位置。

## 3. Constraint Manager

右上角的小表格打开约束管理器。下面是之前练习时用的值，换板子后按叠层和阻抗计算结果重填。

| 项目 | 操作记录 |
|---|---|
| Physical | Line 设 6 mil。差分线宽 4 mil，Gap 8 mil |
| Via | 加过孔 `8-14F`，开窗看实际焊盘库定义 |
| Spacing | 普通间距曾用 3.5 mil，高速线按网络分组另设 |
| 差分对 | `Logic → Assign Differential Pair`，选 P、N 两条网络，确认配对 |
| XNet | `Analyze → Assign Model`，点串联电阻，Create，确认电阻两侧网络是否连成 XNet |
| Electrical | 对内等长用 Static Phase，练习值 5 mil。在 Analysis Modes 里勾选需要的差分检查项 |

之前还记了相对延迟“0 / 25 mil”，具体字段和参照网络待核对。

## 4. 走线、铺铜、调长

- Route：选 Hug Only。双击打过孔，Slide 推线。
- Shape：铺铜。
- `Route → Timing Vision`：看各线长短。当时的显示是绿色达标、黄色偏长、红色偏短。
- Delay Tune：选短线拉蛇形，单端间距按 3W 记，拐角用 45°。
- 调完再跑 DRC，查间距和等长。