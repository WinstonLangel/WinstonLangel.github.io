# A Two-Stage Miller-Compensated Op-Amp: From gm/Id Device Sizing to Verified Specifications

### Laboratory Exercise 1 — A Design Project Log, December 2026

---

*This is the first exercise in which I designed an operational amplifier from a specification sheet rather than reconstructing one from a textbook figure. It comes from a separate laboratory course (an experimental guide from the university press, not the two training textbooks I had been using), so its conventions and device-sizing method are not identical to the switched-capacitor project that preceded it. I wrote this as a project log, not a lab-report template: every device dimension below is transcribed from my own schematic, every calculated number from my own hand derivation, and every measured number from my own simulations. One fact shapes the whole design: the guide works in an SMIC 180 nm process and my workstation runs TSMC 180 nm. The method transfers; the numbers do not. That is why my device widths differ from the guide's, and why I re-swept every curve on my own PDK.*

---

## 0. How to Read This Log

There are two threads. The **design thread** (Sections 2, 4 and 6) records the hand calculation, the device sizes, what I tuned, and what I measured. The **method thread** (Sections 3, 5 and 7) explains why a given simulation is set up the way it is — and, more usefully, which specifications actually entered the design and which were only checked afterwards. Section 8 keeps the questions and misreadings I worked through; in analog design that history is often more instructive than the final schematic.

Two conventions. A value attributed to "the guide" is a *target* or a reference design; a value without qualification is mine. Sizes are reported the way they appear in the Cadence property box: **W is the per-finger width and fingers is the multiplicity**, so total width is W × fingers. The hand calculation and the final schematic differ for M5 and M6: I show both, and the schematic is authoritative. That divergence is not an error — it is the record of the 900 mV and phase-margin tuning.

One habit that proved worth keeping runs through the whole exercise: **whenever a sign or a direction decides the conclusion, write the relation out and check it against the numbers on the plot before interpreting it.** Most of the confusion here came from a bound being read in the wrong direction or a dB offset being taken the wrong way, not from the circuit itself.

One naming note. This amplifier is **single-ended and has no common-mode feedback**. The switched-capacitor amplifier from the foundation project is fully differential and uses a switched-capacitor CMFB loop. Both stabilize a node near 0.9 V, but by completely different mechanisms, and I kept having to remind myself which circuit I was looking at (Section 8.7).

---

## 1. The Vehicle: Why a Two-Stage Op-Amp

### 1.1 The task and where it sits

The exercise asks for a two-stage, Miller-compensated CMOS op-amp meeting a thirteen-line specification table, designed with the **gm/Id method** — the same method the foundation project used for its fully differential amplifier, but applied here to a single-ended topology and a different foundry process. It is the first time I had to go from "here are the numbers" to "here are the transistor sizes" without a textbook table to copy.

### 1.2 The design specifications

The targets from the experiment guide's Table 5.1, read literally from the page:

| Parameter | Requirement |
|---|---|
| Supply voltage | 1.8 V |
| DC gain | > 70 dB |
| Gain–bandwidth product | > 50 MHz |
| Load capacitance | 10 pF |
| Input common-mode voltage | 0.9 V |
| Input voltage range | 0.2 V – 1.2 V |
| Slew rate | > 20 V/µs |
| Output common-mode voltage | 0.9 V |
| Output voltage range | 0.6 V – 1.2 V |
| Power | < 6 mW |
| Power-supply rejection ratio | > 70 dB @ 1 Hz |
| Common-mode rejection ratio | > 70 dB |
| Phase margin | > 60° |

Most entries are **inequalities**, not equalities — gain, GBW, SR, CMRR, PSRR and phase margin are floors; power is a ceiling. This matters because a value around 31 that I encountered for g_m/I_d does not survive as a design target: SR ≥ 20 only sets an upper bound of 31.4 (Section 8.4). Only three of the thirteen rows actually *entered* the sizing calculation; the rest are verification targets checked after the devices were fixed (Section 7).

---

## 2. Theoretical Foundations and the Hand Calculation

### 2.1 Why two stages, and the gain budget

A single common-source stage delivers at most its intrinsic gain, A_v ≈ −g_m r_o. In a 1.8 V, 180 nm process that is not enough to reach 70 dB, so two stages are cascaded:

$$A_v=A_{v1}A_{v2}=(-g_{m1}R_{o1})(-g_{m2}R_{o2})\qquad(2.1)$$

The guide allocates the 70 dB target evenly — **35 dB per stage**. Since 35 dB is 10^(35/20) = 56.2×, and a differential first stage with a current-mirror load gives roughly half the intrinsic gain,

$$A_{v1}\approx\tfrac{1}{2}\,g_m r_o \;\Longrightarrow\; g_m r_o \approx 2\times56.2\approx112\qquad(2.2)$$

