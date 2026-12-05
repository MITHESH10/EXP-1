## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | MITHESH K | **Reg. No.:** | 26011015 |
|---|---|---|---|
| **Date:** | 4/12/26 | **Batch / Section:** | 260DJ084 |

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

<img width="1021" height="775" alt="image" src="https://github.com/user-attachments/assets/c2153bd7-6629-4090-be3e-2c9abd596b27" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1101" height="865" alt="image" src="https://github.com/user-attachments/assets/f4b7f174-664b-4c3f-9424-b5701664e6ba" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1021" height="705" alt="image" src="https://github.com/user-attachments/assets/61d95d22-3ba9-4526-8bb3-132f4b5710c1" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1021" height="705" alt="image" src="https://github.com/user-attachments/assets/9a6131f1-2b8b-48d8-b719-3e97d8b2fbe4" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoretical | 100 | 16.68 | 27.8 | 55.6 | 100.05 |
| Practical | 100 | 16.7 | 27.8 | 55.5 | 100 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoretical | 100 | 52.63 | -1.48 | 1.85 | 0.56 | 52.63 |
| Practical | 100 | 52.6 | 1.58 | 1.05 | 0.53 | 52.6 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1111" height="722" alt="WhatsApp Image 2026-12-05 at 19 38 23" src="https://github.com/user-attachments/assets/dfc08a26-46e6-4d69-ab77-f7dac6df5a52" />

<img width="1600" height="891" alt="WhatsApp Image 2026-12-05 at 19 38 23 (2)" src="https://github.com/user-attachments/assets/a0ded67f-5c43-4337-afd4-425f4ab0f399" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1515" height="1135" alt="WhatsApp Image 2026-12-05 at 19 38 23 (3)" src="https://github.com/user-attachments/assets/68652ba0-8b41-4d77-bae7-73647f7731f5" />

<img width="1160" height="984" alt="WhatsApp Image 2026-12-05 at 19 38 23 (1)" src="https://github.com/user-attachments/assets/33780334-44a5-4273-8f6c-2662cf11493f" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
