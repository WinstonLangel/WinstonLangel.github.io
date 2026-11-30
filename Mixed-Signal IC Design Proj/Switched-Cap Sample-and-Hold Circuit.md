# Switched-Capacitor Sample-and-Hold Circuit: From Ideal Switches to Corner-Verified, Fully Physical Implementation

### A Foundation Training Project Log, October – November 2026

---

*Undertaken under the guidance of Professor U-Fat Chio (Associate Professor, Chongqing University of Posts and Telecommunications; Ph.D., University of Macau, 2012). This document is a faithful record of a two-textbook, simulation-driven training program in analog/mixed-signal integrated circuit design, written as a technical project log rather than a course summary. All device dimensions, simulation setups, numerical results, and dates are transcribed from the working notebooks maintained throughout the training; where a number was read off a waveform or a result table, it is reported as measured. Interpretations that remain hypotheses are explicitly labeled as such.*

---

## 0. How to Read This Log

This log is organized in two interleaved threads. The **chronological thread** (Sections 3 and 6) records what was done, in what order, and against which deadline. The **technical thread** (Sections 1, 2, 4, and 5) explains the principles, derivations, and simulation methodology that made each step meaningful. Section 7 collects the failures and conceptual errors, because in analog design the debugging history is often more instructive than the final schematic. Numbers follow the convention that a value attributed to the textbook is a *target* or *reference*, while a value reported without qualification is my own simulation result.

A note on naming. The draft textbook is not perfectly consistent in the way it labels device widths — a minor documentation issue, not a big deal. I fixed my own definitions early and applied them consistently in the schematic, in the ADE variables, and in this log; what follows is simply how I work and how I refine a setup by simulation, rather than a transcription of the book's table. **CWN/CWP** are the NMOS/PMOS channel widths of the CMOS complementary switches (transmission gates); **K** is the channel width of the bootstrapped switch's sampling transistor; **WN/WP** are the widths of the *auxiliary* NMOS/PMOS devices in the bootstrap network; **Ln/Lp** are the channel lengths of the two tuning transistors in the bias current mirror; and **W** is the width of the second-stage PMOS load used to set the second-stage quiescent point. I keep the uppercase **W** and lowercase **w** distinct.

---

## 1. The Vehicle: Why a Switched-Capacitor Sample-and-Hold Amplifier

### 1.1 The training carrier

The two textbooks written by Professor Chio's group use a single circuit as a spine that is revisited at increasing levels of physical realism: a **switched-capacitor (SC) sample-and-hold amplifier** with a closed-loop gain of two. This choice is not arbitrary. The amplifier is the front-end of almost every high-speed pipeline or SAR ADC, and its performance determines the linearity, noise floor, and settling accuracy of the entire signal chain. Building it from ideal components up to full transistor-level, corner-verified form forces a student to confront, in a controlled sequence, essentially every core problem in analog/mixed-signal IC design.

Book 1, *Introduction to Mixed-Signal Integrated Circuit Design* (Northwestern Polytechnical University Press, 2024; ISBN 9787561292792, ~80 pages), develops the circuit in six chapters: (1) introduction, (2) circuit analysis, (3) implementation with ideal devices, (4) introduction of MOS devices, (5) operational amplifier design, and (6) implementation with fully real devices and process corners. Book 2, *Mixed-Signal Integrated Circuit System Design and Implementation* (Xidian University Press, 2026; ISBN 978-7-5606-8169-6), revisits the same carrier at system level. Both are first editions, and I identified and filed a consolidated list of fifteen errata items against Book 2 (and a full replacement text for Chapters 5–6 of Book 1, distributed as a separate correction document); Professor Chio received these and responded very positively, inviting further corrections for subsequent printings.

The design targets are fixed by **Table 2.2** of the corrected Book 1 text, and they governed every evaluation I made:

| Parameter | Requirement |
|---|---|
| Gain | 2 |
| Differential input swing, V(in,pp,diff) | 1 Vp-p |
| Differential output swing, V(out,pp,diff) | 2 Vp-p |
| THD | < −60 dB |
| Precision | ≥ 10 bit |
| Supply Vdd | 1.8 V |
| Common-mode Vcm | 0.9 V |
| Sampling frequency fs | ≥ 50 MHz |
| Power | ≤ 20 mW |

A methodological point that became central to the whole program: **precision and ENOB are not the same quantity and must never be substituted for one another**. Precision, as defined by the textbook, measures the *single-point gain-ratio error* of one held sample; ENOB is derived from SINAD over an entire FFT record and includes distortion and noise. Treating them interchangeably was the source of several of my early errors (Section 7).

### 1.2 The three excitation modes

The same amplifier is exercised under three excitation schemes, designated mode 1, mode 2, and mode 3. These are not three different circuits so much as three ways of driving and referencing the same differential SC network, and they stress different non-idealities.

- **Mode 1 (fully differential):**&#8203; two 250 mV sinusoids 180° apart, both referenced to VCM = 0.9 V; references Vrefp = Vrefn = VCM. Ideal-gain result V(out,diff) = (C1/C2)·V(in,diff).
- **Mode 2 (single-ended excitation, differential output):**&#8203; one input driven with a 500 mV sinusoid, the other held at VCM; the signal is applied to the N-side input (VIN), with the P-side at VCM. Relative to mode 1, the switching network is modified: the two reset switches at the amplifier inputs are removed and one φ2-controlled switch is added to connect the outer plates of the two sampling capacitors during the amplification phase. This single-ended-to-differential conversion is the mode most sensitive to asymmetry.
- **Mode 3 (rail-referenced):**&#8203; as in mode 2, but with Vrefn = 0 (AGND) and Vrefp = AVDD = 1.8 V, and the input common-mode moved to AGND. Since Vrefp − Vrefn = 1.8 V = 2·VCM, the reference difference shifts the output common-mode but, ideally, not the gain.

Using the two books together required care: they adopt **mirror-image excitation conventions**. Book 1 feeds the signal into the N input; Book 2 feeds it into the P input. For a symmetric fully differential network the differential input V(IP) − V(IN) simply changes sign, so output polarity reverses while gain magnitude is unchanged — neither convention is wrong. The operational rule I adopted was: when simulating from a given book, follow that book's table, figure, and equations consistently as one set; when cross-checking between books, apply the substitution V(IN) ↔ U(inp), V(IP) ↔ U(inn), and verify self-consistency by an independent charge-conservation derivation.

---

## 2. Theoretical Foundations and Derivations

This section collects the key principles that governed the work, with derivations written out and labeled with the textbook's equation numbers where applicable.

### 2.1 Sampling and the Nyquist criterion (Book 1, Ch. 3, Eqs. 3.1–3.6)

The sampling operation is modeled by multiplying the continuous signal x(t) with a periodic impulse train δ_T(t):

$$\delta_T(t)=\sum_{n=-\infty}^{\infty}\delta(t-nT_s) \qquad (3.1)$$

Because δ_T(t) is periodic with period T_s, it admits a Fourier-series expansion whose coefficients are all equal:

$$a_n=\frac{1}{T_s}\int_{-T_s/2}^{T_s/2}\delta_T(t)e^{-jn\omega_s t}dt=\frac{1}{T_s} \qquad (3.2)$$

The equality of all coefficients follows from the sifting property of the impulse — inside the integration interval only the impulse at t = 0 contributes, and e^{0} = 1. Transforming each exponential term (the Fourier transform of e^{jnω_s t} is 2πδ(ω − nω_s), under the convention X(ω)=∫x(t)e^{−jωt}dt) gives the spectrum of the impulse train:

$$\delta_T(\omega)=\frac{2\pi}{T_s}\sum_{n=-\infty}^{\infty}\delta(\omega-n\omega_s),\qquad \omega_s=\frac{2\pi}{T_s}\qquad (3.3)$$

The sampled signal is the product in time, which by the sifting property equals a train of impulses whose heights are the sample values:

$$x_T(t)=x(t)\,\delta_T(t)=\sum_{n=-\infty}^{\infty}x(nT_s)\,\delta(t-nT_s) \qquad (3.4)$$

Since multiplication in time is convolution in frequency (with the 1/2π factor set by the transform convention), and convolving with a shifted impulse translates the function,

$$X_T(\omega)=\frac{1}{2\pi}\left[X(\omega)*\delta_T(\omega)\right]=\frac{1}{T_s}\sum_{n=-\infty}^{\infty}X(\omega-n\omega_s)\qquad (3.5\text{–}3.6)$$

