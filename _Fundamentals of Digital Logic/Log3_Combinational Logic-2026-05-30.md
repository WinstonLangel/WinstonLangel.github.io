# Digital Electronics Learning Log #3: Combinational Logic in Action — From Problem to Circuit

## 📝 Overview | 写在前面的概述

前两篇把数字电路的"语言"和"化简艺术"搞定了，现在是时候把纸面上的东西扔进现实世界了。这一篇的主题是**Combinational logic design（组合逻辑设计）**，它其实没有新知识点，而是把之前学的Boolean algebra（布尔代数）、K-map（卡诺图）、logic gates（逻辑门）真正串成一条完整的工程设计流水线。

这部分的实验课体验感极强——你不再是简单地验证某个theorem，而是被扔给一个模糊的需求描述（"油箱液位过高要报警"），然后从头到尾自己搞定：需求分析→真值表→化简→画schematic（原理图）→下载到FPGA上，**直到LED亮出你设计的逻辑**。中间还穿插了两个特别有成就感的项目：LED音量表（像音响上的那个跳动条）和全NAND电路重构。每一个实验都是一次小型工程实践，也是这门课从理论走向工程的转折点。

## 🎯 What's Covered | 本专题范围

理论部分（参考Topic 8, Topic 11-13讲义）：
- Combinational logic design methodology（组合逻辑设计方法）：从problem statement到circuit diagram的四步法
- MSI（中规模集成电路）器件概念：Decoder（译码器）、Multiplexer/MUX（多路选择器）、Three-state buffer（三态缓冲器）
- 利用MSI实现逻辑函数：用decoder或MUX替代一大堆门电路
- Hexadecimal to 7-segment display（十六进制到七段数码管）的驱动原理

实验部分（Lab04, Lab05, Lab06, Lab08）：
- **Lab04 – Tank Safety System（油箱安全系统）**：多传感器输入、多LED输出的分级报警
- **Lab05 – LED Volume Bar（LED音量表）**：二进制输入→LED条状显示的bar graph
- **Lab06 – All-NAND Circuit（全NAND电路）**：用DeMorgan's theorem把SOP转成纯NAND结构
- **Lab08 – Hexadecimal to 7-Segment Decoder（十六进制到七段显示译码器）**：让数码管显示0-9和A-F

## 📖 Learning Content | 理论学习

### Part 1: The Design Flow — 从模糊需求到清晰电路

Topic 8给出了一套非常标准的设计流程，被我整理成了**组合逻辑设计四步法**：

1. **Problem description（问题描述）**：明确input variables（输入变量）和output variables（输出变量），搞清楚active level（有效电平）。这一步最容易被跳过，但一个模糊的需求定义后面全错。
2. **Truth table construction（构建真值表）**：把自然语言翻译成逻辑上的1和0。**这是人和电路之间的唯一桥梁。**
3. **Simplification using K-map（卡诺图化简）**：对于多输出电路，每个output单独画K-map，找minimum SOP或POS。
4. **Circuit diagram & verification（电路图绘制与验证）**：画出schematic，下载到FPGA上用switch和LED验证。

**第一次走完这四步是在Lab04的油箱系统。** 当你手里只有一个"传感器输出LOW表示异常"的描述时，那种感觉就像翻译密码——需要把"液位高、压力大、温度高"逐一映射成变量L, P, T，再定义三个灯G, Y, R。稍有不慎，sensor的active LOW就会让整个逻辑翻转，这是后面踩坑的重点。

### Part 2: Modular Design with MSI — 站在巨人肩膀上的搭积木

Topic 11-13进入了**Modular combinational circuit**的世界。你不再从零用AND/OR搭所有东西，而是学会用MSI（Medium Scale Integration，中规模集成电路）器件——它们是已经封装好的"大号"逻辑块。

- **Decoder（译码器）**：n-to-2ⁿ decoder。给一个n-bit的binary code，它在对应output上输出active level。比如3-to-8 decoder，输入101就激活第5个输出。最神的是，**任何一个Boolean function都可以用一个decoder加一个OR gate实现**——decoder负责生成所有minterm，OR gate负责挑出需要的那些。这是用面积换设计简便性的思路。
- **Multiplexer / MUX（多路选择器）**：n-to-1 MUX，通过select inputs（选择输入端）从n路数据中选出一路输出。用MUX实现任意函数比decoder更灵活——把input variables中的一部分接到select lines，剩下的接到data inputs，调整data inputs的值就能覆盖所有逻辑组合。
- **Three-state buffer（三态缓冲器）**：能在输出端实现"切断"（高阻态），允许多个source共享同一条bus而不互相干扰。这是后面Bus system（总线系统）的基础。

