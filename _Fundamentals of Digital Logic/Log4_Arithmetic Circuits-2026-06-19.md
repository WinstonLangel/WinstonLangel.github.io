# Digital Electronics Learning Log #4: Arithmetic Circuits — From Half Adder to ALU

## 📝 Overview | 写在前面的概述

前三篇搞定了数字电路的"语言"（数制编码）、"化简艺术"（布尔代数+K-map）和"设计流程"（组合逻辑四步法）。现在进入一个让我特别兴奋的领域——**Arithmetic circuits（算术电路）**。

为什么兴奋？因为这是计算机最核心的运算单元——**ALU（Arithmetic Logic Unit，算术逻辑单元）**的底层原理。你每天用的计算机、手机、甚至手里的计算器，它们做加减乘除的本质，就是这一篇要讲的东西：从最基础的half adder（半加器）开始，到full adder（全加器），再到ripple carry adder（行波进位加法器）和carry look-ahead adder（超前进位加法器），最后用2's complement（补码）把减法也统一进来。**加法器+补码=完整的加减法系统**，这个公式贯穿了整个Topic 9和10。

当然，中间也有不少让人挠头的地方——补码的sign extension（符号扩展）到底什么时候填0什么时候填1？overflow（溢出）怎么检测？两个1-bit full adder怎么级联成2-bit？这些细节在纸上推导时容易想当然，真到了画schematic和写truth table的时候，一个bit的疏忽就全盘皆错。

## 🎯 What's Covered | 本专题范围

理论部分（参考Topic 9, Topic 10讲义）：
- Unsigned binary arithmetic（无符号二进制算术）：addition、subtraction、multiplication、division
- Signed binary numbers（有符号二进制数）：sign-magnitude（原码）、1's complement（反码）、2's complement（补码）
- Half adder（半加器）和Full adder（全加器）的设计与级联
- Ripple carry adder（行波进位加法器）vs Carry look-ahead adder（超前进位加法器）：速度与资源的经典trade-off
- Overflow detection（溢出检测）：什么时候需要检查、什么时候不可能溢出
- 用2's complement统一加法和减法：A - B = A + (-B)

实验部分（Lab07）：
- 设计并实现1-bit full adder的circuit
- 用两个1-bit full adder级联成2-bit full adder
- 在DE1-SoC上验证truth table，用SW[9:8]、SW[7]、SW[1:0]作为输入，LEDR[2:0]作为输出

## 📖 Learning Content | 理论学习

### Part 1: Unsigned Binary Arithmetic — 计算机怎么做加减法

Topic 9开篇讲的是最基本的unsigned binary addition（无符号二进制加法）。规则和十进制加法完全一样，只是逢2进1而不是逢10进1。比如：
```

1011  (11₁₀)

· 0110  ( 6₁₀)
  ──────
  10001 (17₁₀)

```
从右往左逐位相加，进位（carry）传递到下一位。这个过程用电路怎么实现？**Half adder和full adder就是答案。**

**Half adder（半加器）**：能加两个1-bit数，产生sum（和）和carry out（进位输出）。Truth table只有四行：

| A | B | Sum (Σ) | Carry Out (Cout) |
|---|---|---------|------------------|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

观察truth table，**Sum = A ⊕ B，Cout = A · B**。一个XOR gate加一个AND gate就是一个half adder。简单到让人怀疑"这也能叫一个功能模块？"

但half adder有个致命缺陷：**它没有carry in（进位输入），不能接收来自前一级的进位。** 这意味着两个half adder无法直接级联。你需要的是full adder。

**Full adder（全加器）**：在half adder基础上加了carry in（Cin）输入。Truth table变成三输入两输出（8行）：

| A | B | Cin | Cout | Sum |
|---|---|-----|------|-----|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |

Boolean expression：
- **Sum = A ⊕ B ⊕ Cin**（三个输入中1的个数为奇数时Sum=1，这不就是三个数的XOR嘛！一开始想半天，其实很简单，有时候脑子转过来就好了。）
- **Cout = AB + (A ⊕ B)Cin** = AB + ACin + BCin（三个输入中至少两个为1时Cout=1，majority function）

**一个full adder可以用两个half adder加一个OR gate实现：**
1. 第一个half adder：A+B → 中间sum₁ = A⊕B，中间carry₁ = AB
2. 第二个half adder：sum₁ + Cin → 最终Sum = A⊕B⊕Cin，中间carry₂ = (A⊕B)Cin
3. OR gate：carry₁ OR carry₂ → 最终Cout = AB + (A⊕B)Cin