The number to look up on the intrinsic-gain curve is therefore about **112**, not 56 — a factor of two that is easy to lose. My sweep gave roughly 177 at L = 0.6 µm, comfortably above 112, which is why 0.6 µm "satisfies the design requirement" in the guide's language. Gain is a floor: more intrinsic gain than needed is margin, not a violation. This was the source of my first doubt — I read "0.6 µm satisfies the requirement" as if a larger gm·ro were a problem (Section 8.1).

### 2.2 The gm/Id method

The reason to use gm/Id at all is that long-channel hand formulas drift badly from SPICE at short channel lengths. Instead of deriving W/L from square-law equations, one pre-simulates the real transistor at fixed V_DS, sweeps V_GS, and stores three normalized curves:

- **g_m/I_d**, the transconductance efficiency. Under the long-channel model g_m/I_d = 2/V_ov. The experimental guide states that **g_m/I_d = 10 gives the best overall performance at 180 nm**, and that is the value I used.
- **I_d/W**, the normalized current, used to convert a required current into a device width.
- **g_m·r_o**, the intrinsic gain, used to pick the channel length L that meets the gain budget of Eq. 2.2.

Three practical points had to be nailed down before the curves made sense:

1. **V_GS is the swept independent variable**, not a value set in the final design. Sweeping it generates the table; the final design fixes I_d and g_m/I_d, and V_GS is whatever the simulator computes. Asking "why sweep V_GS if the simulator solves it" mixes up table generation with design.
2. **V_DS matters, but selectively.** Its first job is to keep the device in saturation — a hard gate. Beyond that it changes r_o and therefore g_m·r_o noticeably, while leaving the g_m/I_d curve comparatively unaffected. Setting V_DS = 0.9 V under a 1.8 V supply keeps the device deep in saturation and close to the node where the amplifier actually sits.
3. **The sweep uses a unit width, here 2 µm, because the normalized curves are essentially W-independent.** Doubling W doubles I_d and g_m together, leaving g_m/I_d and I_d/W unchanged. The final width is recovered from

$$W=\frac{I_d}{(I_d/W)}\qquad(2.3)$$

using I_d/W read at the chosen g_m/I_d and L. The curves must be swept at the intended multiplicity M: M scales I_d/W, and reading the wrong M gives a width off by a factor of M.

### 2.3 The hand calculation, step by step

This is the derivation I wrote out before opening Cadence. It is the **initial** sizing; the two devices changed afterwards are marked in Section 4.3.

**Step 1 — compensation capacitor.** The standard starting point C_C = 0.5·C_L:

$$C_C = 0.5\times10\,\mathrm{pF}=5\,\mathrm{pF}$$

**Step 2 — first-stage transconductance.** From GBW = g_m1/(2π C_C), hitting 50 MHz requires

$$g_{m1}=g_{m2}=2\pi\times50\,\mathrm{MHz}\times5\,\mathrm{pF}=1.57\,\mathrm{mS}$$

I applied a ×1.5 margin, giving **2.34 mS**. With g_m/I_d = 10, the branch current is

$$I_d=\frac{g_m}{g_m/I_d}=\frac{2.34\,\mathrm{mS}}{10}=234\,\mathrm{\mu A}$$

**Step 3 — second-stage transconductance from phase margin.** Writing the non-dominant pole as f_nd and approximating the phase margin as arctan(f_nd/GBW), the condition PM > 60° needs f_nd > 2·GBW; I chose the safer f_nd = 3·GBW. With f_nd = g_m5/(2π C_L):

$$g_{m5}=2\pi\times(3\times50\,\mathrm{MHz})\times10\,\mathrm{pF}=9.42\,\mathrm{mS}$$

Applying the same ×1.5 margin gives **g_m5 = 14.13 mS**, and therefore I_D5 = 14.13 mS / 10 = **1.413 mA**.

**Step 4 — channel length.** From the g_m·r_o curve, L = 0.6 µm clears the intrinsic-gain requirement of Eq. 2.2. The hand note records that L was chosen by evaluating g_m/I_d and g_m·r_o together, not from g_m/I_d alone.

**Step 5 — read the normalized currents from my PDK curves** at L = 0.6 µm, g_m/I_d = 10:

| Device type | (I_d/W) read from curve |
|---|---|
| PMOS | 1.61 µA/µm |
| NMOS | 9.41 µA/µm |

**Step 6 — convert each current to a width** with Eq. 2.3:

| Device | Role | Current | Calculation | Initial W |
|---|---|---|---|---|
| M1, M2 | PMOS input pair | 234 µA each | 234/1.61 = 145.4 µm | 72.6 µm × 2 fingers |
| M3, M4 | NMOS mirror load | 234 µA | 234/9.41 = 24.9 µm | 24.9 µm × 1 finger |
| M7 | PMOS tail | 468 µA (= 2×234) | 468/1.61 = 290 µm | 72.6 µm × 4 fingers |
| M5 | NMOS second-stage amp | 1.413 mA | 1.413 m/9.41 = 150.2 µm | 75.1 µm × 2 fingers |
| M6 | PMOS second-stage load | 1.413 mA | 1.413 m/1.61 = 877.6 µm | 43.9 µm × 20 fingers |