这些MSI器件让我第一次体会到**分层设计**的威力。就像写代码时你不会每次都从二进制写起，做硬件也不该每次都从gate level开始搭。选择合适的MSI，本质上是选择了正确的抽象层次。

### Part 3: Hexadecimal to 7-Segment Decoder — 数字与人的界面

Topic 11里专门讲了**74HC47 BCD-to-7-segment decoder/driver**以及它的扩展应用。这是数字电路和物理世界最直观的接口之一——7个LED段排列成数字形状，通过点亮不同段来显示字符。

对于BCD输入（0-9），每个段（a, b, c, d, e, f, g）都对应一个独立的logic function。比如数字"8"是全部7段亮，数字"1"是b和c亮，数字"0"是除了g之外都亮。

但Lab08的要求更进一步——**不是只显示0-9，而是显示完整的十六进制字符集：0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, b, C, d, E, F。** 注意A、C、E、F用大写字母显示，b和d用小写（因为大写B和D会与8和0混淆，这在实际应用中是个经典的显示设计妥协）。这意味着4-bit input从0000到1111全都有对应的显示pattern，没有don't care可用！16个状态对应16个输出pattern，需要为7个段分别设计7个完整的4变量logic function。工作量比纯BCD大了不少，但也更贴近真实工程需求——**在嵌入式系统中，用十六进制显示内存地址或寄存器值是非常常见的需求。**

## 🔬 Lab Practice | 实验验证

### Lab04：Tank Safety System（油箱安全系统）

**需求：** 三个传感器L（液位）、P（压力）、T（温度），任一超阈值就输出logic LOW。安全系统有三个灯（active LOW）：G（OK，无传感器报警）、Y（ALERT1，一个传感器报警）、R（ALERT2，两个或三个传感器报警）。全报警时三个灯一起亮，定义为DANGER状态。

**设计过程复盘：**
1. 先列出output state table（状态表），弄清楚什么情况对应什么灯亮。
2. 转化成truth table。这里踩了一个大坑：**sensor给出LOW表示危险，而LED也是active LOW（LOW点亮）**，两层LOW逻辑经常把人绕晕。后面才感觉到其实没有啥，就是逻辑不同，设计转化一下思维即可。
3. 三个output分别画K-map化简。
4. 在Quartus里画出schematic，连到FPGA的switch和LED。

**实验结果：** 当拨动SW[2:0]来模拟L, P, T的各种组合时，LEDR[2:0]分别对应R, Y, G，严格按照truth table亮灭。**看着那个代表红灯的LED因为"液位超限"亮起来，尽管只是在DE1-Soc开发板上，仍然有种莫名其妙的成就感。**

MY circuit:

<img width="1274" height="916" alt="855018af7b0c3215682007e26a25b58c" src="https://github.com/user-attachments/assets/7357f4fa-7fec-4e20-a9f4-757de21f888a" />


### Lab05：LED Volume Bar（LED音量表）

**需求：** 一个3-bit binary input D2D1D0（取值0-7），控制7个LED（Y7-Y1）构成bar graph（条状显示）。数字越大，亮的LED越多。比如输入000时全灭，输入111时全亮。另外有一个**Mute input（静音输入）**，当Mute=1时，不管输入是多少全部LED灭。所有LED都是active LOW。

**设计要点：**
- 这是一个典型的**thermometer code**生成器。输出Y7-Y1的规律是：从某个位置开始往下全亮。
- 我直接用K-map为Y7到Y1分别化简，但后来发现**可以通过观察规律写出更简洁的Boolean expression**：比如Y1其实就是"输入>=1"的逻辑，Y2是"输入>=2"……用比较器或者级联的逻辑更简单。但当时为了练K-map还是一个个圈了。
- Mute input本质是一个全局enable，处理方式是让所有output在Mute=1时强制为1（active LOW下1=灭）。

**实验结果：** 拨动SW[2:0]选择音量，LED从右往左逐渐点亮，真的像音响上的电平表。Mute一开全灭。这个实验是我学数电以来第一个感觉"好玩"而不是"交作业"的项目。这个Mute就好像后面**State Machine**里的CLRN，这个是active low的，0时即为清零。（顺便提一下，这时候我已经结课了，感觉最好玩的就是State Machine!!）

MY circuit:

<img width="1310" height="894" alt="1d7f375eff831dc00351f1e202a7e67f" src="https://github.com/user-attachments/assets/21610cb4-d2f9-49ab-9602-73e5e50f138e" />


### Lab06：All-NAND Circuit（全NAND电路）

**需求：** 给定一个复杂的AND-OR电路（含5个输入A,B,C,D,E），先写出Boolean expression，再化成SOP，最后用DeMorgan's theorem转换成**只用NAND gate和inverter**实现的电路。

