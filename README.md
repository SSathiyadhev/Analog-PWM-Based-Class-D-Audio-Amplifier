# Analog PWM-Based Class-D Audio Amplifier

## Introduction

This project focuses on the design and simulation of an analog PWM-based Class-D audio amplifier using an H-bridge output stage. The system processes an input audio signal through two active bandpass-filter stages, combines their outputs, converts the resulting signal into a differential pair, and uses PWM modulation to control the H-bridge output stage.

The design consists of six functional blocks:

1. **Bandpass Filter:** Provides two frequency-selective paths with different centre frequencies.
2. **Adder:** Combines the outputs of the two bandpass-filter stages.
3. **Single-Ended to Differential Converter:** Generates two signals with equal amplitudes and opposite phases.
4. **Wave Generator:** Generates the triangular carrier waveform required for PWM modulation.
5. **PWM Modulator:** Compares the differential signals with the triangular carrier to generate two PWM outputs.
6. **H-Bridge Driver:** Converts the PWM signals into switching outputs for the speaker.

![Overall System Block Diagram](Overall_Block_Diagram.png)

Each block was designed and evaluated individually using circuit analysis and LTspice simulations. Hardware implementation and testing were carried out for the first five blocks, while the H-bridge driver was evaluated through simulation.

The project focuses on analog signal processing, active filtering, PWM generation, transistor switching, and the integration of these circuits into an audio amplifier architecture.

---

## 1. Wave Generator

The wave generator consists of an integrator and a Schmitt trigger connected in a feedback configuration. It generates triangular and square waveforms simultaneously.

### 1.1 Circuit Design

The circuit uses two MCP6001 op-amp stages:
- **Integrator:** Generates the triangular waveform.
- **Schmitt trigger:** Generates the square waveform and controls the oscillation.

![Wave Generator Circuit](Block_1_Wave_Generator/Circuit_Diagram.png)

### 1.2 Design Equations

**Triangle Wave Peak-to-Peak Voltage**

$$
V_{pp}=2\left(\frac{R_2}{R_3}\right)V_{cm}
$$

**Oscillation Frequency**

$$
f_{osc}=\frac{R_3}{4R_2R_1C_1}
$$

### 1.3 Component Calculations and Selection

The required design targets were:
- Supply voltage: 5 V
- Reference voltage: 2.5 V
- Triangle peak-to-peak voltage: 1 V
- Oscillation frequency: 5 kHz

**Theoretical component values:**

| Component | Calculated value |
|---|---:|
| R1 | 1 MΩ |
| R2 | 40 kΩ |
| R3 | 200 kΩ |
| C1 | 250 pF |

**Standard component values selected:**

| Component | Selected value |
|---|---:|
| R1 | 1 MΩ |
| R2 | 47 kΩ |
| R3 | 220 kΩ |
| C1 | 220 pF |

Using the selected component values, the expected theoretical outputs are:

$$
V_{pp}=2\left(\frac{47}{220}\right)(2.5)
\approx 1.068\,V
$$

$$
f_{osc}=
\frac{220\,k\Omega}
{4(47\,k\Omega)(1\,M\Omega)(220\,pF)}
\approx 5.32\,kHz
$$

**Detailed design calculations:** [Wave Generator Design Calculations](Block_1_Wave_Generator/Design_Calculations.pdf)

### 1.4 Simulation Results

![Wave Generator LTspice Output](Block_1_Wave_Generator/Simulation_Output.png)

The simulation demonstrates the generation of triangular and square waveforms.

### 1.5 Hardware Implementation

The circuit was assembled on a breadboard and tested using the ADALM1000.

![Wave Generator Hardware](Block_1_Wave_Generator/Hardware.png)

The output waveforms were observed using Pixelpulse2.

![Wave Generator Hardware Output](Block_1_Wave_Generator/Hardware_Output.png)

---

## 2. Single-Ended to Differential Converter

This block converts a single-ended AC input into two equal-amplitude signals with opposite phases, while maintaining a common-mode voltage of 2.5 V.

### 2.1 Circuit Design

The circuit uses an AC-coupling capacitor followed by an inverting amplifier. The capacitor removes the DC component of the input, while the amplifier generates the inverted signal.

![Single-Ended to Differential Converter Circuit](Block_2_Single_Ended_to_Differential/Circuit_Diagram.png)

### 2.2 Design Equations

**Output of the Non-Inverting Signal Path**

$$
V_{in-a+}=V_{cm}+
\frac{2\pi fRC}{\sqrt{(2\pi fRC)^2+1}}
A\sin\left(2\pi ft+\tan^{-1}\left(\frac{1}{2\pi fRC}\right)\right)
$$

**Output of the Inverting Signal Path**