Equation 3.6 is the whole point: **sampling replicates the spectrum at every multiple of ω_s and scales all replicas by 1/T_s**. The Nyquist condition f_s ≥ 2f_H is then a geometric statement — adjacent replicas of a band-limited spectrum of half-width f_H do not overlap when the replica spacing f_s exceeds 2f_H, so a low-pass filter with cutoff between f_H and f_s − f_H recovers the original exactly. If f_s < 2f_H the replicas overlap and high frequencies masquerade as low ones; this aliasing cannot be removed after the fact, which is why an anti-aliasing filter must precede the sampler. This derivation connects directly to the SC circuit: the sampling switch and capacitor are the physical realization of the term x(t)·δ_T(t).

Two distinctions mattered repeatedly in practice. **Aliasing is not spectral leakage.** Aliasing means the sampling theorem is violated (f_s < 2f_H); leakage means f_s is adequate but the input frequency is not an integer submultiple of f_s, so the DFT's finite record spreads energy into neighboring bins. **Coherent sampling** avoids leakage by choosing f_in = (M/N)·f_s with M coprime to N and N = 2^n. Throughout this work f_s = 50 MHz and N = 64, giving f_in = (31/64)·50 MHz = 24.21875 MHz; the fundamental lands exactly on FFT bin M = 31, and the FFT start frequency is f_s/64 = 781.2 kHz.

### 2.2 SC gain and bottom-plate sampling

For the inverting SC amplifier, charge conservation on the sampling capacitor C1 and feedback capacitor C2 gives (Book 1, Ch. 2)

$$V_{out,diff}=\frac{C_1}{C_2}V_{in,diff}+(V_{refp}-V_{refn}) \qquad (2.x)$$

so the gain is set by a capacitor ratio, C1/C2 = 400 fF / 200 fF = 2. The reference difference appears as a common-mode shift of the output. This equation explains why mode 3 has an intrinsic r > 2 measurement bias (Section 6.4): the 1.8 V reference difference leaks into the instantaneous differential reading.

Chapter 4 introduces the **bottom-plate sampling** technique, which is the key to high accuracy. In the configuration of Fig. 4.4, with the input switch S3 driving the lower plate and S1 connecting the upper plate to VCM, the stored charge during sampling is Q1 = (VCM − Vin)·CH. S3 opens first, freezing the lower-plate voltage; S1 then opens, leaving the upper plate floating so its charge is frozen. When S2 later clamps the lower plate to VCM, charge conservation on the floating upper plate forces its voltage to swing by the same amount in the opposite direction:

$$V_x=2V_{CM}-V_{in}=V_{CM}-v_i \qquad (4.x),\quad V_{in}\equiv V_{CM}+v_i$$

The error is thereby attributed to the clock of S1 — an error that depends only on the clock edge, **not on Vin** — and can be rejected by differential signaling. Charge injected by the input switch S3 is dumped into the low-impedance source and does not corrupt the stored charge. This is exactly the mechanism operating during the sampling phase of the SC amplifier, and it explains why the timing of the clock edges (Section 6.6) matters so much.

### 2.3 MOS switch non-idealities

**On-resistance.** With the MOS device in deep triode, the linear term of the triode current dominates and the device behaves as a resistor:

$$R_{on}=\frac{1}{\mu_n C_{ox}\frac{W}{L}(V_{GS}-V_{TH})},\qquad V_{on}\equiv V_{GS}-V_{TH}\qquad (4.1\text{–}4.2)$$

The two design conditions follow immediately: keep VDS small (signal swing small relative to overdrive) and keep VGS large. μ and C_ox are fixed by the process; W/L is the designer's only free variable.

**Charge injection.** When the switch turns off, the channel charge Q_ch = WL·C_ox(V_DD − V_in − V_TH) is expelled from the source and drain; the half that reaches the holding capacitor produces

$$\Delta V=\frac{Q_{ch}}{2C_H}=\frac{WL\,C_{ox}(V_{DD}-V_{in}-V_{TH})}{2C_H}\qquad (4.3)$$

The critical term is V_in inside the parentheses: the error varies with the signal, so it is not a fixed offset but **gain error plus harmonic distortion** — a "signal-dependent error" in the full sense.

**Clock feedthrough.** The gate–drain/gate–source overlap capacitance C_ov couples the clock edge directly to the output by capacitive division:

$$\Delta V=V_{CLK}\frac{WC_{ov}}{WC_{ov}+C_H}\qquad (4.4)$$

This error is signal-independent (a fixed offset). Reducing W lowers it but raises R_on; increasing C_H lowers it but raises kT/C noise and slows the circuit. There is no free lunch. A dummy switch of half width driven by the complementary clock cancels the feedthrough by injecting an equal and opposite charge; the textbook is explicit that the dummy switch is not functional but a correction term.

**Noise.** Thermal noise has single-sided density S(f) = 4kTR. An RC low-pass integrates it to

$$\overline{v_n^2}=\int_0^\infty\frac{4kTR}{1+(2\pi fRC)^2}df=\frac{2kT}{C}\qquad (4.5)$$

(the single-sided convention; the double-sided result is kT/C). The striking result is that the R cancels: **kT/C noise is independent of R**, which is the sampling capacitor's destiny. Flicker noise, v_n² = K/(C_ox·WL)·(1/f), scales inversely with area and dominates at low frequency. Applying the kT/C bound that thermal noise must not exceed quantization noise,

$$\frac{kT}{C_s}\le\frac{(V_{FS}/2^n)^2}{12}\Longrightarrow\;\C_s\ge 12kT\left(\frac{2^n}{V_{FS}}\right)^2\approx52.14\ \mathrm{fF}\qquad (2.y)$$

for n = 10 bit and V_FS = 1 V; the factor 12 comes from LSB²/12, the quantization-noise power. In practice C1 = 400 fF and C2 = 200 fF were chosen, leaving margin for amplifier parasitics.

**Complementary (CMOS) switch and the meaning of na.** The on-resistance of a single NMOS rises as the input approaches VDD; a PMOS is its mirror image. Paralleling them flattens the mid-range hump. Exact cancellation of the Vin dependence requires μ_n C_ox(W/L)_N = μ_p C_ox(W/L)_P, hence

$$\frac{W_P}{W_N}=\frac{\mu_n}{\mu_p}\approx2.5\qquad (4.6)$$

This is the complete origin of the parameter **na = 2.5** in the working circuit: it is the mobility ratio that linearizes the transmission gate's on-resistance. It is *not* an arbitrary "reasonable value." It applies only to complementary pairs; it must not be applied to current mirrors or the second-stage load, whose sizes are set by current density and gain.

**Bootstrapped switch.** The complementary switch still leaves residual nonlinearity. The bootstrapped switch forces the sampling transistor's gate potential to follow its source, so that during the on-phase V_GS ≡ V_DD is constant and independent of Vin:

$$R_{on}=\frac{1}{\mu_n C_{ox}\frac{W}{L}(V_{DD}-V_{TH})}\qquad (4.7)$$

In the two phases (Fig. 4.16/4.17): when CLK = 0 the bootstrapping capacitor C_B is charged to VDD through MN1/MN5/MN6/MP1/MP2; when CLK = 1, C_B is placed between the gate and source of the sampling transistor MS, so the gate voltage rides above the source. The gate node itself reaches V(in) + V_GS ≈ 2.1–2.6 V, i.e., **above the 1.8 V rail** — this is intentional and is the price paid for constant V_GS. In my simulation the measured V_GS plateau was 1.4298 V rather than the ideal 1.8 V: this equals V_DD − V_th ≈ 1.8 − 0.37 V, i.e., one threshold voltage is lost because C_B is precharged through a transistor (the precharge PMOS, whose |V_TP| sets the drop) rather than an ideal source. This is a normal, non-fatal result seen in practical bootstrapped switches.

**Gate-edge quality and the inverter.** Chapter 6 uses three self-built CMOS inverters (the NOT blocks) solely to generate the complementary clocks P1N/P2N/P3N from the ideal clock sources P1/P2/P3. A common misconception — which I initially shared — is that this block "only affects the clock and changes nothing else." In fact, in a bottom-plate-sampling SC circuit the entire accuracy rests on P3 turning off *before* P1; this lead time is generated through the inverter path. For a MOS inverter driving a capacitive load C_L,