**这实验教给我的是"统一门型"的真实意义。** 在芯片制造中，如果一种mask就能实现所有逻辑，工艺复杂度会大大降低。所以把任意逻辑变成纯NAND（或纯NOR）是实际芯片设计的基础操作。

**设计过程：**
1. 从原理图读出一个复杂的Yandor表达式（括号嵌套很多）。
2. 展开成SOP：需要大量地应用Distributive law和Absorption。
3. 用**双非号法（double complement）**：`Y = (Y')'`。把SOP表达式取双非，然后用DeMorgan将内部一层非号推下去，**把AND-OR结构变成NAND-NAND结构**。
4. 画出新schematic：全是NAND2、NAND3和一个inverter（其实inverter也可以用NAND实现，但实验允许直接用NOT）。

**实验结果：** 用FPGA验证时，Yandor和Ynand两个输出在32种input combination下完全一致（LEDR[0]=LEDR[1]? Yes）。**这证明了DeMorgan's theorem在物理世界确实成立。** 更有趣的是，看RTL viewer里全NAND电路的布线，gate数量确实和AND-OR不一样。

MY circuit:

<img width="1424" height="778" alt="3433745c6f5ea719299b01a9fe14cd09" src="https://github.com/user-attachments/assets/2d3b6a3a-a62f-4c55-9a2e-6c1430285840" />


### Lab08：Hexadecimal to 7-Segment Decoder（十六进制到七段显示译码器）

**需求：** 4-bit binary input A3-A0（取值0000-1111，对应十六进制0-F），驱动7段数码管（a-g），显示完整的十六进制字符集：0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, b, C, d, E, F。所有segments active LOW（LOW点亮）。特别注意：A、C、E、F用大写显示，b和d用小写显示（避免B和8混淆、D和0混淆）。

**设计过程：**
1. 先画出7个K-map（每个segment一个），变量A3A2A1A0。
2. 这次**所有16个输入组合都有定义，没有don't care可用**——因为0-9和A-F覆盖了0000到1111的全部范围。这意味着每个K-map都是完整填充的4变量grid，化简空间比有don't care的纯BCD版本小，需要更仔细地找largest possible grouping。
3. 化简结果：每个segment得到一个minimum SOP或POS。
4. 在Quartus里用logic equation生成circuit，下载到FPGA。用SW[8:7]和SW[1:0]模拟A3-A0。

**实验结果：** 从0到F全部16个字符清晰显示。A、b、C、d、E、F的pattern特别有辨识度——尤其是小写b和d，看着它们在数码管上出现的那一刻，**我真的感觉自己做出了一个十六进制解码器**，和市面上74HC47的功能完全一致。这个实验也是我第一个"从需求到实现没有don't care可以偷懒"的项目，全部16个状态靠自己硬碰硬化简。

MY circuit:

<img width="1310" height="894" alt="1d7f375eff831dc00351f1e202a7e67f" src="https://github.com/user-attachments/assets/acb786e1-74f4-4656-b5f0-981e71a45b16" />

PS: 真给我连力竭了，连了一万根线。。。。

## 💡 Some Problems I Met... | 踩到的坑

### Problem 1: Tank safety system 的active LOW双重否定把我绕成麻花

**What's wrong?** Lab04描述里：传感器正常输出HIGH，超阈值输出LOW；而灯也是LOW才亮（active LOW）。这意味着"传感器异常"和"灯亮"都是LOW，但系统要表达的"OK"、"ALERT"又是抽象的positive概念。当时正好K-map还正在学，啥时候圈0来着？？active low咋办。。。没有融会贯通。

**Reason** 我一直在脑子里试图直接映射"LOW=异常→LOW=亮灯"，这等于让大脑执行逻辑变换。正确的做法是分两层处理：第一层定义内部逻辑信号（1=异常，1=灯亮），第二层在硬件接口处统一取反。强行一步到位很容易出错。

**Solution** 建立"虚逻辑层"习惯：所有设计先用positive logic完成（1=有效，1=亮），直到最后画schematic时，再根据实际的active level加inverter。就像写代码先写pseudo code一样，逻辑部分和物理接口部分解耦。**从此再没掉进过active LOW的坑。**

### Problem 2: Mute input差点把K-map搞爆炸

**What's wrong?** Lab05的多一个Mute输入后，输入从3位变成4位，所有7个output的K-map都变成4变量。如果再考虑每个都要化简，工作量直接翻倍。更麻烦的是，Mute=1时所有output强制为1（灭），这意味着一半的truth table行都固定为1，K-map上一大片1和don't care，画圈画到眼花。

**Reason** Mute其实是一个**global override signal（全局覆写信号）**，它不应该被揉进每个output的K-map里单独处理。但实验要求用K-map找minimum POS，所以必须硬着头皮做。**但实际工程中，Mute这种信号应该作为独立的enable逻辑外挂，而不是塞进每个output的logic cone里。**