M0 is the diode-connected reference of the same mirror as M7, biased by a 468 µA reference current source. The hand note closes with the summary "L = 0.6 µm, multiplier = 1, g_m/I_d = 10," grouping M1/M2 and M3/M4 as the first stage and M5/M6 as the second.

### 2.4 Why my device sizes differ from the guide's

The guide's example uses an SMIC 180 nm process; my workstation uses TSMC 180 nm. Two foundries' 180 nm nodes have different threshold voltages, mobilities, oxide thicknesses and leakage, so there is no reason their (I_d/W) or g_m·r_o curves should coincide. The values 1.61 and 9.41 µA/µm above came from **my** PDK sweep, not from the book; the book's example devices therefore have different widths. What must agree is the **specification**, not the curve. The gm/Id method is deliberately process-portable: re-sweep on your own PDK, then design to the same g_m/I_d, the same gain budget, and the same GBW. The guide's g_m/I_d = 10 optimum at 180 nm is a heuristic that transfers; the absolute dimensions do not.

### 2.5 Miller compensation and the second-stage transconductance

Placing C_C between the first-stage output and VOUT splits the two poles: the dominant pole is pushed down by the gain of the second stage, and the second pole moves toward

$$\omega_{p2}\approx\frac{g_{m2}}{C_L}\qquad(2.5)$$

which is exactly where the phase-margin requirement enters: a larger g_m2 pushes the second pole higher, away from the GBW crossing, raising the phase margin. This is the analytical reason why, when the phase margin came out short, the remedy was to **increase the second-stage transconductance** rather than to touch the first stage.

### 2.6 Slew rate — and why it is not a sizing input

For a Miller-compensated two-stage amplifier the slew rate is set by the current available to charge C_C:

$$\mathrm{SR}=\frac{I_{\text{tail}}}{C_C}=\frac{4\pi\cdot\mathrm{GBW}}{(g_m/I_d)}\qquad(2.6)$$

A trap worth naming: SR ≥ 20 is a **floor**, so Eq. 2.6 implies g_m/I_d **≤ 31.4 is an upper bound**, not a target to design for. Inverting the inequality as if it were an equality and then choosing g_m/I_d near 31 would be the wrong direction; g_m/I_d = 10 already gives roughly three times the required slew rate. SR is a post-hoc verification item here (Section 8.4).

---

## 3. Circuit Architecture

### 3.1 First stage

The first stage is a PMOS input differential pair, M1/M2 (VIN on M2, VIP on M1), both 72.6 µm × 2 fingers, loaded by an NMOS current mirror M3/M4, both 24.9 µm × 1 finger. The tail current source is M7, 72.6 µm × 4 fingers, whose gate is driven from the diode-connected reference M0 (also 72.6 µm × 4 fingers) and a 468 µA reference current source to AGND. All first-stage devices use L = 600 nm. The first-stage output — the drain of M1 and M4 — sat at **627.345 mV**, which is also the gate of the second-stage input device. Because it is a differential pair with a single-ended output, its effective gain is about half the intrinsic gain, which is the factor of two in Eq. 2.2.

### 3.2 Second stage

The second stage is a single NMOS common-source amplifier M5 driving a PMOS current-source load M6:

- M5 (nmos2v, "nch"): drain VOUT, gate at 627.345 mV (first-stage output), source AGND.
- M6 (pmos2v, "pch"): source AVDD, gate at 1.1846 V (mirror bias), drain VOUT.
- C0 is the Miller capacitor from the first-stage output to VOUT, with C = C_C.
- C1 is the load capacitor, C = C_L.

Both M5 and M6 use L = 600 nm. Their widths changed during tuning and are given in Section 4.3. The output quiescent point is where the M5 pull-down current and the M6 pull-up current are equal; that equality — not a feedback loop — places VOUT near 0.9 V in this single-ended circuit.

### 3.3 No CMFB — and why that matters

This amplifier has **one output and no common-mode feedback**. The foundation project's amplifier had two outputs and a switched-capacitor CMFB loop that actively held (VOP+VON)/2 at 0.9 V. Here, 0.9 V comes only from a static current balance at a single node. In a DC analysis of the earlier circuit the SC CMFB did not even operate (it needs clock phases), so its 0.9 V was static too; the two circuits agree numerically but not mechanically. Mixing them up cost me a long detour (Section 8.7).

---

## 4. Device Sizing, Final Dimensions, and Quiescent-Point Setting

### 4.1 All final device dimensions

These are transcribed from the final schematic property boxes.