这个级联结构在Topic 10的讲义里画得非常清楚，我照着画了一遍之后豁然开朗。**Full adder本质上就是把"两个bit相加"和"再把进位加进去"这两步串起来，每一步各用一个half adder。**

### Part 2: Ripple Carry vs Carry Look-Ahead — 速度与资源的博弈

有了1-bit full adder，把它们级联起来就是multi-bit adder（多位加法器）。**Ripple carry adder**是最直接的方案：每个full adder的Cout接到下一个full adder的Cin，像波浪一样逐级传递进位。

4-bit ripple carry adder的结构：
```

A3 B3      A2 B2      A1 B1      A0 B0
│  │       │  │       │  │       │  │
┌──┴──┴─┐  ┌──┴──┴─┐  ┌──┴──┴─┐  ┌──┴──┴─┐
│ FA3   │  │ FA2   │  │ FA1   │  │ FA0   │← Cin0
│       │←─│       │←─│       │←─│       │
└──┬──┬─┘  └──┬──┬─┘  └──┬──┬─┘  └──┬──┬─┘
│  │       │  │       │  │       │  │
Cout S3     │  S2      │  S1      │  S0
└──────────┴──────────┘
carry ripple direction →

```

**Ripple carry的问题是延迟。** 每个full adder要等前一级的Cout稳定之后才能计算。讲义里给了一个具体例子：如果每个gate delay是8ns，4-bit adder的worst-case delay是4×8=32ns。扩展到32-bit就是256ns——对于现代CPU的GHz级时钟频率来说太慢了。

于是有了**Carry look-ahead adder（超前进位加法器）**。核心思想：**直接从input bits并行计算出每一位的carry，不需要等前一级的结果。**

定义两个中间信号：
- **Generate（生成）**：Gi = Ai · Bi —— 当前位"自己产生"进位
- **Propagate（传播）**：Pi = Ai ⊕ Bi —— 当前位"传播"来自低位的进位

那么每一级的carry可以写成：
- C1 = G0 + P0·C0
- C2 = G1 + P1·G0 + P1·P0·C0
- C3 = G2 + P2·G1 + P2·P1·G0 + P2·P1·P0·C0
- C4 = G3 + P3·G2 + P3·P2·G1 + P3·P2·P1·G0 + P3·P2·P1·P0·C0

**所有carry同时计算，只需要三级gate delay。** 代价是表达式越来越长、gate越来越多。32-bit look-ahead adder需要非常大的fan-in gate，实际中通常采用分组混合方案（比如4-bit look-ahead组内快速进位，组间用ripple carry）。

**理解了这个trade-off之后，我对"计算机为什么快"有了新的认识：不是魔法，是算法——用更多的硬件资源换更短的延迟。** Ripple carry是"串联"，look-ahead是"并联"，和电路原理课上的串并联一个道理。这门课到处都在讲trade-off，越来越有工程师的味道了。

### Part 3: Signed Numbers & 2's Complement — 负数的优雅表示

Topic 9后半部分进入了signed binary numbers（有符号二进制数）。三种表示法：

**Sign-magnitude（原码）**：最高位是sign bit（0正1负），其余位表示magnitude（绝对值）。比如8-bit：+25 = 00011001，-25 = 10011001。**问题：有两个0（+0=00000000，-0=10000000），而且加法电路不能直接用——符号位要特殊处理。** 听起来就很麻烦。

**1's complement（反码）**：负数通过对正数逐位取反得到。-25 = 11100110（25=00011001取反）。**问题：仍然有两个0（00000000和11111111），而且加法时要处理end-around carry（循环进位）。** 还是麻烦。