$$I_d\approx\tfrac12\mu C_{ox}\frac{W}{L}V_{ov}^2,\qquad C_L\frac{dv}{dt}=I_d\Longrightarrow\frac{dv}{dt}=\frac{I_d}{C_L},\qquad t_{pd}\approx\frac{C_LV_{DD}}{2I_d}\qquad (4.8)$$

so increasing width raises drive current, steepens the edge, and reduces propagation delay. Edge quality is measured by four quantities: rise/fall time t_r/t_f (10%–90%), propagation delay t_pd (50%–50%), the non-overlap dead time between phases, and jitter/overshoot. A slow edge keeps the switch in the vicinity of V_TH longer, blurring the sampling instant; a time error Δt becomes a voltage error ΔV = (dV_in/dt)·Δt, which appears as harmonics. The measured effect of widening the NOT devices from 2 µm to 13.5 µm was a systematic THD improvement of roughly 8 dB in modes 2 and 3 (Section 6.5); this is consistent with, but does not by itself prove, the timing-precision mechanism, because modes 2 and 3 have more complex switching networks and are more timing-sensitive than mode 1. I label the attribution to edge quality a well-supported inference, not a proven causal chain.

### 2.4 The gm/Id design methodology (Book 1, Ch. 5)

Chapter 5 replaces hand calculation with a simulation-derived design method. The reasoning is that long-channel hand models diverge significantly from SPICE results, so instead one pre-simulates the real transistor and stores the resulting curves as a look-up table. Three figures of merit are defined:

- **Transconductance efficiency** gm/Id. Under the long-channel model,

$$\frac{g_m}{I_d}=\frac{2}{V_{ov}}\qquad (5.1)$$

so lowering the overdrive raises efficiency, but at low V_ov the long-channel model ceases to be accurate and gm/Id must be kept in a sensible range (4–20 in a 0.18 µm process).

- **Transition frequency** f_T = gm/(2π·C_gg), with C_gg ≈ 1.5·C_gs. Its product with gm/Id gives

$$f_T\cdot\frac{g_m}{I_d}=\frac{\mu}{2\pi L^2}\qquad (5.2)$$

(up to the convention-dependent constant), which depends only on mobility and channel length, **not** on overdrive — the designer's lever for the speed/power trade-off is therefore L.

- **Intrinsic gain** gm·r_o, the maximum gain of a single common-source stage, sets how much gain each stage can deliver.

The practical five-step procedure is: (1) set the input-transistor gm from the bandwidth requirement (gm1 = GBW·Cc = 500 MHz × 800 fF = 400 µS; gm2 = 40 mS as an empirical value for the second stage); (2) choose gm/Id — 13 for the first-stage input pair, 10 for the second-stage input and for all current sources, because amplifying devices need larger gm/Id for low noise while current-source devices need smaller values; (3) choose L from the gmro–gm/Id curves — 55 dB for stage 1 and 25 dB for stage 2 imply an intrinsic gain near 40 for each; the second-stage NMOS and the first-stage PMOS input devices can use L = 180 nm, while the remaining devices use L = 380 nm for margin; (4) compute currents (Id1 = gm1/(gm/Id) = 400 µS/13 ≈ 30.8 µA per side, second-stage Id ≈ 4 mA); (5) compute widths from the Id/W–gm/Id curves (e.g., at gm/Id = 13 and L = 180 nm, Id/W = 4.073 for M = 1, rising to 32.58 for M = 8, which is why a multiplier of 8 was used to keep devices reasonably sized).

The topology is a **P-input fully differential folded-cascode first stage followed by a common-source second stage**. Operating points are set by a wide-swing current mirror bias circuit, and a **switched-capacitor common-mode feedback (CMFB)**&#8203; network stabilizes the output common-mode of each stage — continuous-time CMFB is preferred for the input stage because it adds no load, while SC CMFB is used at the output to preserve swing (C1 = 200 fF, C2 = 10 fF). The bias-network transistor lengths Lp (PMOS) and Ln (NMOS) are the tuning knobs for the first-stage output: the target VOP1/VON1 = 638 mV is set by the second-stage input transistor's V_GS at gm/Id ≈ 10. The second-stage PMOS load width W sets the second-stage output to 900 mV.

### 2.5 Miller compensation (Book 1, Ch. 5, Eqs. 5.3–5.7)

Miller's theorem is the analytical tool: an impedance Z between two nodes with voltage gain A_V can be replaced by two grounded impedances

$$Z_1=\frac{Z}{1-A_V},\qquad Z_2=\frac{Z}{1-1/A_V}\qquad (5.3\text{–}5.6)$$

Inserting a compensation capacitor C_C between the input and output of the second stage creates a dominant pole at the first-stage output and pushes the second pole to higher frequency — **pole splitting** — increasing phase margin. The nulling resistor R_z cancels the right-half-plane zero introduced by C_C:

$$R_z=\frac{1}{g_{m2}}\left(1+\frac{g_{m2}}{g_{m1}}\right)\qquad (5.7)$$

where gm2 and gm1 are the second- and first-stage input-transistor transconductances, read from the DC operating points. C_C was chosen as 800 fF (0.2–0.3 times the 3 pF load). Without compensation the textbook's open-loop gain was 82.4 dB with 856 MHz GBW and inadequate phase margin; with compensation it became 82.4 dB / 528 MHz / 66°.

### 2.6 Slew rate in the folded-cascode stage (Book 2, Ch. 6, Eq. 6-25)

A second derivation I worked through in detail concerns the current relations during slewing in the folded-cascode first stage of the design example. The physical basis is that the rate of change of a capacitor's voltage is I/C. Under a large input step, one side of the differential pair cuts off and the other takes the full tail current. For the folded node X, Kirchhoff's current law gives I_D4 = I_D3 − I_D1, and the symmetry of the differential pair gives I_D8 = 2·I_D1. During a positive step at the PMOS input, M1A cuts off and M1B takes I_D8. The discharge rate of node Y_A is

$$I_{sink}=I_{D3}-I_{D4}=I_{D3}-\left(I_{D3}-\tfrac{I_{D8}}{2}\right)=\frac{I_{D8}}{2}$$

while the charge rate of node Y_B is I_D4 = I_D3 − I_D8/2. Setting these equal — i.e., requiring equal positive and negative slew rates — gives the textbook condition

$$I_{D3}=I_{D8}\qquad (6.25)$$

with I_D3 = I_D8 = 2·I_D1 ≈ 0.4 mA and I_D4 = I_D1 ≈ 0.2 mA. The slewing rate is SR₁ = (I_D8/2)/C_C = I_D1/C_C. Notably, equality rather than "≥" is required: making I_D3 larger only speeds the up-swing and breaks symmetry while burning extra static current — a good illustration of the analog designer's habit of meeting a target at the minimum-power point.

### 2.7 Process corners

Process, voltage, and temperature (PVT) variation is modeled by corners: NMOS and PMOS speed are each bounded between fast and slow, giving a rectangle with four extremes (FF, SS, FS, SF) plus the typical TT center. The design must meet its specifications across the corners to maintain yield. The standard corner matrix here is 5 process corners × 3 temperatures (−40, 20, 80 °C) × 3 supply voltages (1.71, 1.8, 1.89 V, i.e., 1.8 V ±5%) = **45 simulations** per mode. The requirement to deliver a corner table — and to give a *specific circuit reason* for every failing corner — is Professor Chio's group's core delivery discipline.

### 2.8 Module study — the sampling switch, derived from the triode equation

It is worth slowing down on the switch, because almost every dynamic error in this project is a footnote to one equation: the MOS device in the triode region. I treat the switch as its own module and work from the device law up.

Start from the long-channel triode current, valid while the device stays in the linear region (V_DS < V_GS − V_TH):

$$I_D=\mu_n C_{ox}\frac{W}{L}\left[(V_{GS}-V_{TH})V_{DS}-\frac{V_{DS}^2}{2}\right]\qquad (4.1a)$$

For the small V_DS of a sampling event the quadratic term is negligible, so the incremental conductance is the slope at V_DS → 0:

$$G_{ds}=\left.\frac{\partial I_D}{\partial V_{DS}}\right|_{V_{DS}\to0}=\mu_n C_{ox}\frac{W}{L}(V_{GS}-V_{TH}),\qquad R_{on}=\frac{1}{G_{ds}}\qquad (4.1b)$$

Now put a real signal on it. Let an NMOS switch have its gate at V_DD and pass the input level x, so V_GS = V_DD − x:

$$R_n(x)=\frac{1}{\mu_n C_{ox}\dfrac{W_n}{L}\bigl(V_{DD}-x-V_{THn}\bigr)}\qquad (4.1c)$$