| Device | Model | W (per finger) | L | Fingers | m | Role |
|---|---|---|---|---|---|---|
| M0 | pmos2v "pch" | 72.6 µm | 600 nm | 4 | 1 | diode-connected bias reference |
| M1 | pmos2v "pch" | 72.6 µm | 600 nm | 2 | 1 | PMOS input pair, VIP |
| M2 | pmos2v "pch" | 72.6 µm | 600 nm | 2 | 1 | PMOS input pair, VIN |
| M3 | nmos2v "nch" | 24.9 µm | 600 nm | 1 | 1 | NMOS mirror load |
| M4 | nmos2v "nch" | 24.9 µm | 600 nm | 1 | 1 | NMOS mirror output |
| M5 | nmos2v "nch" | 75.1 µm | 600 nm | 3 | 1 | second-stage common-source amp |
| M6 | pmos2v "pch" | 41.98 µm | 600 nm | 30 | 1 | second-stage current-source load |
| M7 | pmos2v "pch" | 72.6 µm | 600 nm | 4 | 1 | first-stage tail current source |
| I8 | idc | — | — | — | — | 468 µA reference current |
| C0 | cap | — | — | — | — | C = C_C = 5 pF, Miller |
| C1 | cap | — | — | — | — | C = C_L = 10 pF |

### 4.2 Initial versus final M5 and M6

The hand calculation in Section 2.3 selected M5 = 75.1 µm × 2 fingers and M6 = 43.9 µm × 20 fingers. The final schematic shows M5 = 75.1 µm × **3** fingers and M6 = **41.98** µm × **30** fingers. Both were changed for two reasons I remember explicitly:

1. **Output static common-mode at 900 mV** — M6's width sets its current and therefore the M6/M5 current ratio, which places the output DC level.
2. **Insufficient phase margin** — enlarging the second-stage transconductance pushes the non-dominant pole out and recovers phase margin; M6 must be enlarged in step so the current ratio, and hence the 900 mV point, does not move.

The M5 finger count went from 2 to 3, a factor of 1.5, while M6 was redrawn at 41.98 µm × 30 fingers. The final schematic values in Section 4.1 are authoritative; the hand-derived values remain as the record of where the design started.

### 4.3 Setting the output to 900 mV with M6

Before tuning, the DC operating point gave VOUT = **1.25281 V**, well above the 1.8 V midpoint. After adjusting M6, VOUT reached **901.068 mV**. The two operating points side by side show what changed:

| Device | Before | After | Changed? |
|---|---|---|---|
| VOUT | 1.25281 V | 901.068 mV | yes |
| M6 V_GS | −615.404 mV | −615.404 mV | **no** |
| M5 V_GS | 627.345 mV | 627.345 mV | **no** |
| M6 I_D | −1.40642 mA | −1.38251 mA | yes |
| M5 I_D | 1.40656 mA | 1.3826 mA | yes |

Because V_GS on both devices was identical, what I changed was **M6's width**, not its gate bias. The 0.9 V target is the midpoint of a 1.8 V supply, giving the largest symmetric output swing (in practice about 0.16–1.64 V once each device's V_DS,sat headroom is subtracted). Both devices ended deeply saturated — M6 with |V_DS| = 898.9 mV against |V_DS,sat| = 160.3 mV, M5 with V_DS = 901.1 mV against V_DS,sat = 164.2 mV — and their currents matched to 0.09 µA.

I worried that "randomly tuning" devices to sit saturated at 900 mV might destroy the gain that gm/Id had set. It does not, and the reason is precise: M5 is the amplifying device and M6 is the load. Changing M6's W changes its current and r_o, hence A_v2 = g_m5(r_o5 ∥ r_o6) through r_o6 only — a small effect (I_D6 moved 1.7%). M5's g_m, which sets GBW and the second pole, was untouched. gm/Id fixes the amplifying devices; the output common-mode is fixed separately by the current-source ratio.

### 4.4 Raising the phase margin with M5 and M6

The first AC pass gave a phase margin below 60°. The guide's prescription is to increase the second-stage transconductance and enlarge the current-source load in step so the output DC point does not move. Scaling both devices gave:

| Quantity | Before | After |
|---|---|---|
| Low-frequency gain | 75.5562 dB | 75.5562 dB |
| GBW | 68.0737 MHz | 68.8413 MHz |
| Phase at GBW | −122.718° | −115.349° |
| Phase margin | ≈ 57.3° (fail) | ≈ 64.6° (pass) |
| VOUT (DC) | 901.059 mV | 901.059 mV |
| M5 / M6 current | ~1.38 mA / −1.38 mA | ~2.07 mA / −2.07 mA |

The result matches the mechanism of Section 2.5: a larger g_m2 pushed the second pole out and recovered about 7° of phase margin, while scaling M6 kept the current ratio — and therefore VOUT — unchanged to the millivolt. Total supply current stayed under 3 mA, i.e. power under 5.4 mW, against the 6 mW ceiling. The guide's own example moved its phase margin from 54.9° to 61° by this step. I asked whether 901.059 mV instead of an exact 900 mV was acceptable; a 1 mV offset is 0.1%, far below the model and solver tolerance of a DC operating point, and the guide itself says only "keep near 0.9 V." It is fine.

