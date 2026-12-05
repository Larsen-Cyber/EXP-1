## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | B Kevin Larsen | **Reg. No.:** | 26001563 |
|---|---|---|---|
| **Date:** | 5.12.2026 | **Batch / Section:** | 19EE305 |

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

<img width="1302" height="1020" alt="WhatsApp Image 2026-12-05 at 23 37 43" src="https://github.com/user-attachments/assets/986b7b8f-daee-459e-b23f-4fac6a1f34a2" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1325" alt="WhatsApp Image 2026-12-05 at 23 42 02" src="https://github.com/user-attachments/assets/fd7df10a-9540-4cd6-91ec-50da289ae8c1" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1032" height="577" alt="Screenshot 2026-12-05 234504" src="https://github.com/user-attachments/assets/d76e42cf-fb87-4265-bfe2-0dd6c51eec6a" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1042" height="560" alt="Screenshot 2026-12-05 234531" src="https://github.com/user-attachments/assets/53255682-c107-4ac3-a427-4dd83c22c4c4" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |  |  |  | | |
| Practical | | | | | |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | | | | | | |
| Practical | | | | | | |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="1530" height="1086" alt="WhatsApp Image 2026-12-05 at 23 47 42" src="https://github.com/user-attachments/assets/c41a91f9-6c61-44a9-9a5b-d9e990585841" />
<img width="1530" height="474" alt="WhatsApp Image 2026-12-05 at 23 47 43" src="https://github.com/user-attachments/assets/1b56b34d-405e-41ac-817f-a04c07abb12e" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1530" height="474" alt="WhatsApp Image 2026-12-05 at 23 47 43" src="https://github.com/user-attachments/assets/34a85aa2-3adf-49f0-b391-19d34995333b" />
<img width="1530" height="1086" alt="WhatsApp Image 2026-12-05 at 23 47 42" src="https://github.com/user-attachments/assets/4167d51f-ed94-4dba-b0aa-42520573d289" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
