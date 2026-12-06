# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |Tharun.R | **Reg. No.:** | 26016280|
|---|---|---|---|
| **Date:** |05/12/2026 | **Batch / Section:** |19EE305 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1280" height="848" alt="WhatsApp Image 2026-12-06 at 12 01 01 PM" src="https://github.com/user-attachments/assets/2aba6476-2465-45c1-a406-8f4949965f2a" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1280" height="820" alt="WhatsApp Image 2026-12-06 at 11 59 28 AM" src="https://github.com/user-attachments/assets/e2283b17-7be8-43de-a74f-bb68465938bd" />
*

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="593" height="256" alt="image" src="https://github.com/user-attachments/assets/a034f627-881e-481b-9a95-15b3642d6792" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="577" height="253" alt="image" src="https://github.com/user-attachments/assets/57c2bc98-b3e7-4cae-a33a-2c76aea1567b" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ___100_____ Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |- | -|
| 2 |12|5.14 |
| 3 |13|5.16 |
| 4 | 14|5.17 |
| 5 | 15|5.17 |
| 6 | 16|5.18 |
| 7 |17 | 5.19|


### B. Load regulation (Vin = __17______ V, constant; VNL = ____5.20____ V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100 | 5.19|
| 2 | 200|5.20|
| 3 |300 |5.20 |
| 4 |400 | 5.20|
| 5 |500 |5.20 |
| 6 | 600|5.21 |


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1280" height="336" alt="WhatsApp Image 2026-12-06 at 12 05 22 PM" src="https://github.com/user-attachments/assets/89d96dfd-d5d9-413f-a7c1-35cf4bda66f1" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1280" height="402" alt="WhatsApp Image 2026-12-06 at 12 02 22 PM" src="https://github.com/user-attachments/assets/8107ff80-ea6d-4fb9-8cf1-696dcbcc657b" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
