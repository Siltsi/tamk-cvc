# TAMK Component Value Checker

## TEAM25  

**Members**  
- ([Henri Vauhkonen](https://github.com/henrivauhkonen))
- ([Tomi Tienhaara](https://github.com/TomiTien))
- ([Totti Sillanpää](https://github.com/Siltsi))
- ([Victor Stén](https://github.com/Viggetin))

## About  

This repository contains the **Component Value Checker**, a laboratory device developed as part of the **TAMK Summer Training 2026**.

The device automatically identifies and measures resistors, capacitors, and diodes, helping students sort electronic components into their correct storage locations.

All custom PCBs were designed using **KiCad**.

## The device

### Hardware

The hardware is built around an STM32 Nucleo-L432KC development board and consists of dedicated measurement circuits for resistors, capacitors, and diodes. All measurements are performed through a shared ZIF test socket, with two reed relays switching between the measurement circuits.

- **Resistance measurement:** Uses a voltage divider for 20 Ω–10 MΩ and a constant current for low resistances (0 Ω–20 Ω).
- **Capacitance measurement:** Uses an LMC555 timer to measure capacitance based on signal frequency.
- **Diode measurement:** Measures forward voltage and detects polarity using a voltage divider circuit.
- **Display:** An Elecrow DIS25400R SPI display shows the measurement results.

### Case

To be added...

### Firmware

To be added...

### Images

![A rendered image of the pcb](docs/images/assembled_pcb_render.png)

## Status

The hardware is functional. Firmware development and measurement calibration are ongoing. The enclosure design is also still in progress.