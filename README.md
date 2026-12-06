# DIY-Airplane-v1

<img width="1237" height="773" alt="image" src="https://github.com/user-attachments/assets/91c8eec5-10ee-41dd-9e1d-dc36875565b7" />

I have made many attempts to create some type of flying thing before, and they always failed because of a low budget. This is my first try that actually holds some promise. I will be creating both a remote and a receiver from scratch — the remote will use joysticks and XIAO boards I already have, and the FC board will be JLCPCB+LCSC. 

## Overview
This project contains 2 parts:
1. A flight controller board running brushless motors. It is built off of a XIAO ESP32C3 and has 2 breakouts that are optional for a NEO 6M GPS module and an MPU9250. Runs on one 450mah 1S battery and has 2 100k resistors for a voltage divider for reading remaining battery levels.
   
3. A remote using 2 analog joysticks with push buttons, another XIAO C3, and a 240x240 circular screen for showing battery levels for both. The remote runs on a 5v battery pack.

### Project Materials

|Qty|Designators|Component Name |Description                           |Manufacturer Part Number          |LCSC Part Number  |Manufacturer  |Package          |Unit Price USD|Extended Price USD|Supplier     |Purchase Link                                                                      |FIELD13                                                                                        |
|---|-----------|---------------|--------------------------------------|----------------------------------|------------------|--------------|-----------------|--------------|------------------|-------------|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
|1  |U1         |XIAO ESP32-C3  |Microcontroller wireless link         |XIAO ESP32-C3                     |N/A               |Seeed Studio  |Module           |N/A           |N/A               |Seeed Studio |https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/                         |                                                                                               |
|1  |J1         |Analog Joystick|Manual thumbstick control             |Joystick Module                   |N/A               |Generic       |Module           |N/A           |N/A               |Components101|https://components101.com/modules/joystick-module                                  |                                                                                               |
|1  |DIS1       |GC9A01 Display |Circular screen telemetry             |GC9A01                            |N/A               |Generic       |Round TFT Display|N/A           |N/A               |Waveshare    |https://www.waveshare.com/wiki/1.28inch_LCD_Module                                 |                                                                                               |
|1  |GPS1       |NEO-6M GPS     |Satellite navigation tracking         |NEO-6M                            |N/A               |u-blox        |GPS Module       |N/A           |N/A               |Components101|https://components101.com/modules/neo-6mv2-gps-module                              |                                                                                               |
|1  |IMU1       |MPU9250 IMU    |Motion tracking gyro and accelerometer|MPU-9250                          |N/A               |TDK InvenSense|IMU Module       |N/A           |N/A               |TDK          |https://product.tdk.com/en/search/sensor/mortion-inertial/imu/info?part_no=MPU-9250|                                                                                               |
|2  |M1         |M2             |Brushed Motors                        |Coreless propulsion drive         |130 Coreless Motor|N/A           |Generic          |Motor         |N/A               |N/A          |Adafruit                                                                           |https://www.adafruit.com/product/711                                                           |
|1  |FRAME      |Foam Board     |Lightweight airframe structure        |Foam Board                        |N/A               |Generic       |Sheet Material   |N/A           |N/A               |Flite Test   |https://www.flitetest.com/articles/ft-scratchbuild-build-videos                    |                                                                                               |
|2  |Q1         |Q2             |IRLB8721PBF-JSM                       |Motor switching gate MOSFET       |IRLB8721PBF-JSM   |C52948633     |JSMSEMI          |TO-220AB      |N/A               |N/A          |LCSC                                                                               |https://www.lcsc.com/product-detail/MOSFETs_JSMSEMI-IRLB8721PBF-JSM_C52948633.html             |
|2  |D1         |D2             |1N4001 Diode                          |Circuit flyback protection        |1N4001            |N/A           |Generic          |DO-41         |N/A               |N/A          |LCSC                                                                               |https://www.lcsc.com/search?q=1N4001                                                           |
|2  |R1         |R2             |10kΩ Resistor                         |Gate pull down resistor           |MFR0W4F1002A50    |C57436        |UNI-ROYAL        |Through Hole  |N/A               |N/A          |LCSC                                                                               |https://www.lcsc.com/product-detail/Through-Hole-Resistors_UNI-ROYAL-MFR0W4F1002A50_C57436.html|
|2  |R3         |R4             |100kΩ Resistor                        |Telemetry voltage divider resistor|MFR-25FRF52-100K  |C1740093      |YAGEO            |Through Hole  |N/A               |N/A          |LCSC                                                                               |https://www.lcsc.com/product-detail/Through-Hole-Resistors_YAGEO-MFR-25FRF52-100K_C1740093.html|



## Assembly

The main body of the plane will be constructed of foam that I will buy at Dollar Tree, and I will assemble it according to [this guide](https://canva.link/13dvw4ls8qo39oa) I downloaded.
Since it has 2 motors, I can have one side speed up to bank the other way, or have both speed up/slow down to adjust pitch.
<br>
<img width="503" height="598" alt="image" src="https://github.com/user-attachments/assets/d9bee09d-b097-423a-89ce-801c9c2e622f" />


I also designed a 3d printed case for the transmitter, so here is the Onshape link:
https://cad.onshape.com/documents/e551e0e861c010d2a69231d2/w/2bc16dd78661a5521259ed7d/e/f502e56e68dee0d14d4a1407?renderMode=0&uiState=6ae8e8fff03f46e928020b88

<img width="979" height="713" alt="image" src="https://github.com/user-attachments/assets/807c1d4a-1d8b-4ef2-8764-c335987232eb" />

## Specs
- Flight controller board: ~3 inches by ~2/3 inches
- Remote: ~180mm by ~80mm
- Airplane: 12"x18"
- 1S battery system
