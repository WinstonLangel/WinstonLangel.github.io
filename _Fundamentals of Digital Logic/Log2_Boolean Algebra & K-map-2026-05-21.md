# Digital Electronics Learning Log #2: Boolean Algebra & K-map — The Art of Simplification

## 📝 Overview | 写在前面的概述

第一篇搞定了数字电路最底层的"语言"——数制、编码、逻辑门。现在进入第二关，也是让我感觉这门课真正开始有**工程师味道**的部分：Boolean algebra（布尔代数）与Karnaugh map（卡诺图，简称K-map）化简。

如果说第一篇是在学字母和单词，这篇就是在学"语法"和"修辞"——同样的逻辑功能，怎么用最少的gate（门）、最少的wire（连线）实现？Boolean algebra theorems给你代数化简的工具，K-map给你图形化简的直觉。两者一左一右，像两把钥匙打开同一扇门。

当然，中间也踩了一脚泥——从不懂K-map上画圈规则，到慢慢领悟"每个圈都是数学定理的几何化身"，这个过程值得记录。

## 🎯 What's Covered | 本专题范围

理论部分（参考Topic 3-4, Topic 5-6讲义）：
- Boolean algebra theorems：从single-variable到multi-variable，从commutative law到DeMorgan's theorem
- 两种universal gate（通用门）：NAND和NOR的"全能性"——为什么它们能搭建一切
- Standard forms：SOP（与或式）与POS（或与式），minterm（最小项）与maxterm（最大项）
- K-map method：二变量、三变量、四变量的图形化简，prime implicant（素蕴含项）和essential prime implicant（本质素蕴含项）
- Don't care state（无关项）：当某些输入组合永远不会出现时，如何利用它们进一步化简

实验部分（Lab02 + Lab03）：
- 验证Boolean algebra theorem的等价性（接续第一篇Lab02的深入理解）
- Lab03：进一步的定理验证和circuit对比

## 📖 Learning Content | 理论学习

### Part 1: Boolean Algebra Theorems — 逻辑的代数规则

Topic 3和4把Boolean algebra（布尔代数）的theorems系统讲了一遍。刚接触时觉得像在做中学代数题，但慢慢发现**每一条theorem都在回答同一个问题：怎么把电路做得更小、更快？**

**Single-variable theorems**是基本运算规则：
- X + 0 = X，X · 1 = X（与0或1的运算）
- X + 1 = 1，X · 0 = 0（"吸收"效应）
- X + X = X，X · X = X（idempotent law，幂等律——在布尔代数里，X+X不等于2X，这很特别）
- X + X' = 1，X · X' = 0（law of complementarity，互补律）

**Multi-variable theorems**开始有"化简感"了：
- **Commutative law（交换律）**：X + Y = Y + X，XY = YX
- **Associative law（结合律）**：(X + Y) + Z = X + (Y + Z)
- **Distributive law（分配律）**：X(Y + Z) = XY + XZ，还有X + YZ = (X + Y)(X + Z)（这个"反分配"刚开始很难记but it is very important！）

**Simplification theorems**是化简的核心武器：
- **Uniting**（合并）：XY + XY' = X —— 两项只有Y和Y'不同，直接消掉
- **Absorption**（吸收）：X + XY = X —— X已经把Y"吸"进去了
- **Elimination**（消除）：X + X'Y = X + Y —— X'在Y面前被X"干掉"
- **Consensus**（一致项）：XY + X'Z + YZ = XY + X'Z —— 中间那个YZ是冗余的！

最后一排theorems看起来像数学游戏，但**它们背后是物理世界节省一个gate、一根wire的真金白银**。

### Part 2: DeMorgan's Theorem — 世界翻转的法则

**DeMorgan's theorem**是整个课程里让我反复琢磨的一条：

- (X + Y)' = X' · Y'
- (XY)' = X' + Y'