As x climbs toward V_DD − V_THn the denominator collapses and R_n → ∞ — this is exactly why a single NMOS "passes a strong 0 but a weak 1." The PMOS is the mirror case: with its gate at ground, V_SG = x and

$$R_p(x)=\frac{1}{\mu_p C_{ox}\dfrac{W_p}{L}\bigl(x-|V_{THp}|\bigr)}\qquad (4.1d)$$

which fails near a low level ("strong 1, weak 0"). Wiring them in parallel gives a transmission gate whose conductance is the sum

$$G_{TG}(x)=G_n+G_p=\mu_n C_{ox}\frac{W_n}{L}(V_{DD}-x-V_{THn})+\mu_p C_{ox}\frac{W_p}{L}(x-|V_{THp}|)\qquad (4.6a)$$

The whole design rule falls out of demanding that this conductance not move with the signal:

$$\frac{dG_{TG}}{dx}=-\mu_n C_{ox}\frac{W_n}{L}+\mu_p C_{ox}\frac{W_p}{L}=0\Longrightarrow\frac{W_p}{W_n}=\frac{\mu_n}{\mu_p}\equiv n_a\approx2.5\qquad (4.6b)$$

If, in addition, V_THn ≈ |V_THp|, the x terms cancel completely and G_TG ≈ μ_n C_ox(W_n/L)(V_DD − 2V_TH) is flat over the full swing — that is the rigorous content of "na = 2.5 linearizes the switch." In the real device the NMOS body effect raises V_THn as its source rises with x, so the conductance minimum (resistance maximum) is pushed slightly above mid-supply; this is why the measured R_on sweep peaked near 1.15 V rather than 0.9 V, which I take as confirmation that the model, not the fixture, was behaving as expected.

Three non-idealities then ride on top of this resistance, and I keep them distinct because they need different fixes:

- **Charge injection is signal-dependent.** The inverted channel holds Q_ch(x) = W L C_ox(V_DD − x − V_TH); when the switch turns off, roughly half lands on the hold capacitor, ΔV = Q_ch/(2C_H) (Eq. 4.3). Because x appears inside Q_ch, this is gain error *plus harmonics* — the distortion term.
- **Clock feedthrough is signal-independent.** Coupling through C_ov gives ΔV = V_CLK·W C_ov/(W C_ov + C_H) (Eq. 4.4): a fixed offset, rejected by differential signalling.
- **kT/C is set by the capacitor, not the switch.** Eq. 4.5 contains no R. Widening the switch lowers R_on but increases both Q_ch and C_ov — the classic analog trade-off, with no free parameter.

Bottom-plate sampling (Section 2.2) is the circuit trick that converts the signal-dependent part into a clock-referenced one, and bootstrapping removes the x-dependence at its source: holding the gate at x + V_B makes V_GS = V_B constant, so

$$R_{on}^{boot}=\frac{1}{\mu_n C_{ox}(W/L)(V_B-V_{TH})}\qquad (4.7a)$$

no longer contains x at all. My measured plateau of 1.4298 V (one |V_TP| lost across the precharge path) and the over-rail gate are the physical signature of this condition. The practical sizing rules I carried away are therefore: set W from the R_on-versus-injection compromise, keep W_P/W_N = na, sample the bottom plate, bootstrap the pair that sees the largest swing, and choose C_H from the kT/C bound rather than by eye.

### 2.9 Module study — the two-stage op-amp, its gain and its common-mode loop

The amplifier is the second module I treated on its own. Its job splits cleanly into *make gain*, *set the poles*, and *hold the common-mode*, and each has one governing relation.

A single common-source stage multiplies transconductance by output resistance: A_v = −g_m·r_o, a quantity called the intrinsic gain. One stage in this process cannot reach the 82 dB the project asks for, so two are cascaded and their gains multiply:

$$A_v=A_{v1}A_{v2}=(-g_{m1}R_{o1})(-g_{m2}R_{o2})\qquad (5.8)$$

The first stage is a P-input folded cascode. Cascoding a transistor raises the resistance looking into its drain by roughly a factor of g_m r_o, so a cascode branch presents on the order of g_m r_o² instead of r_o; folded, that becomes the first-stage output resistance R_o1, and

$$A_{v1}\approx g_{m1}R_{o1}\sim g_{m1}\,g_m r_o^2\qquad (5.9)$$

with g_m1 itself pinned by the bandwidth target through g_m1 = GBW·C_C = 500 MHz × 800 fF = 400 µS. The second stage is a plain common source, A_v2 ≈ −g_m2(R_o2 ∥ R_L), with g_m2 ≈ 40 mS. Multiplying the two gives the ≈ 82 dB (about 1.3 × 10⁴ V/V) that the measured 82.44 dB confirms. This is why the gm/Id method in Section 2.4 allocates different L and different g_m/Id to the two stages: stage 1 buys gain, stage 2 buys swing and drive.

The poles are set by the compensation capacitor between the two stage outputs. With C_C in place the standard two-stage results are

$$\omega_{p1}\approx\frac{1}{R_{o1}\,g_{m2}R_{o2}\,C_C},\qquad \omega_{p2}\approx\frac{g_{m2}}{C_L},\qquad \omega_z\approx\frac{g_{m2}}{C_C},\qquad \mathrm{GBW}\approx\frac{g_{m1}}{C_C}\qquad (5.10)$$

i.e. the dominant pole is pushed down by the gain of the second stage (pole splitting), the second pole moves out toward g_m2/C_L, and the right-half-plane zero at g_m2/C_C is what the nulling resistor R_z of Eq. 5.7 removes. The GBW relation is the same g_m1 = GBW·C_C used above, and the measured 529 MHz / 65.72° after compensation is this pole-zero arrangement realized in silicon.

The third job is easy to overlook until the differential loop is already built: define the differential and common-mode outputs

$$V_{od}=V_{op}-V_{on},\qquad V_{CM}=\frac{V_{op}+V_{on}}{2}\qquad (5.11)$$

A fully differential feedback loop controls V_od but says nothing about V_CM — that is a free degree of freedom, and mismatch or input common-mode drift will walk it into a rail and squash the swing. Common-mode feedback senses V_CM, compares it with the 0.9 V target, and returns the error to the bias so V_CM is held without loading the differential signal. The switched-capacitor implementation (C1 = 200 fF, C2 = 10 fF) samples the common-mode in one clock phase and subtracts it in the other; I used continuous-time CMFB at the input stage (it adds no switching load) and SC CMFB at the output (it preserves swing). This connects directly to Section 5.2: when a slow, cold corner drops the tail conductance, the CMFB loop has less authority, V_CM drifts, headroom shrinks, and both precision and THD degrade — a device-level reason rather than a label like "SS fails."

Finally, three specifications belong to this module even though I have not measured them yet: offset, CMRR and PSRR, defined as

$$V_{OS}=V_{od}\big|_{V_{id}=0},\qquad \mathrm{CMRR}=\left|\frac{A_{dm}}{A_{cm}}\right|,\qquad \mathrm{PSRR}=\left|\frac{A_{dm}}{A_{ps}}\right|\qquad (5.12)$$

Random offset scales as 1/√(WL) through threshold and β mismatch, so it needs Monte Carlo with **mismatch only** — a different analysis from the 45-corner process sweep. I record it explicitly as follow-on work (Section 5.4) rather than pretending the corner table answers it.

---

## 3. Chronology: The Training Path Step by Step

### 3.1 Orientation and preparation (October 14 – November 3, 2026)

On October 14 I identified Professor Chio as the most relevant analog/mixed-signal IC entry point at my university and sent a four-question inquiry email on October 18; he replied in writing on October 19 with specific, positive answers about taking undergraduates, streamer opportunities, mature versus advanced process nodes, and the nature of academic recommendation networks. We met on October 21 by video conference, where he laid out the complete path: two self-authored textbooks plus Razavi plus Cadence simulation (at least three months from zero), then a circuit project in the winter break, a chance to join an innovative-circuit tape-out in the following summer, and results to support US doctoral applications thereafter. The hard checkpoint was set at mid-January 2027. I confirmed my joining on October 23, after which the group's senior student supplied a Cadence virtual machine.