**Solution** 老老实实画了7个4变量K-map。但有了这次"痛苦"经验，我以后看到类似"全局控制"信号，脑子里会自动把它剥离成：`output = function(inputs) AND (NOT Mute)`（active LOW下可能是OR Mute）。**这算是被迫学到的工程直觉。**

### Problem 3: 数码管实验做着做着忘了自己要解决什么问题

**What's wrong?** Lab08开始后，我一头扎进7个K-map的画圈和化简中，满脑子都是a段圈哪几个minterm、b段怎么覆盖那些1……画到第三个segment的时候突然愣住：**我现在到底在干嘛？这些表达式化简出来是为了什么？** 手上在操作，但大脑已经完全忘记了设计的最终目的是让数码管显示0-9和A-F。

**Reason** 陷入细节而丢失全局视角。K-map化简是一个机械化的过程，很容易让人进入"自动驾驶"模式——眼睛在grid上扫描group，手在纸上写表达式，但大脑已经不再思考"这个表达式最终要驱动哪一段LED、对应哪个十六进制字符"。**这是工程师最危险的状态：在错误的道路上高效前进。** 我当时就是被7个K-map的工作量淹没了，忘了回头看Topic 11讲义里的truth table——那上面清清楚楚写着0到F每个字符对应a-g哪几段亮，**那才是我要达成的最终目标。**

**Solution** 停下来，重新翻阅Topic 11的讲义。看到truth table上0-9和A-F对应的a-g段亮灭模式——包括A的大写pattern（a,b,c,e,f,g亮）、b的小写pattern（c,d,e,f,g亮）等等——瞬间清醒了。**我现在做的每一个K-map化简、每一个SOP表达式，都是为了在FPGA上复现这个truth table里的亮灯规则。** 这个经历给了我一个重要的习惯：**在每个设计阶段开始前，先在草稿纸顶部用一句话写下"本阶段目标"**。比如Lab08的顶部就写："用gate-level logic实现一个完整的hexadecimal to 7-segment decoder，显示0-9和A-F"。每次画K-map画到眼花时抬头看一眼，确保自己没有偏离航向。**这启发我要有工程师思维——时刻铭记设计初心和工作目的，不是为化简而化简，而是为实现功能而化简。**

## 💡 Learning Insights | 学习心得

### Key Takeaways

1. **组合逻辑设计四步法是把"想法"变成"电路"的唯一可靠路径。** Problem → Truth table → K-map → Schematic，任何一步跳过或马虎，后面的FPGA验证都会给你颜色看。**这像极了软件工程的敏捷开发——小步快跑，步步验证。**

2. **MSI器件是"偷懒"的正当理由。** 能用decoder或MUX解决问题，就不要手搭几十个门。**好的工程师不是重复造轮子，而是在正确的地方使用正确的轮子。** 理解decoder和MUX的内部结构让你在需要时能自造，但大多数时候直接用现成的。

3. **Active level 是数字电路里的"大小写"。** LOW active和HIGH active之间的转换像开关大小写一样频繁。**建立一个中间"虚逻辑层"是我个人最大的收获——它让你始终在正逻辑的舒适区思考，只在最后翻译到硬件。**

4. **十六进制显示是嵌入式系统的日常。** Lab08覆盖完整的0-F字符集，没有don't care可偷懒，全部16个状态靠自己化简。**这比纯BCD更有实战感——在实际的嵌入式调试中，十六进制地址和数据的显示是最基本的需求。**

5. **全NAND/全NOR电路让你触摸到芯片设计的一角。** 当所有gate都统一成一种时，layout会规整很多。Lab06不只是练DeMorgan，**它让我第一次意识到"为什么FPGA的内部单元（LUT）能用单一结构实现任意逻辑"。** 底层是统一的，上层是多样的。

6. **从Lab04到Lab08，我的debug能力发生了质变。** 一开始遇到问题（比如LED不亮），只会盲目改连线。后来学会了先检查input side（传感器逻辑对不对），再查logic equation（化简错没有），最后查output side（active level对不对）。**这种"分而治之"的debug流程，在后来的时序电路、状态机里救了我无数次。**

7. **时刻铭记设计初心。** Lab08的教训太深刻了——**为化简而化简是学生思维，为实现功能而化简才是工程师思维。** 每次埋头进入细节之前，先在纸上写清楚"我现在要解决什么问题、达到什么目标"，这个习惯让后面的所有实验效率翻倍。

---

*Uptime: +1 Day*

*Status: Combinational design pipeline mastered. Ready for the memory element!*

*Log Series: Digital Electronics #3/7 — Combinational Logic in Action*