推广到n个变量：
- (X₁ + X₂ + ... + Xn)' = X₁' · X₂' · ... · Xn'
- (X₁ · X₂ · ... · Xn)' = X₁' + X₂' + ... + Xn'

理解它的两个层次：

**第一层（代数层面）**：取反号穿过括号时，AND变OR，OR变AND。这只是一个计算规则。

**第二层（电路层面）**：**DeMorgan's theorem告诉你，任何一个circuit都可以用"另一种门"来实现。** 一个AND-OR结构可以变成NAND-NAND结构；一个OR-AND结构可以变成NOR-NOR结构。这就是为什么NAND和NOR被称为universal gate（通用门）——因为通过DeMorgan's theorem，**任何Boolean function都可以只用NAND gate或只用NOR gate实现**。

我自己消化这段内容的时候画了张图帮助理解：

AND using NAND: X·Y = (X NAND Y)' — 一个NAND后面跟一个inverter
OR using NAND: X+Y = (X' · Y')' = X' NAND Y' — 每个input先取反，再NAND
NOT using NAND: X' = X NAND X — 两个input短接就是inverter

**NAND gate本身就是AND+NOT的组合，所以它"天生"具备完整的逻辑表达能力。** NOR同理。这个思路在后面Lab06（全NAND电路设计）里变成了实实在在的schematic。

### Part 3: SOP, POS, and Canonical Forms — 标准化的表达

第一篇已经提到SOP（Sum of Products，与或式）和POS（Product of Sums，或与式），这里深入一下canonical form（标准形式/规范形式）。

**Minterm（最小项）**：一个product term包含所有input variables（每个变量恰好出现一次，以true form或complemented form）。比如三变量函数中，ABC'是minterm，而AB不是（缺少C）。Minterm code：1代表true form，0代表complemented form。所以ABC'的code是110 = m₆。

**Maxterm（最大项）**：一个sum term包含所有input variables（每个变量恰好出现一次）。Maxterm code和minterm code**恰好相反**：0代表true form，1代表complemented form。

**Canonical SOP**（规范与或式）：只由minterm组成的SOP。
**Canonical POS**（规范或与式）：只由maxterm组成的POS。

Minterm list form（最小项列表）：f(A,B,C) = Σm(0,2,3,7)
Maxterm list form（最大项列表）：f(A,B,C) = ΠM(1,4,5,6)

两者是互补的——**Σm和ΠM覆盖了truth table里所有的行，一个负责1，一个负责0**。

关键启发：**只要有了truth table，canonical SOP/POS可以直接"读"出来——找到所有输出为1的行写minterm用OR连起来，就是SOP；找到所有输出为0的行写maxterm用AND连起来，就是POS。** 这意味着truth table → Boolean expression是完全机械化的过程。

### Part 4: K-map — 用眼睛化简

终于到**Karnaugh map**了。这是Topic 6的核心，也是我目前觉得整个数电课里最"工程师"的工具。

**K-map的本质**：把truth table的每一行放到一个二维网格里，排列方式保证**相邻格子对应的输入组合只差一个bit**。这样，两个相邻的1可以"合并"成一个更简单的term（消掉那个不同的bit）。

**为什么是"相邻只差一个bit"？** 因为Gray code！K-map的行和列按Gray code顺序排列：00→01→11→10。这保证了物理相邻 = 逻辑相邻。

**K-map size**：
- 2变量：2×2，简单
- 3变量：2×4，开始需要"柱面思维"（左右边界相邻）
- 4变量：4×4，还要考虑四个角相邻、上下边界相邻

**Grouping规则（SOP化简）**：
1. 圈的大小必须是2的幂：1, 2, 4, 8, 16
2. 圈越大越好（越大消掉的变量越多）
3. 每个1至少被圈一次，可以重复圈（重叠允许）
4. 圈必须是矩形或正方形

