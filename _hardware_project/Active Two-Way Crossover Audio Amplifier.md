# 有源二分频音频放大电路 · 硬件项目构建

> **Active Two-Way Crossover Audio Amplifier — Hardware Build**
> 个人硬件项目 · 作者：李响 Xiang Li
> 周期：2026-09-23 启动 → 2026-10-08 收尾。实物 + 设计报告 + 仿真 + 调试。

---

## 📄 English Project Description

Active Two-Way Crossover Audio Amplifier — Hardware Build

As a self-driven analog hardware learning project, I designed, learned the related knowledge, simulated, laid out, fabricated, hand-soldered, and debugged a complete two-way active crossover and power-amplifier system on a 100×100 mm two-layer PCB. The system splits an audio input at 2 kHz into a high-pass path (driving an 8 Ω load) and a low-pass path (driving a 4 Ω load), each followed by an LM1875T power amplifier. Active filtering uses NE5532P op-amps implementing a 5th-order Butterworth response (generated with the ADI Filter Wizard) plus two first-order all-pass stages for phase compensation.

Starting with zero hardware experience, I derived every specification from first principles: a 21.9× power gain, 9.5 W worst-case transistor dissipation (versus the 4 W actually delivered to the load), a 79.5 kΩ input impedance, and a sub-1 Hz coupling corner. Circuit simulation (Multisim) met all targets — −3.0 dB at the crossover, 0.18° inter-channel phase error against a ≤10° requirement, and 30 dB/octave stopband roll-off.

On the physical board I encountered a real power-amplifier self-oscillation: roughly 0.76 A quiescent current per channel with no load and a heating heatsink, while the supply voltage stayed stable — ruling out a short. I diagnosed the root cause as parasitic capacitance around the feedback network creating high-frequency positive feedback, and identified lead compensation (a pF-range capacitor across the 20 kΩ feedback resistor) as the fix.

Though dynamic on-board measurements were not completed before the project deadline, I documented the full pipeline and the failure analysis honestly rather than fabricating data — a deliberate choice that made the engineering write-up far more credible. This project became my foundation for pursuing audio analog and mixed-signal IC design.

Some pics(schematic, simulation and pcb):
<img width="2116" height="824" alt="1d259aa4b54c198c37fae50dd5b04e17" src="https://github.com/user-attachments/assets/d87224df-92e9-4d44-aeef-c22065c7b5da" />
<img width="1214" height="862" alt="2a4a7d9fb5aae040160860daf6109347" src="https://github.com/user-attachments/assets/1ab1444b-fd6b-4868-9715-dc8d92e55474" />
<img width="958" height="908" alt="daef1bb12df8e0b4c7dc38d55feaa98e" src="https://github.com/user-attachments/assets/8f853524-14ee-48ce-93ff-6d5e339332da" />

……I know the layout is like a piece of shit.

---

## 📝 Overview

简单说，这个项目是做一块有源二分频音频放大电路板：一路音频进来，分成高音和低音两路，各自先经过滤波、再各自功放，最后分别推 8Ω 和 4Ω 的负载。项目要求预留测试口、不依赖现成模块、用自制 PCB 实现。

对我这种以前连电烙铁都没玩过的人来说，这玩意儿从读题到画板到打样到焊到调，每一步都是新坑。但好处是——它把**模拟电路最核心的一坨东西**都逼着我过了一遍：运放滤波、功放稳定性、热设计、PCB 寄生、接地、调试。这正好是我之后想走的方向（音频模拟 / 混合信号 IC 设计）最该打的底层基础。开搞！！Let's do it!!

项目指标：

- 系统：预处理(AGC) → C 点(VC) → 高通+功放(输出 VA→8Ω/4W，≥2W) / 低通+功放(输出 VB→4Ω/8W，≥4W)
- 输入 100Hz到20kHz，20到200mVpp；AGC 预处理级决定省略，用信号发生器直驱 VC
- 高低通 fc=2kHz(±100Hz)，阻带 ≥24dB/oct，带内波动 ≤3dB
- VA/VB 在 2kHz 相位差 |Δφ| ≤10°(mod 360)
- A/B/C/S 必须预留测试口并标签

---

## 🎯 Learning Goals! | 学习目标

- 学习功放、二阶有源滤波器原理，具体网络作用，学习如何仿真、画图等
- 从 0 用 **Multisim** 把五阶滤波器 + 全通 + 功放仿真跑通，指标全达标
- 用 **立创 EDA 专业版** 画完整原理图 → PCB → 导出 Gerber → **嘉立创打样**
- 搞懂 **LM1875 自激、补偿、热设计、绝缘** 这一整套功放实物坑
- 一份**能经得起复盘追问**的设计报告
- 把"管耗≠负载功率""相位差怎么测""−15V 侧电解极性反直觉"这些反直觉点全吃透