$$
V_{in-a-}=V_{cm}-
\frac{2\pi fRC}{\sqrt{(2\pi fRC)^2+1}}
A\sin\left(2\pi ft+\tan^{-1}\left(\frac{1}{2\pi fRC}\right)\right)
$$

**Common-Mode Voltage**

$$
V_{cm}=2.5\,V
$$

### 2.3 Component Selection

The input signal parameters are:

- DC offset: 2.5 V
- AC amplitude: 0.5 V
- Input frequency: 312.5 Hz

Selected component values:

| Component | Selected value |
|---|---:|
| C2 | 100 µF |
| R4 | 1 kΩ |
| R5 | 1 kΩ |

The circuit uses an MCP6001 op-amp.

**Detailed design calculations:** [Single-Ended to Differential Converter Design Calculations](Block_2_Single_Ended_to_Differential/Design_Calculations.pdf)

### 2.4 Simulation Results

![Single-Ended to Differential Converter Simulation](Block_2_Single_Ended_to_Differential/Simulation_Output.png)

### 2.5 Hardware Results

Output of Vin-

![Single-Ended to Differential Converter Hardware](Block_2_Single_Ended_to_Differential/Hardware_Output_1.png)

Output of Vin+

![Single-Ended to Differential Converter Hardware](Block_2_Single_Ended_to_Differential/Hardware_Output_2.png)

---

## 3. PWM Modulator

The PWM modulator compares the differential input signals with a triangular carrier waveform to generate two complementary PWM signals.

### 3.1 Circuit Design

The circuit uses two comparator stages. Each comparator receives one of the differential input signals and the common triangular carrier waveform.

![PWM Modulator Circuit](Block_3_PWM_Modulator/Circuit_Diagram.png)

### 3.2 Design Equations

**Duty Cycle**

$$
D=\frac{V_{in}-V_{\min}}{V_{\max}-V_{\min}}
$$

For the two PWM channels:

$$
D_p\propto V_{in-a+}
$$

$$
D_n\propto V_{in-a-}
$$

**PWM Average Output Voltages**

$$
V_{pwm-p}=V_{pp}D_p
$$

$$
V_{pwm-n}=V_{pp}D_n
$$

**Differential Average Output**

$$
V_{avg(diff)}=V_{pp}(D_p-D_n)
$$

Since the two input signals are differential:

$$
D_p-D_n\propto 2V_{in-ac}
$$

**Differential Voltage Gain**

$$
Gain(AV)=\frac{2V_{pp}}{V_{ramp(pp)}}
$$

### 3.3 Component Selection

The PWM carrier frequency and comparator circuit were designed using the triangular waveform generated by Block 1.

Selected comparator pull-up resistor values:

| Component | Selected value |
|---|---:|
| R6 | 4.7 kΩ |
| R7 | 4.7 kΩ |

The comparator implementation uses the LM339A.

**Detailed design calculations:** [PWM Modulator Design Calculations](Block_3_PWM_Modulator/Design_Calculations.pdf)

### 3.4 Simulation Results

![PWM Modulator Simulation](Block_3_PWM_Modulator/Simulation_Output.png)

### 3.5 Hardware Results

Output of Vpwm_p

![PWM Modulator Hardware](Block_3_PWM_Modulator/Hardware_Output_1.png)

Output of Vpwm_n

![PWM Modulator Hardware](Block_3_PWM_Modulator/Hardware_Output_2.png)

---

## 4. Bandpass Filter

The bandpass filter consists of two active bandpass-filter stages designed to operate at different centre frequencies. Both stages use the same circuit topology, with different component values to obtain their respective frequency responses.

### 4.1 Circuit Design

Each stage uses an op-amp-based active bandpass-filter configuration. The two filters operate independently and produce separate outputs.

- **BP1:** Designed for a centre frequency of approximately 158 Hz.
- **BP2:** Designed for a centre frequency of approximately 632 Hz.

![Bandpass Filter Circuit](Block_4_Bandpass_Filter/Circuit_Diagram.png)

### 4.2 Design Equations

**Transfer Function**

$$
\frac{V_o(s)}{V_{in}(s)}
=
A_0
\frac{\frac{s}{\omega_p Q_p}}
{1+\frac{s}{\omega_p Q_p}+\frac{s^2}{\omega_p^2}}
$$

**Midband Gain**

$$
A_0=-\frac{R_2}{2R_1}
$$

**Centre Angular Frequency**

$$
\omega_p=
\sqrt{\frac{R_1+R_3}
{C^2R_1R_2R_3}}
$$

**Quality Factor**

$$
Q_p=
\frac{1}{2}
\sqrt{\frac{R_2(R_1+R_3)}
{R_1R_3}}
$$

**Centre Frequency**

