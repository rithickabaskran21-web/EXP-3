## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** |RITHICKA B| **Reg. No.:** |26015841 |
|---|---|---|---|
| **Date:** |5\12\26 | **Batch / Section:** |260DJ08/4 |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram
<img width="1599" height="899" alt="B3" src="https://github.com/user-attachments/assets/82d40cdd-3a31-464a-a10e-11ecdc1b7a02" />

**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*
<img width="1599" height="899" alt="BEE3" src="https://github.com/user-attachments/assets/2031bd5b-68b4-4ce1-b6cb-13d36203a48d" />

## B. CROSS CONNECTION

### Circuit diagram
<img width="1599" height="899" alt="BE3" src="https://github.com/user-attachments/assets/3b38b4aa-f451-480b-849a-dbb25457616c" />

**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

<img width="1600" height="1468" alt="WhatsApp Image 2026-12-05 at 8 32 02 PM" src="https://github.com/user-attachments/assets/cce1f468-101a-46bf-a0f7-d72ba15b48bd" />

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation
<img width="853" height="462" alt="Screenshot 2026-12-05 201934" src="https://github.com/user-attachments/assets/b6e64da6-5956-43ce-a525-925cedd1781f" />

**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation
<img width="947" height="453" alt="Screenshot 2026-12-05 202102" src="https://github.com/user-attachments/assets/d7e297f0-e0fc-413d-99b9-888aa6cec05c" />

**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