---

## 📖 What have I learned?

### Part 1 · 方案 & 选型 (Scheming & Component Selection)

- **AGC 果断省略**：考虑到 AGC 调试难度与自激风险，决定跳过该预处理级，直接用信号发生器驱动 VC，把精力全砸在滤波 + 功放上。后来复盘确认这是合理的取舍——不是偷懒，是抓主要矛盾。
- **功放选 LM1875T**（对比 TDA2030A：最低稳定增益仅 10×、±15V 下线性更好、内部保护更完善）→ 同相增益做成 **21.9×**。
- **运放选 NE5532P**：双运放 DIP-8，GBW 10MHz，低噪；实装 4 片（8 个运放单元）+ 1 片备用。
- **滤波器选型（这块是我方案的核心论证）**&#8203;：先试四阶（相位差大）、LR-4（级联难调、对精度极敏感），最后用 **ADI Filter Wizard 生成五阶巴特沃斯**（阻带 6n = 30 dB/oct，留 6 dB 余量）+ **两级一阶全通**补偿相位。
  - 五阶在分频点固有相位差约 90°（公式 Δφ = n×90°，n=5 → 450° ≡ 90°）；全通把 2kHz 相位差从 **89.58° 压到 0.18°**。
  - **不用四阶的真正理由**：四阶衰减率 24 dB/oct 恰好踩题目下限、零余量；而**相位差可以补偿、衰减率不足没法补偿**——所以选五阶的根本逻辑是余量，不是相位。（顺便：n=4 是 360°≡0°，n=2 才是 180°，千万别答错。）

### Part 2 · 仿真 (Simulation — Multisim 14.0)

- 五阶 + 全通结果：低通 @2k **−3.02 dB**、高通 **−2.99 dB**、相位差 **0.18°**、阻带 **30 dB/oct**，全达标。
- 踩坑：仿真报"无法收敛"；某节点直流饱和到 13.9V（耦合电容左侧悬空，右侧有电阻给直流通路才正常）；某节点读数飙到 4387V（节点只接电容 → 直流开路，提醒**必须给运放偏置电流留直流通路**）。这些"翻车"后来都成了报告里最真实的一笔。

### Part 3 · PCB 设计 (立创EDA 专业版 → 嘉立创打样)

- 100×100 mm 双层、全直插；线宽 **信号 0.254 / 电源 1.0 / 功放输出 2.0 mm**；顶 + 底双层 GND 铺铜 + 缝合过孔；功放局部星形地（负载地 / Zobel 地 / 小信号地分开汇接）。
- 2 层 / 1.6 mm / FR-4 / 有铅喷锡 / 5 片。
- 踩坑
  - 我画原理图时把运放 8 脚接成负极、LM1875 的 VCC/VEE 接反——AI 当时只核对 BOM/网表没看图，**我自己目检发现并纠正**；从此电源极性必须逐片看图。
  - VC ≡ S（AGC 删掉后输入直通），排针 VC 脚挂 S 标签。
  - 铺铜后 DRC 报 Netlist Error，实为 C10 的 Channel ID 内部号不一致，Apply Changes + 重建敷铜即清零（立创专业版的怪癖）。

### Part 4 · 物料 & 采购 (Sourcing — 和"一键匹配"斗智斗勇)

- 立创"一键匹配"只 62.5% 且交期 10 天：把 1Ω 配成气缸、0.22µF 读成 22µF、关键电阻配成库存 0 的订货件——纯纯的坑。
- **决策：放弃立创元件采购，改全量淘宝 + 实验室元件柜**，立创只打样。介质优先级 **C0G > 涤纶 > X7R（禁用，温漂炸分频点）**&#8203;；电容三位数标注（102 = 1 nF 等）这种小知识也是这时候啃下来的。

### Part 5 · 散热 & 结构 (Thermal & Mechanical — 最容易翻车的地方)

- LM1875 的金属背板内部接 V− = −15V，**必绝缘**（云母片 / 硅胶垫 + 绝缘粒）。
- 选 **60×60×31.7 mm 密齿铝型材**（θSA ≈ 2.5 ℃/W，远低于要求的 ≤7.1）。
- 商家代钻报价 **¥60 → 拒付改自钻**（Ø2.5 钻头 + 样冲 + 自攻，用"穿透法"定孔位，芯片插板不焊直接点）。铝软得像木头，这钱纯属抢。于是我自己做钻孔操作。

### Part 6 · 焊接 & 实测 (Soldering & Measurement)