**关键概念**：
- **Implicant（蕴含项）**：任何一个圈对应的product term
- **Prime implicant（素蕴含项）**：不能再扩大的圈（最大圈）
- **Essential prime implicant（本质素蕴含项）**：圈里至少有一个1只被这一个圈覆盖

SOP化简的输出：每个essential prime implicant对应一个product term，用OR连起来。
POS化简的输出：反过来圈0，每个圈对应一个sum term，用AND连起来。

**Don't care state**的妙用：truth table里某些input组合永远不会出现（比如BCD码的1010~1111），对应的输出记作X（don't care）。在K-map里，X可以当作0也可以当作1——**哪个选择能让圈更大、更少，就选哪个**。这是一种合法的"投机取巧"。

我第一次看讲义用K-map化简函数时，感觉自己像在用橡皮擦擦掉多余的变量——看着一个4变量的minterm被合并成只剩2个变量甚至1个变量的term，这感觉太爽了。

K-map 实在是太重要了，后面好多具体复杂的工程问题其中一步核心步骤就是通过K-map化简电路，作用**Beyond your imaginations!!** （不过到那时候K-map只是其中一步很简单的但很重要的一步，因为我们有更大的挑战比如**时钟CLK**的引入: more interesting but also more challenging...）

## 🔬 Lab Practice | 实验验证

### Lab02：Boolean Algebra Theorem验证（续接第一篇）

