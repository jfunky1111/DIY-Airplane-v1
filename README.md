# DIY-Airplane-v1

<img width="973" height="400" alt="Screenshot 2026-12-19 114957" src="https://github.com/user-attachments/assets/ad5f5d94-7474-44d3-9600-7b57e3181b78" />


I have made many attempts to create some type of flying thing before, and they always failed because of a low budget. This is my first try that actually holds some promise. I will be creating a flight controller from scratch using JLCPCB and LCSC.

## Overview

This project contains:

1. A custom flight controller board running two 8520 brushed coreless motors. It is built around a Seeed Studio XIAO ESP32-C3 and uses MOSFETs to control the motors.

2. A lightweight foam airplane constructed using Dollar Tree foam board.

3. A 1S battery system with two 100kΩ resistors forming a voltage divider to monitor remaining battery voltage.

### Project Materials

|Qty|Designators|Component Name|Description|Manufacturer Part Number|LCSC Part Number|Manufacturer|Package|Unit Price USD|Extended Price USD|Supplier|Purchase Link|
|---|---|---|---|---|---|---|---|---|---|---|---|
|1|U1|XIAO ESP32-C3|Microcontroller wireless link|113991054|N/A|Seeed Studio|Module|5.99|5.99|Seeed Studio|https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html|
|1|M1,M2|8520 Coreless Motor Set (4-Pack w/ Props)|Coreless propulsion drive (2x CW, 2x CCW + 65mm props)|USAQ-8520-65MM|N/A|SpeedyFPV|8.5x20mm Motor|4.49|4.49|SpeedyFPV|https://speedyfpv.com/products/usaq-8520-coreless-brushed-motor-set-53-000rpm-with-2cw-2ccw-65mm-propellers|
|1|FRAME|Foam Board|Lightweight airframe structure|Readi-Board 20x30|N/A|Adams|Sheet|1.25|1.25|Dollar Tree|https://www.dollartree.com/readi-board-white-foam-boards/809955|
|1|PCB1|Custom PCB (JLCPCB Order)|Physical copper paths between components|Custom PCB|N/A|JLCPCB|PCB|4.00|4.00|JLCPCB|https://jlcpcb.com/|
|2|Q1,Q2|IRLB8721PBF-JSM|Motor switching gate MOSFET (part of $3.07 LCSC order)|IRLB8721PBF-JSM|C52948633|JSMSEMI|TO-220|0.01|0.02|LCSC|https://item.szlcsc.com/55865916.html|
|2|D1,D2|1N4001 Diode|Circuit flyback protection (part of $3.07 LCSC order)|1N4001|C2456|MDD|DO-41|0.01|0.02|LCSC|https://www.lcsc.com/product-detail/C2456.html|
|2|R1,R2|10kΩ Resistor|Gate pull down (part of $3.07 LCSC order)|MFR0W4F1002A50|C57436|UNI-ROYAL|Through Hole|0.01|0.02|LCSC|https://www.lcsc.com/product-detail/C57436.html|
|2|R3,R4|100kΩ Resistor|Telemetry voltage divider (part of $3.07 LCSC order)|MFR-25FRF52-100K|C1740093|YAGEO|Through Hole|0.01|0.02|LCSC|https://item.szlcsc.com/1830874.html|
|1|LCSC-LOT|LCSC Component Bundle (MOQ Total)|Combined LCSC subtotal for Q1, Q2, D1, D2, R1, R2, R3, R4|LCSC-ORDER|N/A|LCSC|Lot|3.07|3.07|LCSC|https://www.lcsc.com/|
|1|SHIP-TAX|Tax & Shipping|Combined tax and shipping for the whole order|N/A|N/A|Various|Fee|24.36|24.36|Various|N/A|

**Note:** The individual LCSC component costs are included in the $3.07 component bundle. They should not be counted twice when calculating the project total.

## Note on PCB

The PCB is a custom-designed flight controller board manufactured by JLCPCB.

It uses a Seeed Studio XIAO ESP32-C3 as the main microcontroller, with two MOSFETs for controlling the brushed motors.

#### When designing it, I did not use footprints from online. I looked up the dimensions between the pins for the ESP32 and placed them on the PCB accordingly.


The board also includes:

- Two 10kΩ gate pull-down resistors
- Two 100kΩ resistors for battery voltage monitoring
- Two 1N4001 flyback protection diodes

<img width="1334" height="822" alt="Screenshot 2026-12-19 115009" src="https://github.com/user-attachments/assets/c9e62e03-f9e0-4a71-a8c6-4b41db6f883b" />


## Assembly

The main body of the plane will be constructed using foam board purchased from Dollar Tree.

I will assemble the airplane according to a foam airplane construction guide I downloaded.

Since the airplane has two motors, I can control their speeds independently.

- Increasing the speed of one motor relative to the other allows differential thrust for steering.
- Increasing or decreasing both motors together adjusts the total thrust.

<br>

<img width="945" height="439" alt="image" src="https://github.com/user-attachments/assets/1023c933-7b3a-47f3-bb8d-b9f07acc5f4e" />


## Specs

- **Flight controller:** Custom JLCPCB PCB
- **Microcontroller:** Seeed Studio XIAO ESP32-C3
- **Flight controller dimensions:** ~3 inches by ~2/3 inches
- **Airplane dimensions:** 12" x 18"
- **Motors:** 2x 8520 brushed coreless motors
- **Propellers:** 65mm
- **Motor control:** Dual MOSFET switching
- **Battery system:** 1S LiPo
- **Battery voltage monitoring:** 100kΩ resistor divider
- **Airframe material:** Foam board