From late October to early November I completed Book 2 Chapters 1–4, Book 1 Chapters 1–2, brought up the Cadence Virtuoso 6.1.7 environment, and compiled the fifteen errata items into a document that I sent to Professor Chio. I also prepared a prerequisite tutorial covering six modules (SC basics, sampling, switch non-idealities, op-amps, noise, and EDA-tool mapping) and studied the provided 252-page Cadence operations manual, mapping its chapters onto the textbook's simulation flow.

### 3.2 Stage 1 — Ideal devices and the three modes (November 4 – 9)

I photographed all 21 pages of Book 1 Chapter 3 and verified every number against the text before touching the simulator. The build sequence was:

1. **Ideal amplifier** built from a VCCS + R + C single-pole macro model (G0/G1 with ggain = 3, R = 1.4 kΩ, C = 1.96 nF). The differential gain is 2·ggain·R = 8400 = 78.48 dB, and the dominant pole at 1/(2π·1.4k·1.96n) ≈ 58 kHz gives GBW ≈ 500 MHz. My AC measurement returned a low-frequency plateau of **78.4856 dB**, matching the theoretical 20·log₁₀(8400) to four decimals. I packaged it as a symbol.
2. **Non-overlapping clocks** from two vpulse sources (period 20 ns; φ1 pulse width 9.7 ns with 150 ps delay, φ2 pulse width 10 ns), giving a 0.3 ns dead time with 150 ps of both-phases-low at each transition. The unusual 9.7 ns value is precisely what produces the required dead band.
3. **Ideal switches and capacitors** — the switch threshold set to VCM ± 0.01 mV so that the 0/1.8 V clock levels switch decisively while the 10 ps transition is not interpreted as a half-open state; C1 = 400 fF, C2 = 200 fF.
4. **Mode 1/2/3** built and simulated with transient analysis (1.5 µs, conservative accuracy, minimum step 10 ps) and FFT-based THD measurement (64 points, 50 MHz, rectangular window, start frequency 781.2 kHz). My measured precisions were **10.165 / 11.2866 / 10.2156 bit** and THDs **−94.74 / −93.96 / −92.20 dB**, matching the textbook. A critical distinction I had to learn here: the "precision" of Section 5.3 of the chapter is a *gain-error* measure, while the ENOB from the spectrum is a *SINAD-derived* effective number of bits; both are called "precision" in the book but they are not the same number.

During this stage I made and corrected several operational mistakes: forgetting to select the `symbol` view when placing instances, wiring switches with the wrong clock phase, setting capacitor units at pF instead of fF, and including the startup transient in the FFT window. Each produced a characteristic wrong waveform, and I recorded them in an "error checklist" that remained in use for the rest of the program.

### 3.3 Stage 2 — Real MOS devices and the bootstrapped switch (November 10 – 14)

This stage introduced physical transistors. I first worked on the VM's UMC 0.18 µm library (devices N_18_MM / P_18_MM, model file mm180_reg18_v124.lib.scs with section tt), then — on the advice of the senior student, who noted that the textbook's original process was TSMC 180 nm RF — installed the TSMC18RF PDK into `~/project/pdk/` and attached it through the Library Path Editor. The instance-name confusion (mm180 vs. the misread mml80/mm180) and the need to mount model libraries separately from cell libraries were the two practical hurdles.

Two experiments were performed:

- **Complementary switch on-resistance sweep.** With W_N = w, W_P = na·w and a DC sweep of the input x from 0.2 to 1.8 V, the extracted R_on = (V_in − V_out)/I_R0 gave a bell-shaped curve: about 20 Ω at x = 0.2, peaking near 67 Ω at x ≈ 1.15, and about 38 Ω at x = 1.8. The acceptance criterion was the *shape* (low at both ends, a single smooth peak in the 0.9–1.2 range) rather than the textbook's absolute 700 Ω, because the latter was tied to the book's own device sizes and the offending figure was itself an errata item. The peak's displacement from mid-supply is explained by NMOS body effect: as the source rises with x, V_SB increases and V_THn rises, shifting the NMOS cutoff point and pushing the conductance-balance point to the right.

- **Bootstrapped switch.** The circuit (MS = K; MN1–MN6 = WN; MP1–MP3 = WP; all L = 180 nm) was built with a self-made CMOS inverter generating P1N from P1. My first reading concluded that bootstrapping had *failed* because I mistook a derived V_GS waveform for the raw gate node V_g. After the user corrected me twice, I re-read the figure properly: the V_GS plateau at 1.4298 V, constant through the on-phase while V_g = V_in + 1.43 V rides above the 1.8 V rail, is the signature of **successful** bootstrapping. The final verification at 1.5 µs used four traces (Vin, Vout, VgS, Vg) and confirmed four criteria: constant V_GS plateau, over-rail V_g, alternating negative V_GS valleys in the off-phase whose depth tracks Vin, and sample-and-hold behavior in Vout. The apparent compression of Vout (0.6–1.05 V for Vin 0.4–1.4 V) is not an error: f_in = (31/64)·f_s lies close to Nyquist, and finite Ron·C tracking attenuates the near-Nyquist component, consistent with the book's own Fig. 4.20(b).

I reported this stage to Professor Chio in the weekly progress log (with a work-progress spreadsheet and an 11-section, 31-figure simulation record). He approved it. He also tightened the attendance rule: leaving a group meeting early counts as a partial absence and must be made up within one week.

### 3.4 Stage 3 — Operational amplifier design (November 13 – 22)

This was the first true "design" stage. Following the corrected Chapter 5 text strictly, I:

1. Swept PMOS and NMOS gm/Id curves in ADE Explorer (5 curves versus gm/Id: fT·gm/Id, gm/Id, Id/W, gmro, fT), discovering that W does not change these curves but M does — which is why the Id/W curve must be swept at the multiplier actually intended for use.
2. Applied the five-step method to obtain all device dimensions; note that the errata transcript of Table 5.3 lost the entire "transistor" column, so I refused to assign dimensions to named devices until the user supplied the original table image, then reconstructed the mapping with explicit confidence levels rather than guessing.
3. Built the bias circuit (wide-swing current mirror, self-biased with a resistor setting I_ref = 230 µA) and the SC CMFB, then packaged both as symbols.
4. Built the two-stage amplifier with Miller compensation (R_z + C_C from the second-stage output back to the first-stage output).
5. Tuned the DC operating points. A key diagnostic episode: my first DC plot showed all Vb bias nodes at approximately 0 V and device currents in the picoamp range. Reading the V_GS values backward (PMOS sources at 1.8 V with V_GS = −1.8 V implies gate = 0) proved that the bias circuit had simply not been instantiated in the testbench. Once the bias cell was connected, Vb1 ≈ 1.171 V, Vb2 ≈ 1.097 V, Vb3 ≈ 0.713 V, and all nodes carried ~230 µA — the correct starting point. I then tuned Lp to bring VOP1/VON1 to **638 mV** and W to bring VOP2/VON2 to **900 mV**, with all devices in saturation.
6. Ran the AC verification. My measured results were **82.4368 dB gain, 529.13 MHz GBW, 65.72° phase margin**, matching the textbook's 82.4 dB / 528 MHz / 66°. The small difference between the uncompensated 856 MHz GBW and the compensated 528 MHz is the expected consequence of pole splitting.

Professor Chio's guidance during this stage was methodological. At the November 19 group meeting — where I presented a 10-slide report titled "Real Operational Amplifier Construction and Simulation," my first full group presentation — he pointed out that the DC operating point is a t = 0 snapshot and that the *real* operating point under clocking must be read from a transient simulation, e.g., at 50 ns of a 100 ns run. I applied this and verified that at 50 ns all devices remained in saturation with stable bias voltages, even though the input nodes had moved to their time-varying values. I also learned to distinguish a node-voltage annotation from a device-attribute annotation on a schematic — misreading one such label as V_IN was a direction-level error I had to correct.

On November 19 he also set the path beyond this stage: complete basic training by end of December, then advanced SAR ADC training after the semester exams, together with another student and under the senior student's guidance, with a server account to be opened at the start of December. On November 21 I attended the FTCS 2026 conference with the group; afterward Professor Chio described me as "a seed," stated that a recommendation letter would follow successful completion of the capstone, and — later, on November 26 — mentioned a possible future project on a high-voltage SiC gate driver. I record these as relationship signals and future options, not as achieved results; they do not change the requirement to deliver the corner tables.

### 3.5 Stage 4 — Integration and process corners (November 23 – 28)

Chapter 6 reassembles the real circuit: the ideal amplifier is replaced by my packaged op-amp symbol, the sampling switches by bootstrapped switches, and the remaining switches by CMOS transmission gates. The critical detail is that the two circled sampling switches are driven by **P3**, the bottom-plate sampling clock, which is advanced relative to P1.