---

## 5. Simulation Methodology in Detail

### 5.1 One source, several analysis fields

Most of my confusion about testbench setup came from not separating a source's fields by analysis type. A single source serves every analysis at once, because its fields are read by different solvers:

- **DC voltage** is read only by DC operating-point and DC-sweep analyses. It sets the static bias and common-mode.
- **AC magnitude and AC phase** are read only by AC small-signal analysis. They are a *mathematical normalization*, not a real time-domain voltage.
- **Amplitude / Frequency / Delay** (a sinusoidal source) or **Voltage1 / Voltage2 / Period / Rise / Fall** (a pulse source) are read only by transient analysis.

When I asked why a DC source would carry an AC magnitude, the answer is that it is one object serving two analyses; the fields do not interfere. A vdc with DC voltage = 900 mV and AC magnitude = 500 mV means "900 mV for the operating point, 500 mV of small-signal excitation for AC."

### 5.2 DC + AC: gain, GBW, and phase margin

The gain testbench ties both inputs to 0.9 V DC (differential input zero, amplifier at its intended common-mode), applies a small AC excitation, runs a DC operating point followed by AC, and plots dB20 of the output and its phase. The operating point must be solved first because small-signal parameters depend on it.

The **AC magnitude** deserves its own paragraph, because whether you plot V_out directly depends on the excitation you chose. With a linear amplifier, V_out = A·V_in, so

$$20\log_{10}|V_{out}|=20\log_{10}|A|+20\log_{10}|V_{in}|\qquad(5.1)$$

- AC magnitude = 1 V → 20log10(1) = 0 dB → plotting dB20(V_out) gives the gain directly.
- AC magnitude = 500 mV → 20log10(0.5) = **−6.02 dB** → plotting dB20(V_out) reads **6.02 dB below the true gain**, not above it. The correct expression is dB20(V_out/V_in).

Numerically with A = 100: at 1 V input the plot reads 40.000 dB (the true gain); at 0.5 V it reads 33.979 dB, i.e. 6.021 dB *lower*. So my 75.5562 dB is a true gain of about **81.58 dB if taken with 500 mV**, or **75.56 dB if taken with 1 V**. Either way it clears 70 dB; the worry that a 500 mV reading meant the amplifier failed was unfounded. Frequency sweep setup must also be checked first: an early "flat gain" plot of mine was not a missing AC excitation but a frequency range entered as 10 Hz where I intended 1 GHz.

### 5.3 Input common-mode range

The guide measures ICMR by closing the amplifier in **unity-gain negative feedback** and sweeping the input common-mode voltage, then watching the *tracking error*. I set vcm = 900 mV, C_C = 5 pF, C_L = 10 pF; ran a DC sweep of vcm from 0 to 1.8 V in 0.1 V steps; and plotted

$$V_{OUT}-V_{IN}=VS("/VOUT")-VS("/net2")\qquad(5.2)$$

where net 2 is the feedback node tied to the inverting input. Watching the error rather than V_OUT itself is the point: in unity feedback V_OUT ≈ V_IN ≈ V_CM, so the error is approximately V_CM/A_loop. Where the open-loop gain is large the error is microvolts; where the amplifier leaves its linear range the gain collapses and the error jumps to millivolts. My result was 853.834 µV at vcm = 0.2 V and 665.235 µV at 1.2 V, with microvolt-level error across the middle — matching the guide's statement that the amplifier is linear over 0.2–1.2 V. At the low end the NMOS second stage runs out of V_DS,sat headroom and cannot pull the output lower; at the high end the PMOS input pair loses V_SG and the tail source loses saturation margin.

### 5.4 Common-mode rejection ratio

CMRR is measured by an **indirect method**: unity negative feedback, with a common-mode AC signal of magnitude 1 applied *in phase* to both inputs. Under unity feedback, V_+ = V_cm and V_− = V_cm + V_out, so the differential input is v_d = −V_out. Then

$$V_{out}=A_d v_d + A_{cm}V_{cm}=-A_dV_{out}+A_{cm}V_{cm}\;\Longrightarrow\;\frac{V_{out}}{V_{cm}}=\frac{A_{cm}}{1+A_d}\approx\frac{1}{\mathrm{CMRR}}\qquad(5.3)$$

so the plotted dB value is *negative* and CMRR is its magnitude. The guide reads −76.9424 dB (CMRR 76.94 dB); my circuit read −71.9659 dB, i.e. **CMRR ≈ 71.97 dB**, clearing 70 dB with roughly 2 dB of margin. The curve rises at high frequency (above about 1 MHz) not because CMRR truly improves but because A_d falls, so 1 + A_d is no longer ≈ A_d and the indirect method loses validity. My value differs from the guide's because I used my own sized amplifier in a different PDK with M5/M6 scaled, and the guide used a different reference op-amp with different matching and bias; I did not attribute the 5 dB gap beyond that, since it is not determined by a single device's g_m/I_d.

### 5.5 Slew rate

