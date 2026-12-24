#  Currently re-designing a 4 layer PCB custom STM32 control board for an exoskeleton suit (will update with photos of schematic etc once finished re-reviewing)
# Designed and soldered a 2 layer SpO2 board:  [Demo of Finished Board](https://www.youtube.com/watch?v=K24WZkgVXxo)
# WARG LDO Regulator

A compact linear-regulator PCB designed in Altium Designer for the Waterloo Aerial Robotics Group (WARG) aerial vehicle electronics.

## Design overview

The board takes a nominal **6.1 V input** and provides a **5 V regulated output**. The schematic shows a TLV6050DBZR regulator, with 1 µF, 25 V X7R capacitors on the input and output for bypassing.

### Schematic

![LDO regulator schematic](images/schematic.png)

The input and output are brought out on three-pin connectors:

| Connector | Pin 1 | Pin 2 | Pin 3 |
| --- | --- | --- | --- |
| J1 — Input | +6.1 V | GND | Not connected |
| J2 — Output | +5 V | GND | Not connected |

## PCB

The design includes a routed PCB layout and a 3D board view. The layout places the regulator and its input/output capacitors between the input and output connectors.

**PCB layout**

![LDO PCB layout](images/pcb-layout.png)

**3D board view**

![LDO PCB 3D view](images/pcb-3d-view.png)

## Design files

The schematic and PCB were created in Altium Designer. The provided schematic, layout, and 3D view are included in the [`images/`](images/) folder. The editable Altium project/source files are not currently included.

## Notes

The voltages and component values above are taken from the provided schematic. Confirm the regulator's operating limits, thermal performance, PCB clearances, and output behavior against the final design files and hardware before integrating the board into an aircraft. No bench-test results are documented here.