**2's complement（补码）**：负数 = 正数取反 + 1。-25 = 11100111（先取反得11100110，再加1）。**这是现代计算机的统一标准！** 原因有三：
1. **只有一个0**：00000000（取反11111111，加1溢出回到00000000）——漂亮！
2. **加法和减法统一**：A - B = A + (-B) = A + (B的2's complement)——不需要单独的减法器！
3. **硬件实现简单**：取反+加1，只需要inverter和adder——和加法器共用硬件。

**Sign extension**是个容易搞错的细节。把8-bit有符号数扩展成16-bit：
- 正数（MSB=0）：左边填0。如00011001 → 00000000 00011001 ✓
- 负数（MSB=1）：左边填1。如11100111 → 11111111 11100111 ✓

**为什么负数要填1？** 因为2's complement的负数的"有效位"左边全是1——从数学上看，-25 = -128 + 103，所以8-bit最高位的1代表-128，扩展后16-bit最高位的1代表-32768，中间需要补1来保持数值不变。这个细节在Lab07里处理multi-bit adder时用上了——两个加数位数不同时要先sign extension再相加。

### Part 4: Overflow Detection — 什么时候结果会出错

n-bit signed number in 2's complement的表示范围是 -2^(n-1) 到 2^(n-1)-1。比如8-bit是-128到+127。如果两个数相加的结果超出这个范围，就发生**overflow（溢出）**。

讲义里给出了判断overflow的简单规则：
1. **两个正数相加得负数** → overflow（比如 75+96=171 >127，结果在8-bit下表现为负数）
2. **两个负数相加得正数** → overflow（比如 -80+(-65)=-145 < -128，结果在8-bit下表现为正数）
3. **一正一负相加** → **永远不会overflow！** 因为结果绝对值不可能超过任一操作数——非常符合直觉

**硬件检测overflow的方法**：检查Cout（最高位进位）和Cn-1（次高位进位）。如果Cout ⊕ Cn-1 = 1，则overflow。本质上就是检查sign bit的进位和最高数据位的进位是否一致——不一致就溢出了。

这个知识在实验里虽然没有专门做一个overflow detection circuit，但理解它让我在看加法器仿真波形时能判断哪些结果是valid的、哪些已经overflow了。**知道"结果可能是错的"比知道"怎么算"更重要。**

## 🔬 Lab Practice | 实验验证

### Lab07：2-bit Full Adder（2位全加器）

**需求：** 设计一个2-bit full adder。输入为X₁X₀和Y₁Y₀两个2-bit数，外加一个Cin0（最低位进位输入）。输出为Cout1（最高位进位）、S₁和S₀（两个和位）。用两个1-bit full adder级联实现——第一个FA处理X₀+Y₀+Cin0，它的Cout接到第二个FA的Cin；第二个FA处理X₁+Y₁+中间进位。

**设计过程：**
1. 先在纸上完成1-bit full adder的truth table（上面Part 1那张表），找到Sum和Cout的Boolean expression。Sum = A⊕B⊕Cin，Cout = AB + (A⊕B)Cin。
2. 把1-bit FA封装成一个module，输入A、B、Cin，输出Sum、Cout。在Quartus里可以用block symbol或者直接画hierarchy。
3. 级联两个FA：FA0处理bit 0，FA1处理bit 1。FA0的Cout → FA1的Cin。
4. 用DE1-SoC上的SW[7]和SW[1:0]作为X₁X₀，SW[9:8]作为Y₁Y₀，SW[某位]作为Cin0。LEDR[2:0]分别显示Cout1、S₁、S₀。

**实验结果：** 填完了Lab07 report上那张巨大的truth table——Cin0、X₁、X₀、Y₁、Y₀五个输入共32种组合，每种都验证了Cout1、S₁、S₀是否符合预期加法结果。**比如X=10(2), Y=11(3), Cin0=0，输出应该是S₁S₀=01(1), Cout1=1，因为2+3=5=101₂，确实Cout1=1, S₁=0, S₀=1。** 全部32行通过验证的那一刻，感觉像是亲手造了一台微型计算器。

MY circuit(come and see this!!! a little scary...):

<img width="1404" height="740" alt="ae409de7515c4835963e3ea1b8faaa78" src="https://github.com/user-attachments/assets/f4b54263-c937-4001-b294-adb5ce5d1162" />


## 💡 Some Problems I Met... | 踩到的坑

### Problem 1: 拿到Lab07讲义直接懵了——5个输入32行truth table，这实验到底要让我干嘛？

**What's wrong?** 打开Lab07讲义，看到一张巨大的truth table：Cin0、X₁、X₀、Y₁、Y₀五个输入，Cout1、S₁、S₀三个输出，32行等着填。旁边还有一句话："用两个1-bit full adder连接成一个2-bit full adder"（当然是用英文写的。。。更难绷了）。我当时盯着这张表看了好几分钟，脑子里一片空白——这张表到底是设计依据还是验证工具？ 更慌的是，看到X₁、X₀、Y₁、Y₀这些下标，一时没反应过来它们和1-bit full adder的A、B、Cin是怎么对应的。手忙脚乱翻开Topic 10讲义想找类似例子，结果讲义上只有1-bit FA的原理和4-bit parallel adder的框图，没有手把手教你怎么从零搭2-bit adder的步骤。那一刻感觉自己像个nerd一样被扔进了一个没有说明书的拼图游戏。

**Reason** 没有养成**先读需求、再定方案**的工程思维习惯。前面的Lab01-Lab06基本都是"验证已知结论"型的实验——truth table已经在pre-lab里给好了，你只需要照着填、照着画circuit、下载验证即可。但Lab07的性质变了：**它给你一个功能需求（做一个能加两个2-bit数的加法器），让你自己决定怎么实现。** truth table不再是给你的"已知条件"，而是你需要自己推导出来的"预期行为"。我没意识到这个性质转变，还像之前一样等着"标准答案"出现。更深层的问题是：我一直在被动地执行实验步骤，没有**主动思考**"这个实验要我做什么东西、这个东西要满足什么需求"。 而真正的工程师拿到一个项目，第一件事永远是搞清楚**requirements**——输入是什么、输出是什么、约束条件是什么。当时真的有点自愧不如。

**Solution** 放下讲义，拿出一张白纸，重新从需求开始梳理：
1. **这个东西要干什么？** 把两个2-bit二进制数（X₁X₀和Y₁Y₀）和一个进位输入（Cin0）加起来，输出一个2-bit和（S₁S₀）和一个进位输出（Cout1）。
2. **输入输出是什么？** 5个input pins，3个output pins。X₁X₀=00~11，Y₁Y₀=00~11，Cin0=0或1。可能的输入组合：4×4×2=32种——这就是那32行truth table的来源。
3. **怎么实现？** 题目已经给了提示：用两个1-bit full adder。第一个FA加X₀、Y₀和Cin0，产生S₀和中间进位；第二个FA加X₁、Y₁和中间进位，产生S₁和Cout1。
4. **怎么验证？** 把32种输入组合对应的预期输出算出来（数学加法，不是电路推导），填进truth table。然后和circuit在DE1-SoC上的实际输出对比。

**想清楚这四步之后，整张truth table的每一列突然都有了意义。** Cin0、X₁、X₀、Y₁、Y₀不是随机排列的字母——它们是两个2-bit数的展开形式。Cout1、S₁、S₀不是三个孤立的LED——它们合起来就是一个3-bit的加法结果（Cout1是最高位）。**32行也不是故意刁难你的体力活，而是2-bit加法器的完整功能规格书（specification）。每一行都是一条test case，少一行就有一个corner case没被验证到。**

这次经历让我建立了一个铁律：任何实验开始前，先在纸上用自然语言写三句话——**输入是什么、输出是什么、这个电路要完成什么功能**。成为一个**电子工程师**，设计电路一切要以**需求**作为最根本的限制条件。需求没搞明白就动手，等于在没有目的地的海上划船——动作再标准也是徒劳。 这个教训在后面的状态机设计（Lab10/11）里被反复验证——凡是先花时间理解需求、画状态图的实验，都顺利通过了；凡是跳过这一步直接画schematic的，全都返工了。

## 💡 Learning Insights | 学习心得

### Key Takeaways

1. **Half adder + Half adder + OR gate = Full adder。** 这个级联结构让我第一次体会到"用简单模块搭建复杂功能"的模块化设计思想。**一个复杂的truth table不需要从头设计——把已有的简单模块拼起来，功能自然就出来了。** 后面做2-bit adder、4-bit adder都是同一思路的递归。

2. **Ripple carry vs Carry look-ahead是硬件世界里"串联vs并联"的经典翻版。** 一个慢但省资源，一个快但费资源。**没有绝对的最优方案，只有针对具体约束的最合适方案。** 这种trade-off思维在后面的状态机设计、存储器层次结构里反复出现。

3. **2's complement是数学之美的工程体现。** 一个简单的"取反加一"，同时解决了零的唯一性、加法和减法的统一、硬件实现的最简化。**好的工程方案往往在数学上也是优雅的——这句话我在2's complement上第一次深刻感受到。**

4. **Truth table验证是"信任但核实"。** Lab07的32行truth table填到眼花，但也正是这种逐行比对让我确信circuit设计完全正确。**在硬件设计里，仿真和实测是信仰的根基——你觉得逻辑对了不算，truth table每一行都对才算。**

5. **加法器是后面所有复杂运算的基石。** 理解了full adder和ripple carry，后面的ALU、乘法器（本质上就是移位+加法）、甚至浮点运算单元，都是在这个基础上加控制逻辑。**把加法器吃透，计算机体系结构的大门就推开了一半。**

---

*Uptime: +1 Day*

*Status: Yep, still running...*

*Log Series: Digital Electronics #4/7 — Arithmetic Circuits*