- 焊接顺序：**电阻 → 小电容 → IC 座 → 电解 → 端子排针 → LM1875 最后**。电解核定：100µF 脚距 2.0 需掰成"八"字再插；**−15V 侧 100µF 正极朝 GND（最易反，因为 −15V 电位比 GND 还低）**&#8203;。
- 实测撞上 **LM1875 自激**（2026-10-07 晚）：限流初设 0.4A，调试中发现太小改 1A；改后电压 14.99V 正常，但**空载电流 0.76A/路、散热片发热**。
- 判断：**不是短路**（电压稳、电阻正常），是功放自激——空载时若 Zobel(1Ω+0.22µF) 没焊好，输出端高阻易振；接真实负载后可能被压住。
- 调试分析 + 建议修复：自激很可能由功放反馈网络周围的**寄生电容**引起（反馈电阻 20k/1k 紧邻功放输出大信号走线，引入高频正反馈）；并建议**在 20k 反馈电阻上并联 pF 级电容做超前补偿**。前级测 S/VC 对地约 100mV 异常（正常 ≤50mV）也提示直流工作点要复查。
- **最终状态**：项目收尾前未继续修复。实物焊接完成、静态 / 短路检查通过、仿真完全达标，但动态测试（幅频 / 相位 / 功率）遇自激未解决，**实测数据空缺**，以"未完成实物测试"结题。项目以仿真数据 + 11 条真实过程记录 + 自激排查思路收尾，**不编数据**。

---

## 💡 Some Problems I Met... | 踩到的坑。。。

### Problem 1: 电源极性接反 (Power Polarity Reversed)
- **What's wrong?**&#8203; 原理图里运放 8 脚接成 −V、LM1875 的 VCC/VEE 接反。
- **Reason:**&#8203; AI 只核对了 BOM 和网表，没逐片看电源走线；我自己也没第一时间目检。
- **Solution:**&#8203; 及时发现并修改。

### Problem 2: 2.8W → 9.5W 管耗翻车 (Power Dissipation Miscalculation)
- **What's wrong?**&#8203; 早期我写成单路管耗 2.8W，远远不够。
- **Reason:**&#8203; 把"负载得到的功率"和"管子发热的功率"搞混了，没用正确公式。
- **Solution:**&#8203; 用 `Pd = 2·Vcc·Vp/(πR) − Vp²/(2R)` 重算，VB(4Ω) 路最重 **9.5W**、VA(8Ω) 路 4.75W。散热片按 9.5W 选，而不是 2.8W。

### Problem 3: 散热片结构三连错 (Heatsink Mechanical Blunders)
- **What's wrong?**&#8203; ① 误以为散热片绝缘后必与 −15V 通；② 以为板上 M3 孔能对上芯片；③ 以为 TO-220 有螺纹能直接拧。
- **Reason:**&#8203; 没实物、纯靠想象画结构图。
- **Solution:**&#8203; 拿到型材图实测（底厚 6.35、齿距 2.8）后全部推翻重画；绝缘后散热片对 −15V 和 GND 都**必须开路**才安全；M3 孔作废、改用穿透法定位自钻；TO-220 是光孔，靠绝缘粒 + 螺丝压。

### Problem 4: 功放自激振荡 (Power-Amp Self-Oscillation — the final boss)
- **What's wrong?**&#8203; 无信号时电流 0.76A/路、散热片发热，电压却稳稳 14.99V。
- **Reason:**&#8203; 非短路，是 LM1875 输出级自激——反馈网络周围寄生电容引入高频正反馈，破坏相位裕度；且前级直流工作点异常（S/VC 对地 ~100mV）。
- **Solution (调试中分析出的方向，我没来得及焊上验证):**&#8203; 在 20k 反馈电阻上并联 pF 级电容做**超前 / 米勒补偿**，有意引入主导极点压住高频自激；并复查前级直流偏置。逻辑自洽：根因（寄生电容）和修法（补偿电容）是同一对因果。

---

## 💡 Learning Insights | 学习心得

### Key Takeaways | 关键收获

- **管耗 ≠ 负载功率**：负载拿 4W，管子自己发 9.5W 热，两回事。这是功放设计第一课。
- **相位差能补偿、衰减率不足没法补偿**：所以选五阶看的是余量，不是相位。
- **自激是功放实物第一杀手**：Zobel 没焊好、反馈寄生电容，都能让板子空载就发热。
- **诚实比完美重要**：没测出的数据，仿真 + 过程记录 + 排查思路弥补。

### Applications & Inspirations to MY Path

我之后想走 **模拟 / 混合信号 IC 设计**。这块板子看着"分立"，其实每一处都是 IC 内部模块的宏观版：