Slew rate is measured in **unity negative feedback** under a large input step, with a transient analysis. My pulse source had Voltage1 = 100 mV, Voltage2 = 1.2 V, Period = 2 µs, Rise/Fall = 1 ns, and the transient ran 0–5 µs in conservative mode; I measured the second cycle to avoid the startup transient. (The guide's prose says the pulse low level is 0.2 V, but its own source property box shows 100 mV — a small text-versus-figure inconsistency that does not affect the method.) Three choices matter:

- **Unity feedback** keeps the amplifier in its linear closed-loop region; in open loop a large step would drive it to a rail and no slew rate would be observable.
- **A fast input edge (1 ns)**&#8203; relative to the output's slew time (tens of nanoseconds) ensures the measured slope reflects the amplifier's own current limit, not the input waveform's slope.
- During slewing a constant current charges C_C, so the output is a straight ramp whose slope is SR = I/C_C.

I measured a rising slew rate of about **72.4 V/µs** and a falling slew rate of about **99.98 V/µs**, both far above the 20 V/µs target and both close to the guide's 68.1 and 101.3 V/µs. The slight excess on the rising edge is consistent with the larger M5/M6 currents after scaling.

### 5.6 Power

Power was computed by summing the supply currents of the three branches and multiplying by 1.8 V. After the M5/M6 scaling the total was under 3 mA, giving under 5.4 mW against the 6 mW ceiling. The margin was deliberately left there — the guide notes it had about 4.32 mW before the PM-fixing step — because the transconductance increase needed for phase margin costs current.

---

## 6. Results and Their Interpretation

### 6.1 DC operating point

After tuning: first-stage output 627.345 mV, second-stage output 901.059 mV, bias gate 1.1846 V, all devices in saturation, M5 and M6 currents matched within 0.09 µA before and within about 4 µA after scaling.

### 6.2 AC performance

After scaling: low-frequency gain 75.5562 dB as plotted, GBW 68.8413 MHz, phase at GBW −115.349° giving a phase margin of about 64.6°. With the AC-magnitude correction of Section 5.2, the true low-frequency gain is either 75.56 dB (1 V excitation) or about 81.58 dB (500 mV excitation). All four headline AC figures exceed their targets.

### 6.3 ICMR, CMRR, and slew rate

- ICMR: linear over 0.2–1.2 V with sub-millivolt tracking error, meeting the specified input range.
- CMRR: 71.97 dB, passing 70 dB with about 2 dB margin.
- Slew rate: 72.4 V/µs rising, 99.98 V/µs falling, versus a 20 V/µs requirement.

### 6.4 Specification summary

| Specification | Target | Measured | Status |
|---|---|---|---|
| DC gain | > 70 dB | 75.56 dB (or 81.58 dB, see §5.2) | Pass |
| GBW | > 50 MHz | 68.84 MHz | Pass |
| Phase margin | > 60° | ≈ 64.6° | Pass |
| Power | < 6 mW | < 5.4 mW | Pass |
| Input common-mode range | 0.2 – 1.2 V | 0.2 – 1.2 V linear | Pass |
| CMRR | > 70 dB | 71.97 dB | Pass (thin margin) |
| Slew rate | > 20 V/µs | 72.4 / 99.98 V/µs | Pass |
| PSRR | > 70 dB @ 1 Hz | not yet measured | Open |
| Output swing | 0.6 – 1.2 V | inferred from headroom, not swept | Open |

I list the last two as open rather than quietly marking them done. PSRR needs its own simulation; output swing was inferred from the saturation headroom of M5 and M6 rather than measured with a sweep.

---

## 7. What the gm/Id Method Did — and Did Not — Decide

The sizing step consumed exactly three specifications:

1. **Gain** → per-stage gain → intrinsic-gain target → channel length L.
2. **GBW** → first-stage g_m → with g_m/I_d = 10, the first-stage I_d → I_d/W → device width.
3. **Phase margin** → second-stage g_m lower bound and C_C, realized through the M5/M6 tuning step.

Everything else was handled by the guide's **iterate-and-verify** loop: fix the main dimensions from gain/GBW/PM, set the output quiescent point, then simulate ICMR, CMRR, SR, PSRR, power and swing one at a time and adjust locally if a target fails. My own observation, that "at the time we only used gain, GBW and phase margin and did not even seriously consider power," is correct. SR in particular is *not* a gm/Id sizing input here, even though an algebraic inversion of Eq. 2.6 might make it look like one.

CMRR sits slightly apart: it cannot be predicted from a single device's g_m/I_d, but it is not unrelated either. With CMRR = A_d/A_cm, the differential gain A_d is fixed by the gm/Id and L choices that already met the gain target, while the common-mode gain A_cm is governed mostly by the tail current source's r_o, current-mirror matching and symmetry — properties of the *structure* and of matching, not of one transistor's operating point. A conventional topology lands in the 60–100 dB range and 70 dB is normally reachable, but it is never automatic; it takes the final simulation to confirm, which is why my 71.97 dB result is a verification, not a prediction.

---

## 8. Questions I Raised, Misreadings I Corrected, and What Was Worth Keeping

This section is my own learning record — the points where I stopped, doubted something, or got it wrong and then set it right. These are the parts worth carrying into the next design.

1. **Doubt: "0.6 µm satisfies the requirement" — but isn't each stage supposed to give 35 dB?**&#8203; I read these as contradictory until I separated the two quantities. 70 dB split over two stages is 35 dB each = 56.2×; because the differential stage with a mirror load gives about half the intrinsic gain, what I need on the g_m·r_o curve is ≈112, and 0.6 µm delivered about 177. The gain spec is a floor, so a device with more intrinsic gain than needed is margin, not a violation.

2. **Doubt: why sweep V_GS if the simulator solves it anyway?**&#8203; It took me a while to see that the sweep and the design are two different phases. Sweeping V_GS is how I *generate* the look-up table; the final design never sets V_GS — it fixes g_m/I_d and I_d and reads the width from I_d/W. Once separated, the sweep stopped looking redundant.

3. **Doubt: what role does V_DS actually play here?**&#8203; I could accept that V_DS = 0.9 V keeps the device in saturation, but not why that specific value. The answer has three layers: saturation is a hard gate; V_DS barely moves the g_m/I_d curve; but it strongly affects r_o and therefore g_m·r_o. That last point is why the sweep V_DS should sit near the drain voltage the device will really see (0.9 V under a 1.8 V supply), not some arbitrary value.

4. **Correction I insisted on: g_m/I_d is 10, not 31.** Early on I questioned a value of 31 that did not match anything in my books. I checked the digital-course textbook, which states plainly that g_m/I_d = 10 gives the best overall performance at 180 nm, and held to that. Working it out confirmed the instinct: SR ≥ 20 is a lower bound, so SR = 4π·GBW/(g_m/I_d) only gives g_m/I_d ≤ 31.4 as an *upper* limit; 10 sits comfortably below it.

5. **Doubt: the guide uses SMIC 180 nm and I use TSMC 180 nm — the swept curves look completely different. Is that all right, or is "just meeting the spec" enough?**&#8203; This genuinely worried me. The resolution is that two foundries' 180 nm nodes have different V_TH, mobility, oxide and leakage, so their normalized curves should not coincide. What the method promises is portability of *approach* and of *specification*, not of absolute dimensions. I re-swept every curve on my own PDK and designed to the same g_m/I_d and gain budget; that is why my widths differ from the guide's, and it is correct.

6. **Worry: if I tune M6 (and later M5/M6) until everything is saturated and VOUT = 900 mV, does that destroy the gain the gm/Id step just set?**&#8203; This bothered me enough to ask directly. It does not, because M6 is the current-source load and M5 is the amplifying device. Changing M6's width moves its current and r_o, so A_v2 changes only slightly through r_o6, while M5's g_m — which sets GBW and the second pole — is untouched. gm/Id fixes the amplifying devices; the 900 mV output point is set separately by the current-source ratio.

7. **Misreading: "isn't CMFB what holds the output at 900 mV? Why isn't it working?"**&#8203; I was mixing up two different circuits. This lab amplifier is single-ended and has no CMFB at all — its 0.9 V is a static current balance. The differential amplifier from the foundation project does have a switched-capacitor CMFB, but it regulates the *average* of two outputs, and it does not operate in a DC analysis. Naming the two circuits separately dissolved the contradiction.

8. **Doubt: 901.059 mV is not exactly 900 mV — is that acceptable?**&#8203; Yes: a 1 mV offset is 0.1%, far below the mV-level tolerance of a DC operating-point solve, and the guide itself says "keep near 0.9 V," not 900.000 mV. I nearly treated a rounded target as an exact one.

9. **Correction I made myself: the flat gain plot was a typo in my sweep setup, not a missing excitation.** I first entered the frequency range with 1 G written as 10 Hz, which produced a nearly flat curve. Checking the horizontal axis found it immediately. Habit worth keeping: read the sweep setup before blaming the stimulus.

10. **Doubt: I measured gain with a 500 mV AC magnitude and plotted V_out directly, as the guide does — was that wrong, and did my gain fail the spec?**&#8203; Writing out V_out = A·V_in settled it. At 500 mV the plot reads 6.02 dB *below* the true gain (20log10 0.5 = −6.02 dB), so my 75.5562 dB corresponds to at least 75.56 dB — comfortably above 70 dB. The guide can plot V_out directly because it uses a 1 V excitation. Plot dB20(V_out/V_in) and the reading is right for any excitation.

11. **Insight I arrive at myself: CMRR could not have been predicted while I was choosing widths with gm/Id.** Looking back, only gain, GBW and phase margin entered the sizing; power was not a serious consideration either. SR, power, ICMR, output swing, CMRR and PSRR were all confirmed afterwards, one simulation at a time. CMRR = A_d/A_cm: the sizing fixes A_d through g_m/I_d and L, while A_cm depends on tail-source r_o, mirror matching and symmetry — structure and matching, not one device's size. So my 71.97 dB is a verification, not something the sizing guaranteed.

12. **Refinement: two distinct operations on the second stage.** Setting VOUT to 900 mV by changing M6's width, and raising the phase margin by scaling M5/M6 together, are separate deliberate steps. The first sets the M6/M5 current ratio; the second raises g_m2 while preserving that ratio. Once I saw them as two layers, "tuning" stopped looking arbitrary.

---

## 9. Closing Reflection

By the end of this exercise I had gone from a thirteen-row specification table to a sized, compensated and verified two-stage op-amp: gain and GBW from the gm/Id curves, the output quiescent point set by a current-source ratio, phase margin recovered by scaling the second stage, and ICMR, CMRR and slew rate each checked with the testbench the specification actually calls for. The most transferable result was not the circuit but a clearer boundary around the method: gm/Id buys you the gain, bandwidth and phase-margin starting point, and everything else is earned by verification. Working in a different PDK from the guide — TSMC 180 nm on my machine against the guide's SMIC 180 nm — made this concrete: the method transferred exactly, the absolute dimensions did not. The habit worth carrying forward is the one that several of Section 8's questions taught me: when a bound, a sign or a dB reading decides the conclusion, write the relation out and check it against the numbers on the plot.

---

### Appendix A — Final device dimensions from the schematic

| Device | Model / type | W per finger | L | Fingers | m | Net / role |
|---|---|---|---|---|---|---|
| M0 | pmos2v "pch" | 72.6 µm | 600 nm | 4 | 1 | diode-connected reference, net3 |
| I8 | idc | — | — | — | — | 468 µA reference current |
| M7 | pmos2v "pch" | 72.6 µm | 600 nm | 4 | 1 | tail source, gate net3, drain net8 |
| M2 | pmos2v "pch" | 72.6 µm | 600 nm | 2 | 1 | input pair, gate VIN, drain net5 |
| M1 | pmos2v "pch" | 72.6 µm | 600 nm | 2 | 1 | input pair, gate VIP, drain net14 |
| M3 | nmos2v "nch" | 24.9 µm | 600 nm | 1 | 1 | mirror diode, gate/drain net5 |
| M4 | nmos2v "nch" | 24.9 µm | 600 nm | 1 | 1 | mirror output, gate net5, drain net14 |
| C0 | cap | — | — | — | — | C = C_C = 5 pF (net14 → VOUT) |
| M6 | pmos2v "pch" | 41.98 µm | 600 nm | 30 | 1 | second-stage load, gate net3, drain VOUT |
| M5 | nmos2v "nch" | 75.1 µm | 600 nm | 3 | 1 | second-stage amp, gate net14, drain VOUT |
| C1 | cap | — | — | — | — | C = C_L = 10 pF (VOUT → AGND) |

### Appendix B — Initial hand-calculated dimensions (before M5/M6 tuning)

| Device | Type | W per finger | Fingers | Total W |
|---|---|---|---|---|
| M1, M2 | PMOS | 72.6 µm | 2 | 145.4 µm |
| M3, M4 | NMOS | 24.9 µm | 1 | 24.9 µm |
| M5 | NMOS | 75.1 µm | 2 | 150.2 µm |
| M6 | PMOS | 43.9 µm | 20 | 878 µm |
| M7 = M0 | PMOS | 72.6 µm | 4 | 290.4 µm |

Common to all: L = 0.6 µm, multiplier = 1, g_m/I_d = 10. The hand note groups M1/M2 and M3/M4 as the first stage, and M5 (amplifying device) / M6 (load device) as the second. M5 and M6 were changed afterwards for the 900 mV output common-mode and the phase margin; Appendix A is the final truth.

### Appendix C — Key equations index

Eq. 2.1 two-stage gain; Eq. 2.2 intrinsic-gain requirement from the 35 dB per-stage budget; Eq. 2.3 width from I_d/(I_d/W); Eq. 2.4 GBW-to-g_m relation; Eq. 2.5 second pole; Eq. 2.6 slew rate and the inequality direction; Eq. 5.1 AC magnitude to dB reading; Eq. 5.2 ICMR tracking error; Eq. 5.3 CMRR indirect method. Working relations: g_m/I_d = 2/V_ov (long-channel reference); CMRR = A_d/A_cm; SR = I/C_C.

### Appendix D — Simulation logs
<img width="1704" height="1920" alt="66f7424fad597205f9d806a69feb17b0" src="https://github.com/user-attachments/assets/f3a312b8-7417-490e-aff7-4057331a2323" />

<img width="1272" height="676" alt="ed51ed0ec30f401668a94b488f30fedf" src="https://github.com/user-attachments/assets/4f5d22c2-2324-448a-ad7b-a671ebb7a6fc" />