第一篇已经提到Lab02的核心实验——验证 (A + B)(A + B' + C) = (A + B)(A + C)。这里补充一些更深入的理解。

左右两个circuit的对比：
- **左电路（Yleft）**：需要2个OR gate、2个AND gate、1个inverter。B'需要额外一个inverter生成。
- **右电路（Yright）**：需要2个OR gate、1个AND gate。不需要inverter。

**化简节省了什么？** 一个AND gate和一个inverter。在FPGA上，这两个电路占用的logic element（逻辑单元）数量不同，功耗也不同。

**个人感受**：这个实验让我真正意识到"纸上化简" = "物理省料"。之前做代数题觉得"化简就是给老师看的"，但在FPGA上看到两个truth table完全相同的电路、用了不同数量的gate，**我突然意识到每个被省掉的gate都是一块硅片上实实在在的晶体管**。

一起欣赏本人拙作吧。

MY circuit:

<img width="1234" height="700" alt="ef0a9bc8fa88740c666d9df211f43f42" src="https://github.com/user-attachments/assets/f526140c-bd83-4122-bb79-7775ef81d91a" />


### Lab03：深入Boolean Theorem验证

Lab03延续了Lab02的思路，继续验证Boolean algebra theorem在硬件上的等价性。具体的实验内容参考lab report上的truth table和schematic。

核心收获：**同一个truth table，different expressions, same function。** 这给了工程师设计自由度——功能固定，但实现方式可以优化成本、速度、面积。

MY circuit:

<img width="1242" height="656" alt="41c7b33e0a28c845facfc8ba5208c89e" src="https://github.com/user-attachments/assets/58c4096d-f8b5-4cfa-a7d9-ad3ae25e5188" />


## 💡 Some Problems I Met... | 踩到的坑

### Problem 1: K-map画圈老是漏掉边角合并

**What's wrong?** 4变量K-map，四个角的1明显可以圈成一个大小为4的group，但我一开始完全没看出来，每次画圈只圈到相邻的2个或单独圈。结果化简出来的表达式多了一堆冗余的term。

**Reason** **没理解K-map的拓扑结构是"甜甜圈"（torus）——上边界和下边界是相邻的，左边界和右边界也是相邻的，四个角在拓扑上是连在一起的。** 因为行和列的排列是Gray code顺序（00→01→11→10），所以"卷起来"之后最左和最右、最上和最下只差一个bit。我一开始把K-map当成普通表格在看，遗漏了这种"跨边界"的合并可能。

**Solution** 重新理解K-map的Gray code排列本质——**K-map是一个二维的Gray code序列，物理空间被折叠了**。每次化简前先提醒自己：上下邻、左右邻、四角邻。练了几次之后，眼睛会自动扫描边界了。后面遇到5变量K-map（三维堆叠）也是同样的思路。

### Problem 2: Don't care state到底是圈还是不圈？纠结癌犯了

**What's wrong?** 4变量函数有好几个don't care state（标X）。K-map上圈group的时候，这些X到底是当1圈进去还是当0不管？圈多了怕画蛇添足，圈少了又怕漏掉更大的合并。第一次做这种题时反复犹豫，每个X都要纠结半天。

**Reason** **没想清楚don't care的本质——"不会发生"意味着你可以自由选择。** X当1用的唯一目的是**扩大现有group或形成新group**，从而减少最终表达式的term数量和literal数量。如果一个X既不能扩大group也不能减少group数量，那就不圈——圈了反而引入多余的term。判断标准：圈进这个X之后，group大小翻倍了吗（1→2, 2→4, 4→8...）？如果没有，就别圈。

**Solution** 养成习惯：先圈所有essential prime implicant（只看1，不管X），然后再看哪些X能帮忙把其他1圈进更大的group。**X是锦上添花，不是雪中送炭。** 这个原则记住之后，遇到don't care就不再纠结了。

### Problem 3: POS化简老是忘记规则反转

**What's wrong?** SOP的K-map化简练熟了之后，第一次做POS化简直接在K-map上圈1，写出来的是SOP表达式，和预期POS完全不同。

**Reason** **POS化简的操作逻辑和SOP相反。** SOP：圈1 → 每个group里变量不变就写true form、变了就消掉 → 全部OR起来。POS：圈0 → 每个group里变量不变就写**complemented form**（0写true、1写complement）→ 全部AND起来。两个方向容易混淆，因为"写true还是complement"的规则刚好反过来。

**Solution** Remember: **POS 0 ()(); SOP 1 + +** 。Practice makes perfect! 后面实验和考试就没再犯这个错了。

| | SOP（圈1） | POS（圈0） |
|---|---|---|
| 变量值=0 | 写complemented (X') | 写true form (X) |
| 变量值=1 | 写true form (X) | 写complemented (X') |
| 变量在group内变化 | 消掉 | 消掉 |
| 连接方式 | OR | AND |

## 💡 Learning Insights | 学习心得

### Key Takeaways

1. **Boolean algebra theorems不是数学游戏，是成本优化工具。** Absorption（吸收律）告诉你一个redundant gate可以去掉，DeMorgan（德摩根定理）告诉你整个电路可以换成另一种gate类型——每一条theorem都在说同一句话：**"你可以做得更省、更快、更小。"**

2. **K-map是Boolean algebra的几何可视化。** 每一个圈对应一次theorem应用：圈两个相邻1 = XY + XY' = X（Uniting theorem）。**K-map不是替代algebra，而是把它画成了眼睛能看懂的形式。** 理解了这一点，化简就从"硬背规则"变成了"理解本质"。

3. **Canonical form是自动化设计的起点。** Truth table → minterm list → K-map → minimal SOP，这条链完全可以在软件里自动化。**人类工程师的价值在第四步之外——当系统复杂到无法靠直觉画K-map时（比如>6变量，需要Q-M method），需要算法思维。**

4. **Don't care是工程智慧的体现。** "这个状态永远不会出现"这句话就是给优化开的后门。**好的设计者不是解决所有问题，而是识别哪些问题不需要解决。**

5. **SOP和POS两个视角，对应两个优化目标。** SOP是"管好1"，POS是"管好0"。同一个函数，SOP和POS的化简结果可能gate数量不同——哪个更省用哪个。这种灵活性是组合逻辑设计的核心自由度。

---

*Uptime: +1 Day*

*Status: Yep, still running...*

*Log Series: Digital Electronics #2/7 — Boolean Algebra & K-map Simplification*