The simulation flow for each mode was: (1) ADE L transient, 3 µs, conservative; (2) Spectrum measurement for ENOB and THD, sending those two results to ADE as generic expressions; (3) two hand-built calculator expressions — precision and power; (4) import the saved ADE L state into ADE XL, promote AVDD to a design variable, define five corners with the three model files (rf018.scs with sections tt/ss/ff/sf/fs and the resistor and MIM variants), and sweep the 45 combinations.

The precision expression, in its clean form, is

$$\text{precision}=-\log_2\left(\frac{|2-V_2/V_1|}{2}\right)$$

where V1 = value(V(out,pp,diff), 1.28 µs) is taken at the instant P2 is about to fall, and V2 = value(V(in,pp,diff), 1.26987 µs) is taken at the instant P1 has fully fallen — the two ends of the *same* stored sample. The choice of these two instants has a physical basis: at P1's falling edge the sampling switch opens and freezes the capacitor charge, so only then does the input value equal the stored value; at P2's falling edge the output has finished settling but has not yet been contaminated by the injection and feedthrough of the falling edge itself. (I confirmed the latter effect visually: Vout sat at 930.95 mV through the hold phase, was lifted to 932.03 mV by P2's falling edge, and stayed there — a 1.08 mV clock-feedthrough step that must not enter the precision calculation.)

The power expression is

$$P=\left|\text{average}\big(\text{clip}(I(\text{VDD}),t_1,t_2)\big)\cdot V_{DD}\right|$$

with the current measured through a series source in the supply, clipped to one complete steady-state period (e.g., 640–660 ns), averaged, and multiplied by the instantaneous AVDD using value(VT("/AVDD"),1u) so the same expression works at all voltage corners. The absolute value handles the current-direction sign.

Two investigations during this stage deserve mention. First, the ENOB from an ordinary transient was 14.25 bit, which is physically optimistic because a standard `.tran` contains no thermal, flicker, or kT/C noise. With transient noise enabled (Fmax = 500 MHz, Noise Update = **step**, seed 1) the ENOB fell to **10.3787 bit** (SINAD 64.24 dB), close to the kT/C-limited value of about 11 bit; the reverse-calculated input-referred noise of ~217 µV rms is about 1.5× the pure kT/C value, consistent with the superposition of kT/C, amplifier noise, switch thermal noise, and residual distortion. The `Noise Update = step` setting is decisive for SC circuits: with the default `fmax` mode the noise-source amplitude is not refreshed at the intermediate time steps when the sampling switch turns on and off, so the kT/C noise is computed incorrectly. I kept the noise-free convention for the corner tables (to match the textbook) and archived the noisy run as a separate root-cause study. Second, I clarified the tool environment: the Spectrum Assistant belongs to the older ADE L/ADE XL waveform viewer (ViVA XL), whereas the IC 6.1.7 ADE Explorer opens a simplified ViVA Graph without the Measurements menu. To follow the textbook's procedure I used ADE L/XL rather than trying to force the new interface.

### 3.6 Stage 5 — Corner statistics, the inverter question, and parameter hygiene (November 26 – 30)

I ran all 45 corners for each of the three modes and read the full result tables, cross-checking every row against the table's own Min/Max fields. Against Table 2.2 (THD < −60 dB, precision ≥ 10 bit, power ≤ 20 mW, all three required), the passing counts varied with the exact switch and inverter sizing — for example, 17/45 for mode 1 and 20/45 for mode 2 in earlier configurations, and 19/45, 9/45, 7/45 for the three modes after the complementary switches were returned to 9.5/23.75 µm — but every configuration shared the same systematic pattern:

- **Power exceeds 20 mW in 23 corners** of every mode (the five tt corners plus all nine fs and all nine ff corners), reaching roughly 40 mW at fast/high-voltage corners. This is intrinsic — fast devices draw more bias current — and the textbook's own corner table rises from 16 mW to over 40 mW. Reducing the bias to force 20 mW would lower GBW, slow settling, and worsen noise, so I recorded it as a root cause rather than "fixing" it by blind adjustment.
- **Precision failures concentrate at SS and low temperature** (slow devices, reduced GBW and bootstrapped-switch conductance).
- **SF was the only corner passing 9/9** in every mode.

A decisive comparison came when the user supplied the textbook's own nine corner tables. Re-scored against Table 2.2, the textbook itself has only 18/45, 16/45, and 16/45 corners passing for modes 1, 2, and 3 — the phrase "meets the design requirements" in the text refers to nominal performance, not to all 45 corners. Moreover, corner-by-corner power agreed with my results to an average of 0.02–0.25 mW, proving that I had reproduced the same circuit rather than misconfigured it. The residual difference was THD: my modes 2 and 3 were 4–6 dB worse, and the only meaningful parameter difference was the NOT inverter width — 2 µm in my circuit versus 13.5 µm in the textbook.

I first tried to verify this on **mode 1**, and concluded incorrectly that the inverter made little difference — because mode 1's THD was already excellent and had only one failing corner, it was the wrong test vehicle. When the user re-ran modes 2 and 3 with the NOT width at 13.5 µm, THD improved by about 8 dB in essentially every corner (mode 2 from 9/45 to 17/45 passing, mode 3 from 7/45 to 13/45), and the failing THD corners collapsed to a single SS/low-voltage corner in each mode — matching the textbook. The lesson is general: **to test a hypothesis about a parameter, choose a mode and metric actually sensitive to that parameter.** The final version keeps the NOT devices at 13.5 µm.

The last few days were spent on parameter hygiene rather than new circuits. I confirmed that rewriting the PMOS widths from fixed values (CWP = 23.75 µm, WP = 10 µm) to the mobility-ratio expressions (na·CWN, na·WN) leaves the netlist numerically identical — Spectre expands the expression to the same value, so the results matched to the last digit — and recommended keeping the expressions because they expose the design intent and automatically propagate changes. I also guided an experiment in which the bootstrap *auxiliary* device WN was doubled from 4 µm to 8 µm: THD worsened by 1.74 dB, precision fell from 10.18 to 9.83 bit (below the 10-bit line), while power was essentially unchanged. Because the sampling transistor K and the amplifier were untouched, the degradation must come from increased parasitic capacitance and signal-dependent charge injection in the auxiliary devices — a reminder that these devices are sized only to charge the bootstrap capacitor fast enough, and that "larger" is not "better." The final nominal operating point of the completed circuit, with NOT = 13.5 µm, is:

| Mode | ENOB (bit) | THD (dB) | Precision (bit) | Power (mW) |
|---|---|---|---|---|
| 1 | 13.75 | −86.36 | 10.18 | 20.95 |
| 2 | 11.97 | −73.88 | 10.28 | 21.04 |
| 3 | 11.96 | −73.90 | 10.34 | 21.13 |

All dynamic targets are met; power remains about 1 mW (5%) above the 20 mW target, a known, documented limitation.

---

## 4. Simulation Methodology in Detail

### 4.1 Environment

All work was performed in a RHEL 6.5 virtual machine running Virtuoso IC 6.1.7.64 (ICFB), with the Spectre simulator and the ADE L / ADE Explorer / ADE XL environments. A strict rule was observed throughout: the VM image and Cadence installation were treated as read-only, and all design work was confined to my own `project/` directory and self-created libraries (`my_SC_lib`). Model libraries were mounted through ADE's Model Library Setup (section tt for nominal, with the corner files rf018.scs plus resistor and MIM variants for corner runs).

### 4.2 Transient, AC, and spectrum

Nominal transient simulations used stop time 3 µs (or 1.5 µs in the switch experiments) with the conservative accuracy preset. FFT measurements used `Measurements → Spectrum`: time-domain input, "calculate sample frequency," a 64-point rectangular window over the last 64 samples of the steady-state region (from 3 µs − 20 ns·64 to 3 µs), start frequency 781.2 kHz, stop frequency 25 MHz, and 10 harmonics. ENOB and THD were sent to ADE as generic expressions.

For the amplifier itself, gain, GBW, and phase margin were measured with a standard DC + AC analysis (inputs set to their common-mode for the operating point, AC magnitude = 1 V as a normalized small-signal excitation). This is distinct from measuring the *closed-loop switched-capacitor CMFB response*, which is a periodically time-varying system and strictly requires PSS to find the steady-state operating point followed by PAC (and PSTB for phase margin). I explored the textbook's simplified alternative — running a long transient and performing AC at a chosen instant (the `actimes` feature) — and found that results varied strongly with the chosen instant, which is the expected behavior of applying a single-time-point small-signal analysis to a time-varying system. I therefore kept the standard DC + AC result as the official amplifier specification and documented the `actimes` experiment as a separate note rather than as a contradictory result.

### 4.3 Calculator expressions and their traps

Several expression-level details caused real confusion and are worth recording:

- **Gain in dB:**&#8203; the correct form is dB20(v(out)/v(in)); with a normalized 1 V AC input, dB20(v(out)) alone equals the gain. Dividing two already-in-dB values, dB20(v(out))/dB20(v(in)), is meaningless and produced an empty plot because the denominator was 0 dB.
- **Precision:**&#8203; uses log10(|2 − V2/V1|)/log10(2), with V1 and V2 taken at different instants of the *same* sample. The `abs` is essential because the ratio can exceed as well as fall below 2; between them there are two algebraic branches, and the physically correct branch must be decided from the measured waveform, never assumed.
- **Power:**&#8203; value(VT("/AVDD"),1u) evaluates the supply waveform at 1 µs, reducing it to a scalar; the `1u` is simply 1 µs and any time gives the same value for a DC supply, but using the expression rather than a hard-coded 1.8 V is essential so that the formula follows the supply at each voltage corner.
- **Current measurement:**&#8203; the `it` function must be applied to the *pin of the supply-sensing instance* in the schematic, not to a net or a waveform; the instance name in the expression (e.g., /V6/PLUS versus the textbook's /V1/PLUS) must match the actual schematic.

### 4.4 Corner setup and result scoring

ADE XL corners were defined by importing the three model files into each of five corners and selecting the matching process section (ss/sf/tt/fs/ff) plus resistor and MIM sections; temperature was swept −40/20/80 °C and AVDD 1.71/1.8/1.89 V. Each corner's result cell contains four rows in order: ENOB, THD, power, precision. I scored each of the 45 corners with a script against all three Table 2.2 criteria rather than by eye, then cross-validated by recomputing each table's Min and Max. This caught one real error: the mode 3 power maximum was reported as 37.63 mW because the summary formula's range omitted the last three corners; the true maximum was 40.43 mW. The underlying data were correct — only the summary range was wrong.

---

## 5. Results and Their Interpretation

### 5.1 Amplifier

Measured DC operating points after tuning: first-stage output 638 mV, second-stage output 900 mV, all devices in saturation. Measured AC response: **82.4368 dB, 529.13 MHz GBW, 65.72° phase margin**, against textbook targets 82.4 dB / 528 MHz / 66°. A 100 ns transient examined at 50 ns (per Professor Chio's instruction) confirmed that every device remained in saturation under dynamic operation, with the bias voltages stable even though the input nodes moved to their time-varying values.

### 5.2 Three modes and the corner tables

Nominal performance is given in Section 3.6. Across 45 corners the dynamic metrics are healthy (ENOB roughly 9.2–14.7 bit; THD down to about −95 dB in fast corners), and the dominant failure mechanism is power. The manufacturing-relevant trend is clean and monotonic: within a process corner, power rises with voltage and temperature; across corners it increases from SS through SF, TT, FS to FF, exactly as expected from device drive current. Precision fails preferentially at slow-process/low-temperature corners. These are documented as physical root causes, not waived.

### 5.3 Agreement with the textbook and its limits

Corner-by-corner power matched the textbook to a few tenths of a milliwatt, confirming that the circuit and its parametrization were correct. THD in modes 2 and 3 initially ran 4–6 dB worse; correcting the NOT inverter width to the textbook's 13.5 µm closed most of this gap. Where the textbook's own table fails Table 2.2 — for example, an SS corner with THD near −57.7 dB — I reproduced that failure rather than silently "improving" it; this is precisely the honesty that Professor Chio's delivery standard requires.

### 5.4 What is not yet done

Two honest limitations remain. First, the Vos/CMRR/PSRR half of the amplifier specification has not been measured; in particular, input offset requires Monte Carlo with **mismatch only**, which is a different analysis from the 45-corner process sweep and is the natural next step for explaining the remaining precision margin. Second, a rigorous small-signal characterization of the switched-capacitor CMFB loop would require PSS/PAC/PSTB rather than the single-instant `actimes` method. Neither limitation invalidates the delivered results; both are scoped as follow-on work.

---

## 6. Mentor's Requirements, Deadlines, and Group Practice

Professor Chio's requirements shaped the program as much as the technical material did:

- **Complete both textbooks and run the full Cadence flow**, with a hard checkpoint at mid-January 2027, followed by a winter-break circuit project.
- **Deliver a process-corner table** at the end: 5 corners × 3 temperatures × 3 voltages, scored against the quantitative targets, with a *specific circuit-level reason* for every failing corner. "SS fails" is not an acceptable explanation; one must identify the mechanism from the waveform.
- **Do not tune blindly.** Find the pattern, write it into a document, and pass it on. This rule — repeated in the lab and at every group meeting — is why this log records the debugging reasoning and not just the final numbers.
- **Maintain a work log** with two columns, "difficulty encountered" and "how it was solved," never left blank. I kept a progress spreadsheet and an illustrated simulation record; he reviewed and approved both.
- **Group etiquette:**&#8203; weekly group meetings; after three attendances, present a technical report; leaving early counts as a partial absence and must be made up within a week; bring schematics and waveforms to every presentation, mark progress red/green/blue, and always close with a restatement of next steps and a schedule.
- **Methodological discipline emphasized in group meetings and a recorded laboratory lecture:**&#8203; think globally rather than trusting a single-point simulation; validate an idea with an ideal model before building transistors; know the theoretical tolerance before adjusting a device; and recognize that "integrated circuit design = mathematics + process" — an ideal simulation and a real chip are separated by physical effects that must be understood, not assumed away.

The broader group context is a 32-channel time-interleaved ADC platform targeting multi-gigasample rates, with time-domain ADC, TDC, SAR front-ends, and calibration as active branches. Several of the mistakes made by senior students in group presentations — drawing conclusions from single-point simulations, adjusting layout without knowing the tolerable offset, presenting a slide with no specification or narrative — served as concrete negative examples while I prepared my own reports.

---

## 7. My Errors, Insights, Open Questions, and How I Changed Course

This is the most candid section of the log, and probably the most useful to me. In analog design the debugging history is often more instructive than the final schematic. I group the episodes by what they actually were — a mistake, an insight that clicked, a question that bothered me, or a change I adopted — because that is how I remember them.

1. **Error → insight: a book figure is not my result, and a DC point is not the whole story.** Early on I declared a stage complete while looking at the textbook's reference figure instead of my own simulation, and more than once I read a DC operating point at t = 0 as if it were the circuit's working point. Professor Chio corrected the second one in November: the DC point is a snapshot at time zero, whereas the real operating point of a clocked circuit must be read from a transient — for example at 50 ns of a 100 ns run. I applied it and confirmed that every device stayed in saturation under dynamic operation. The rule I keep now: a figure is a target until my own waveform says otherwise, and "where does the circuit actually sit at 50 ns?" is a question only a transient can answer.

2. **Error → insight: reading a waveform directionally wrong.** I twice concluded the bootstrapped switch had failed — once by mistaking a derived V_GS trace for the raw gate node, once by trusting a legend I had not read closely. In one session I even wrote down 932.52 mV from memory when the figure said 932.03 mV, and described a waveform that was visibly rising as a flat line. The fix is procedural rather than intellectual: enlarge and read every legend and marker literally, and decide "changing or constant" from the slope before writing the conclusion. Getting this wrong costs more than any circuit mistake, because it corrupts the evidence that everything else rests on.

3. **Question → resolution: which branch of an inverse problem is the real one?**&#8203; The precision expression contains an absolute value, so inverting it for the gain ratio r gives two solutions, 2 ± 2·2^(−p). I had quietly taken r < 2 and built a clipping explanation around it. The measured markers told a different story: V(in,pp,diff) = −499.7853 mV at 1.26987 µs and V(out,pp,diff) = −1.0013 V at 1.28 µs, giving r = 2.00346 > 2 and killing the hypothesis outright. I now enumerate every branch and let the waveform pick the physical one; I never default to "the usual case."

4. **Refinement: one clear definition for every parameter.** The draft textbook is not always consistent about what it calls a device width — a minor documentation issue, not a big deal — so I defined each variable by its function in my own circuit and used that definition everywhere: CWN/CWP for the CMOS complementary (TG) switches, K for the bootstrapped sampling transistor, WN/WP for the bootstrap auxiliary devices, Ln/Lp for the bias-mirror lengths, and W for the second-stage PMOS load. Once "sampling switch" was understood as a *function* that my circuit performs with a CMOS TG, the confusion simply disappeared. That is my way of working: name things by what they do, then hold the name fixed.

5. **Error → insight: testing a hypothesis on the wrong mode.** When I suspected the clock inverter width explained the THD gap to the textbook, I first tested it on mode 1 — whose THD was already excellent and which had a single failing corner — and nearly concluded the parameter did not matter. Re-running modes 2 and 3 at 13.5 µm changed the picture completely: THD improved by roughly 8 dB in nearly every corner. The lesson is general and I have applied it since: choose a test vehicle that is actually sensitive to the parameter you are studying.

6. **Error → insight: chasing digits the process cannot hold.** I had tuned the bias lengths to 2.5609 µm, quite pleased with the match, until Professor Chio pointed out that specifying four decimals is meaningless when lithography cannot resolve it — "if you can tune to four decimal places, you do not need a photolithography machine." I returned Ln/Lp to clean values (2.6 / 2.56 µm) and re-ran the corners. It is the same lesson as the corner table in miniature: numerical precision in a simulation is not the same thing as precision in silicon.

7. **Question → resolution: precision or ENOB?**&#8203; The book uses "precision" for two different quantities — a single-sample gain-ratio error and a SINAD-derived effective number of bits — and I conflated them. Working through the corner tables made the distinction concrete: precision = −log₂(|2 − V2/V1|/2) is a one-point error, while ENOB folds distortion and noise over the entire record. I now state which one I mean every time. I also learned to place the 1.08 mV clock-feedthrough step at P2's falling edge (930.95 → 932.03 mV) after the sampling instant, so it never enters the precision number.

8. **Error → insight: not forcing a result to agree.** Several times I caught myself wanting a number to "come out about the same" and nearly reported the expectation instead of the measurement — most sharply with the `actimes` AC experiment, whose result changed with the chosen instant. I stopped trying to make it match the standard 82.4 dB and recorded it honestly as a property of applying a single-instant small-signal analysis to a periodically time-varying loop. Only evidence supports a claim; when I do not know, I say so.

9. **Tool-level traps I climbed out of.** Forgetting the `symbol` view when placing an instance; mounting a model library twice, or not at all; writing pF where fF was meant; an ADE XL test whose tables were empty because the saved state was never loaded; `actimes` AC results named `tran-000_ac` and unreachable from the usual Direct Plot menu; and dividing two dB values instead of subtracting them. Each cost an afternoon once, and each is now written down with its symptom and its cure.

The thread through all of these is the one Professor Chio repeats: the space between an idealized calculation and a physical circuit is filled with details, and the only dependable way across is to read the evidence carefully, change one variable at a time, and write down exactly what happened.

---

## 8. Closing Reflection

By the end of November 2026 the foundation training was substantially complete. Starting from a single mathematical idea — that sampling replicates a spectrum — I had built a gain-of-two switched-capacitor amplifier from an ideal macro model all the way to a transistor-level, bias- and CMFB-stabilized, Miller-compensated circuit, verified it at its nominal operating point and across 45 process/voltage/temperature corners in three excitation modes, and reconciled my results with a textbook that itself contains errata and internal inconsistencies. The most transferable skills were not the specific circuit but the method: derive the relationship before simulating, let the waveform decide the branch, isolate one parameter, score against a written specification, and explain every failure at the level of a device or a mechanism. That is the standard I will carry into the next stage — a circuit project in the winter break, advanced training in ADC front-ends, and ultimately the design of a complete mixed-signal IC of my own.

---

### Appendix A — Parameter glossary

| Symbol | Physical meaning | Final value |
|---|---|---|
| CWN | NMOS width, CMOS complementary (TG) switch | 9.5 µm |
| CWP | PMOS width, CMOS complementary switch | na·CWN = 23.75 µm |
| K | Width of bootstrapped sampling transistor MS | 11.5 µm |
| WN / WP | Auxiliary NMOS/PMOS widths in bootstrap network | 4 µm / na·WN = 10 µm |
| Ln / Lp | Channel lengths of NMOS/PMOS bias-mirror tuning devices | 2.6 µm / 2.56 µm |
| W | Second-stage PMOS load width (sets 900 mV output) | 46.1 µm |
| NOTN / w1 | Width of self-built clock inverter devices | 13.5 µm |
| na | PMOS/NMOS mobility ratio, Wp/Wn | 2.5 |
| AVDD | Supply | 1.8 V (1.71/1.8/1.89 at corners) |
| C1 / C2 | Sampling / feedback capacitors | 400 fF / 200 fF |
| Cc / Rz | Miller capacitor / nulling resistor | 800 fF / from Eq. 5.7 |

### Appendix B — Key equations index

Eq. 3.1–3.6 sampling theorem; Eq. 4.1a–4.1d triode I–V and NMOS/PMOS on-resistance versus input level; Eq. 4.2–4.5 on-resistance, charge injection, clock feedthrough, kT/C noise; Eq. 4.6a–4.6b transmission-gate conductance and the mobility-ratio (na = 2.5) linearization condition; Eq. 4.7 / 4.7a bootstrapped on-resistance; Eq. 4.8 inverter drive strength; Eq. 5.1 gm/Id; Eq. 5.2 fT·gm/Id; Eq. 5.3–5.6 Miller theorem; Eq. 5.7 nulling resistor; Eq. 5.8–5.10 two-stage gain, folded-cascode gain, poles/zeros and GBW; Eq. 5.11 differential/common-mode definitions; Eq. 5.12 offset, CMRR and PSRR; Eq. 6.25 slew symmetry. Additional working equations: SC gain V(out,diff) = (C1/C2)·V(in,diff) + (Vrefp − Vrefn); kT/C capacitor bound; precision = −log₂(|2 − V2/V1|/2); power = |average(clip(I_VDD))·VDD|.

### Appendix C — Simulation logs

<img width="1578" height="976" alt="2ea7b2901c71771c6e4e4ca80164ebbe" src="https://github.com/user-attachments/assets/a3a706c7-c238-4556-ab7e-45698d23bae0" />

<img width="2358" height="1080" alt="d0cf52b870eca27b3e92698ff3f6cf8b" src="https://github.com/user-attachments/assets/ea233fe1-6e4a-43cd-8e69-8e6a1ba325ee" />

<img width="2066" height="134" alt="3249af9e8fc4eb3c154f241b4c4b0d00" src="https://github.com/user-attachments/assets/42567ccd-a5d5-4bdf-9a0e-ac35d0849f7c" />

<img width="2006" height="136" alt="c5cd9aa9f25e70d9db15c2a59b3412fc" src="https://github.com/user-attachments/assets/2059bb0a-3c22-4876-92e0-3d37ca525df4" />

<img width="242" height="130" alt="53e0b03e44ab5aea15bb4d59a8c3360e" src="https://github.com/user-attachments/assets/62f66d4e-8ce6-4ae7-a90d-4331d30eab1c" />

<img width="2074" height="138" alt="a29cc5cce8daae4c64205bf9a01dae11" src="https://github.com/user-attachments/assets/94ae5d93-ed1c-473c-9549-82b09711bffa" />

<img width="2008" height="132" alt="6206b1d2a046fdb5e847ab367d20b8f0" src="https://github.com/user-attachments/assets/0a774e25-d3d3-4bc9-9198-94c34c7d2834" />

<img width="244" height="132" alt="6d5bc9ab76b3cda929d1628a5cbcce24" src="https://github.com/user-attachments/assets/73d0c4b6-b971-4311-b2a7-fdd5b9b82399" />

<img width="2072" height="136" alt="050fa07905270846786a3c294f69edfb" src="https://github.com/user-attachments/assets/c1dc1d29-4486-43d8-b208-42d79d355900" />

<img width="2010" height="132" alt="08e7b4f914fb502bdacfb905706b787c" src="https://github.com/user-attachments/assets/c1f7b26e-360b-40cf-81c3-b2f2117874ad" />

<img width="252" height="134" alt="9cec0a9a8f6575d3670aa606f430b934" src="https://github.com/user-attachments/assets/e75d2a32-e8d7-48e2-ab4a-275c42bda019" />






