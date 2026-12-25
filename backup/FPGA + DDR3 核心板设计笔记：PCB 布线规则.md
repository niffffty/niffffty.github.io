## 1. DDR3 信号分组

这块 FPGA 核心板用的是 16 位 DDR3。按原理图里的信号清单，FPGA 和 DDR3 之间共 **48 根信号线**。在 Allegro 里设规则时分三组。

| 分组 | 信号 | 根数 |
|---|---|---:|
| 低字节 | DQ0～DQ7、LDQS_P、LDQS_N、LDM | 11 |
| 高字节 | DQ8～DQ15、UDQS_P、UDQS_N、UDM | 11 |
| 控制线与时钟线（含地址） | A0～A13、BA0～BA2、CS_N、RAS_N、CAS_N、WE_N、CKE、ODT、RESET_N、CLK_P、CLK_N | 26 |

前两组各有 8 根数据线、2 根 DQS 和 1 根 DM。第三组有 14 根地址线、3 根 Bank 地址线、7 根控制线和 2 根时钟线。差分对的 P、N 各算一根，电源、地、VREF 和 ZQ 电阻走线不计入这 48 根。

## 2. 阻抗、等长

手册：UG020012，第 6.4 节原理图、第 6.6 节 PCB。

- 单端 50 Ω：DQ、DM、地址和控制线。
- 差分 100 Ω：LDQS、UDQS、CLK，共 3 对。CLK 阻抗容差 ±10%。

| 检查项目 | 本板记录的目标 |
|---|---|
| CLK、LDQS、UDQS 各自的 P/N 长度差 | 每对小于 5 mil |
| 同一字节内 DQ、DM 相对本组 DQS 的长度差 | 小于 50 mil |
| 字节组走线长度 | 控制在 1500 mil 以内 |
| CLK 与地址、控制线 | CLK 略长，建议长度差小于 200 mil |
| 两个字节组之间 | 可错开 200～300 mil |
| DQS 换层 | 不超过 2 次 |
| ZQ 电阻走线 | 小于 100 mil |

时延关系：`0 < tCLK − tDQS < TCK / 4`。计算时计入 FPGA 封装延迟和过孔延迟。

## 3. 六层板叠层

嘉立创 JLC06161H-3313E，成品板厚 1.65 mm ±10%。L3、L4 都走信号，选 3313E 是因为这两层隔得比较远。

| 层 | 用途 | 本次优先安排的信号 |
|---|---|---|
| L1 · TOP | 顶层 | 器件引出，按顶层阻抗参数走线 |
| L2 · GND | 地平面 | 参考平面 |
| L3 · SIG1 | 内层信号 | CLK、两对 DQS、DQ0～15、LDM、UDM |
| L4 · SIG2 | 内层信号 | A0～13、BA0～2、CS_N、RAS_N、CAS_N、WE_N、CKE、ODT、RESET_N |
| L5 · PWR | 电源平面 | 参考平面 |
| L6 · BOTTOM | 底层 | 暂未记录 DDR3 分配 |

## 4. 线宽和差分对内间距

嘉立创阻抗计算器里先选叠层和参考层。单端填 50 Ω 求线宽，差分填 100 Ω 和对内间距求线宽。TOP 的差分间距填 6 mil，SIG1 填 8 mil。

| 走线层 | 50 Ω 单端线宽 | 100 Ω 差分线宽 | 差分对内间距 |
|---|---:|---:|---:|
| TOP | 5.7 mil | 4.1 mil | 6 mil |
| SIG1 | 5.1 mil | 4 mil | 8 mil |
| SIG2 | 5.1 mil | 暂不用 | 暂不用 |

## 5. 线间距

H 是走线到参考平面的距离。TOP 为 0.0994 mm，SIG1 和 SIG2 都是 0.1 mm。三层的 H 都按 4 mil 取，3H 取 12 mil，5H 取 20 mil。

| 信号 | 间距规则 | 本板取值 |
|---|---|---|
| 同组 DQ 之间、同组地址线之间 | ≥ 3H | ≥ 12 mil |
| 不同字节组之间、地址与数据之间 | ≥ 5H | ≥ 20 mil |
| DQS 或 CLK 与其他信号之间 | ≥ 5H | ≥ 20 mil |
| 同一差分对的 P 与 N 之间 | 按阻抗结果 | TOP 6 mil，SIG1 8 mil |

蛇形线间距：单端 3W，差分 5W。W 取所在层的线宽，间距的测量方式待核对。

## 6. Allegro 规则设置与走线（未完待续）

- [ ] Physical：各层线宽、差分间距、过孔。
- [ ] Spacing：组内、跨组、DQS 和 CLK 与其他信号的间距。
- [ ] Electrical：Static Phase、字节组相对延迟、封装补偿。
- [ ] 实际走线、调长前后对比、DRC 结果。

相关笔记：[OrCAD Capture CIS + Allegro 常用操作](https://niffffty.github.io/post/OrCAD%20Capture%20CIS%20%2B%20Allegro%20-chang-yong-cao-zuo.html)