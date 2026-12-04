## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Vigneshwar E  | **Reg. No.:** | 26014344 |
|---|---|---|---|
| **Date:** |4-12 | **Batch / Section:** | 26ODJ084|

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="581" height="482" alt="{8C111D0A-0998-4A14-87FE-4C0FE85D7DF6}" src="https://github.com/user-attachments/assets/172a5c86-9c25-4282-8744-72e34fffe7b0" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="583" height="523" alt="{824EB51F-CF3B-4A72-A7B3-A959ECEA3997}" src="https://github.com/user-attachments/assets/9110ab23-ea6f-403d-91e9-007077c31eba" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1059" height="553" alt="Screenshot 2026-12-03 150914" src="https://github.com/user-attachments/assets/4e5d26ba-d419-4b22-aec6-3b4bd0320033" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1044" height="555" alt="Screenshot 2026-12-03 150933" src="https://github.com/user-attachments/assets/96922657-645d-4a68-bf4f-52bffd59dc94" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.68 | 27.28 | 55.6 | 100 |
| Practical | 100 | 16.7 | 27.8 | 55.6 | 100.1 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 52.63 | -1.48 | 1.85 | 0.56 | 52.63 | 
| Practical | 100 | 52.6 | 1.58 | 1.05 | 0.53 | 52.6 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="571" height="445" alt="{ED3F7AAA-AE55-4DC4-9190-B55D462B5DBA}" src="https://github.com/user-attachments/assets/b7d6e96f-8ca1-461c-a58c-184dff5166cc" />
<img width="555" height="163" alt="{F6A3B350-010C-45C5-8ADF-B871152C4F16}" src="https://github.com/user-attachments/assets/47636c5d-054a-4954-85af-8d77e6197633" />






**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="569" height="564" alt="{564ED3D7-1131-4C7F-8BD2-93520098F09D}" src="https://github.com/user-attachments/assets/90a6b3c7-a9be-4bdf-aefa-ffe2a45e7977" />
<img width="490" height="387" alt="{6335E4BD-BA3E-464B-9E30-912CD6DC4812}" src="https://github.com/user-attachments/assets/eb09ff0f-76cc-450e-a56b-22f1709aa120" />



**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