$$
f_p=\frac{\omega_p}{2\pi}
$$

### 4.3 Component Calculations and Selection

The two filters were designed for different centre frequencies while maintaining approximately unity midband gain.

**BP1 – Lower Frequency Filter**

Design target:
- Centre frequency: approximately 158.2 Hz
- Midband gain: -1

Selected component values:

| Component | Selected value |
|---|---:|
| C7 | 100 nF |
| C8 | 100 nF |
| R14 | 200 kΩ |
| R15 | 510 Ω |
| R16 | 100 kΩ |

Calculated performance using the selected values:

| Parameter | Value |
|---|---:|
| Midband gain ($A_0$) | -1 |
| Centre frequency ($f_p$) | 158 Hz |
| Quality factor ($Q_p$) | 9.93 |

**BP2 – Higher Frequency Filter**

Design target:
- Centre frequency: approximately 632 Hz
- Midband gain: -1

Selected component values:

| Component | Selected value |
|---|---:|
| C9 | 33 nF |
| C10 | 33 nF |
| R17 | 150 kΩ |
| R19 | 390 Ω |
| R18 | 75 kΩ |

Calculated performance using the selected values:

| Parameter | Value |
|---|---:|
| Midband gain ($A_0$) | -1 |
| Centre frequency ($f_p$) | 612 Hz |
| Quality factor ($Q_p$) | 9.83 |

**Detailed design calculations:** [Bandpass Filter Design Calculations](Block_4_Bandpass_Filter/Design_Calculations.pdf)

### 4.4 Simulation Results

The two bandpass-filter stages were simulated in LTspice to observe their frequency-selective behaviour.

**Output – 632Hz**

![Bandpass Filter Simulation Output](Block_4_Bandpass_Filter/Simulation_Output_BP1.png)

**Output – 158Hz**

![Bandpass Filter Simulation Output](Block_4_Bandpass_Filter/Simulation_Output_BP2.png)

**Bode Plot – BP1**

![BP1 Bode Plot](Block_4_Bandpass_Filter/Bode_Plot_BP1.png)

**Bode Plot – BP2**

![BP2 Bode Plot](Block_4_Bandpass_Filter/Bode_Plot_BP2.png)

The Bode plots illustrate the frequency response of each filter, showing its passband and centre-frequency characteristics.

### 4.5 Hardware Implementation

The bandpass-filter circuit was assembled on a breadboard for practical testing.

![Bandpass Filter Hardware](Block_4_Bandpass_Filter/Hardware.png)

The hardware output was observed using the measurement setup.

![Bandpass Filter Hardware Output](Block_4_Bandpass_Filter/Hardware_Output.png)

---

## 5. Adder

The adder combines the outputs of the two bandpass filters using an inverting summing amplifier. The circuit operates around a 2.5 V reference and combines the AC components of both filter outputs.

### 5.1 Circuit Design

The circuit uses an op-amp-based inverting summing configuration. The outputs of the two bandpass filters are connected to the inverting input through individual resistors. A feedback resistor determines the summing gain, while the non-inverting input is connected to the 2.5 V reference.

![Adder Circuit](Block_5_Adder/Circuit_Diagram.png)

### 5.2 Design Equations

**Virtual Ground Reference**

$$
V_-=V_{cm}=2.5\,V
$$

**General Output Equation**

$$
V_{out}-V_{cm}
=
-\frac{R_{20}}{R_{21}}(V_{BP1}-V_{cm})
-\frac{R_{20}}{R_{22}}(V_{BP2}-V_{cm})
$$

For equal resistor values:

$$
R_{20}=R_{21}=R_{22}
$$

$$
V_{out}-V_{cm}
=
-[(V_{BP1}-V_{cm})+(V_{BP2}-V_{cm})]
$$

Therefore, the AC components of the two inputs are added with inversion, while the output retains the 2.5 V common-mode reference.

### 5.3 Component Selection

The circuit uses equal resistor values to obtain unity gain for each input.

Selected component values:

| Component | Selected value |
|---|---:|
| R20 (Feedback) | 1 kΩ |
| R21 (Input 1) | 1 kΩ |
| R22 (Input 2) | 1 kΩ |

Reference voltage: 2.5 V

**Detailed design calculations:** [Adder Design Calculations](Block_5_Adder/Design_Calculations.pdf)

### 5.4 Simulation Results

**Output with 1 V Input Amplitude**

![Adder Simulation – 1 V Amplitude](Block_5_Adder/Simulation_Output_1V.png)

**Output with Reduced Input Amplitude**

![Adder Simulation – Reduced Amplitude](Block_5_Adder/Simulation_Output_Reduced_Amplitude.png)

**Output with 158 Hz Input**