- **运放稳定性 / 补偿**：LM1875 自激 = 相位裕度不足，和 IC 里运放 / LDO / PLL 的稳定性是同一个问题。搞懂"反馈电阻并联补偿电容压自激"，就是搞懂补偿的直觉。
- **连续时间滤波器**：五阶巴特沃斯 + 全通，正是混合信号 IC 里滤波器设计的入门原型。
- **PCB / 版图寄生**：反馈电阻旁边的走线寄生电容就能让功放自激——这让我提前对"版图寄生参数"有了肌肉记忆，以后画 IC 版图不会当它不存在。
- **热 & 功耗**：9.5W 管耗、θSA 选型，是 IC 热仿真 / 功耗预算的缩小版训练。

### Looking Ahead | 未来方向铺垫

| 这次学到的（分立实物） | 之后在 IC 设计里的对应 |
|---|---|
| LM1875 自激 / 补偿 | 运放 / LDO / PLL 相位裕度与补偿 |
| 五阶巴特沃斯 + 全通 | 连续时间有源滤波器设计 |
| PCB 走线寄生电容 | 集成电路版图寄生参数 |
| 9.5W 管耗 / θSA | 芯片级功耗预算与热仿真 |
| NE5532 / LM1875 器件本性 | 晶体管级建模与失配分析 |

现在用**分立板 + 仪器**把模拟直觉跑通，在 **Cadence / 晶体管级** 时会理解得更透。更不用说没准我拿电子设计当副业呢…… Come on man! Keep going!!!

---

## 📊 Summary! | 成果一览

| 维度 | 状态 |
|---|---|
| 仿真（幅频 / 相位 / 阻带） | ✅ 全达标（−3.02 / −2.99 dB，0.18°，30 dB/oct） |
| 原理图 → PCB → 打样 → 焊接 | ✅ 完整走通（零基础第一个硬件作品） |
| 设计报告（含 11 条真实过程 + AI 采纳/否定清单） | ✅ 完成 |
| 静态 / 短路检查 | ✅ 通过 |
| 动态实测（幅频 / 相位 / 功率） | ⚠️ 遇自激未解决，数据空缺 |
| 自激根因定位（寄生电容） | ✅ 定位 + 修复方向明确 |

---

## 📌 What's next? | 下一步计划

- 继续板级硬件小项目！！但不耽误我主线模拟/混合信号IC设计学习！

---

## 📚 CODE Repository | 关键计算

**关键计算：**

```python
import numpy as np

# --- 功放增益 ---
Rf, Rg_par = 20e3, 1e3          # 反馈 20k，反相端落地 1k
Rg_dc = 22e3                    # 22uF 隔直后，直流只看 22k
Av_ac = 1 + Rf / (22e3 * Rg_par / (22e3 + Rg_par))   # 1 + 20k/(22k∥1k)
Av_dc = 1 + Rf / Rg_dc
print(round(Av_ac, 2), round(Av_dc, 2))              # 21.9, 1.91

# --- 设计输入 VC（两路同时达标）---
Vrms_out = 4.0
Vpp_out = Vrms_out * 2 * np.sqrt(2)                  # 11.31 Vpp
Vc_pp = Vpp_out / Av_ac
print(round(Vpp_out, 2), round(Vc_pp, 3))            # 11.31, 0.52

# --- 单路管耗 Pd ---
Vcc, Vp, R = 15, Vrms_out * np.sqrt(2), 4            # VB 路 4Ω 最重
Pd = 2 * Vcc * Vp / (np.pi * R) - Vp**2 / (2 * R)
print(round(Pd, 2))                                  # 9.5 W

# --- 相位差实测换算（示波器读 Δt）---
f = 2000
dt_per_deg = 1.0 / (360 * f) * 1e6                   # µs / 度
print(round(dt_per_deg, 2), round(dt_per_deg * 10, 2))  # 1.39 µs/°, 13.9 µs @10°

```

---

## 🔗 Some Resources | 相关资料
LM1875T 数据手册（TI）：https://www.ti.com/lit/ds/symlink/lm1875.pdf

NE5532P 数据手册（TI）：https://www.ti.com/lit/ds/symlink/ne5532.pdf

ADI Filter Design Wizard（五阶巴特沃斯参数生成）：https://www.analog.com/en/design-center/filter-wizard.html

立创 EDA 专业版：https://pro.lceda.cn/

NI Multisim（仿真）：https://www.ni.com/zh-cn/support/downloads/software-products/download-multisim.html

嘉立创 PCB 打样（JLCPCB）：https://jlcpcb.com/


---
> Uptime:​ ~16 Days (2026-09-23 → 2026-10-08)
> Status:​ Still running……
> Learning Date:​ 2026-09-23 ~ 2026-10-08
> Future Direction:​ 模拟 IC / 混合信号设计