![Adder Simulation – 158 Hz](Block_5_Adder/Simulation_Output_158Hz.png)

**Output with 632 Hz Input**

![Adder Simulation – 632 Hz](Block_5_Adder/Simulation_Output_632Hz.png)

**Bode plot**

![Adder Simulation – Bode](Block_5_Adder/Simulation_Output_Bode.png)

The simulations demonstrate the summing operation with different input amplitudes and frequencies, including the outputs from the two bandpass-filter stages and the Bode plot.

### 5.5 Hardware Implementation

The adder circuit was assembled on a breadboard and tested using the ADALM1000.

![Adder Hardware](Block_5_Adder/Hardware.png)

The output waveform was observed for the freequency 632Hz.

![Adder Hardware Output](Block_5_Adder/Hardware_Output.png)

---

## 6. H-Bridge Driver

The H-bridge driver converts the two PWM signals generated by the PWM modulator into switching signals for the output stages. It consists of two non-overlap generators and two half-bridge driver stages. The non-overlap generators provide complementary control signals with a delay between switching transitions to help prevent simultaneous conduction of the high-side and low-side transistors.

### 6.1 Circuit Design

The circuit consists of two identical driver sections:

- **Non-Overlap Generator 1:** Generates the Q1 and Q1_not control signals from the positive PWM input.
- **Non-Overlap Generator 2:** Generates the Q2 and Q2_not control signals from the negative PWM input.
- **Half-Bridge Driver 1:** Uses a PNP high-side transistor and an NPN low-side transistor to generate Vout_p.
- **Half-Bridge Driver 2:** Uses a PNP high-side transistor and an NPN low-side transistor to generate Vout_n.

![H-Bridge Driver Circuit](Block_6_H_Bridge_Driver/Circuit_Diagram.png)

### 6.2 Design Equations

**Non-Overlap Timing**

The capacitors in the non-overlap generator introduce switching delays at the logic outputs. The approximate RC time constant is:

$$
\tau=R_{\text{eq}}C
$$

where:

- $R_{\text{eq}}$ is the effective output resistance of the logic stage.
- $C$ is the connected timing capacitor.

The timing capacitors used in the two non-overlap generators are:

$$
C_3=C_4=C_5=C_6=10\,nF
$$

The actual non-overlap time depends on the logic-stage output characteristics and switching thresholds.

**BJT Base Current**

The half-bridge driver uses base resistors to limit the base current of the switching transistors.

For the NPN low-side transistor:

$$
I_{B,NPN}\approx
\frac{V_{\text{drive}}-V_{BE}}{R_B}
$$

For the PNP high-side transistor:

$$
I_{B,PNP}\approx
\frac{V_{CC}-V_{\text{drive}}-|V_{BE}|}{R_B}
$$

where $R_B$ is the base resistor and $V_{BE}$ is the base-emitter voltage.

**Half-Bridge Output Voltage**

The output switches between the supply rails depending on which transistor is conducting:

$$
V_{\text{out}}\approx
\begin{cases}
V_{CC}, & \text{High-side transistor ON}\\
0, & \text{Low-side transistor ON}
\end{cases}
$$

### 6.3 Component Selection

The circuit uses two identical non-overlap generator and half-bridge driver sections.

**Non-Overlap Generator Components**

| Component | Selected value |
|---|---:|
| C3 | 10 nF |
| C4 | 10 nF |
| C5 | 10 nF |
| C6 | 10 nF |

**Half-Bridge Driver Components**

| Component | Selected value |
|---|---:|
| R8 | 10 kΩ |
| R9 | 10 kΩ |
| R10 | 10 kΩ |
| R11 | 10 kΩ |

The output stages use PNP and NPN bipolar junction transistors. The driver supply voltage is 5 V.

### 6.4 Simulation Results

![H-Bridge Driver Simulation Output](Block_6_H_Bridge_Driver/Simulation_Output_1.png)

![H-Bridge Driver Simulation Output](Block_6_H_Bridge_Driver/Simulation_Output_2.png)

The simulation is used to observe the switching behaviour of the two half-bridge outputs and the operation of the non-overlap control signals.

---

## Conclusion

The project involved the design and evaluation of a six-block PWM-based audio amplifier architecture.

The wave generator, single-ended to differential converter, PWM modulator, bandpass filters, and adder were assembled and tested using practical hardware setups. Their operation was also studied through LTspice simulations.

The H-bridge driver was designed using non-overlap generation circuits and complementary BJT half-bridge stages. Its switching behaviour was evaluated through simulation.

This project provided practical experience in analog circuit design, active filtering, signal conditioning, PWM modulation, transistor switching, and circuit simulation. It also demonstrated how individual analog and switching blocks can be integrated into a larger signal-processing system.