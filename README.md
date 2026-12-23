<!-- Keep profile-assets/ next to this file. The illustrations and animations are local SVGs. -->
<p align="center">
  <img src="./profile-assets/sneh.svg" width="100%" alt="Sneh Shah · Embedded systems and firmware · M.S. in Computer Engineering at UC Riverside" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sneh-shah-b8177828a/"><img src="./profile-assets/linkedin.svg" height="37" alt="LinkedIn" /></a>&nbsp;
  <a href="mailto:snehshah.tech@gmail.com"><img src="./profile-assets/email.svg" height="37" alt="Email Sneh" /></a>&nbsp;
  <a href="https://github.com/snehshah-tech-2004/Tilt-Tris"><img src="./profile-assets/code.svg" height="37" alt="AVR firmware" /></a>&nbsp;
  <a href="https://github.com/snehshah-tech-2004/IntelliConnect#-demo-videos"><img src="./profile-assets/demos.svg" height="37" alt="Device demos" /></a>
</p>

At **Sigma Controls**, I work on both ends of an RS-485 cable. I write the firmware that reads industrial instruments and the Windows software that turns those readings into reports.

I'm pursuing an **M.S. in Computer Engineering at UC Riverside** after a **B.Tech in Electronics and Communication Engineering** with a Data Science minor at Nirma University.

🟢 **Open to Summer 2027 internships** in embedded systems and firmware.

<img src="./profile-assets/numbers.svg" width="100%" alt="Over 50% lower logger hardware cost, 100+ software clients, about 9,000 PDF reports in three months, four IEEE papers" />

## <img src="./profile-assets/chip.svg" width="28" align="middle" alt="" /> Featured projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/snehshah-tech-2004/IntelliConnect"><img src="./profile-assets/intelliconnect.svg" width="100%" alt="IntelliConnect · ESP32, C++, RS-485" /></a>

Moving my logger from a Raspberry Pi to an ESP32 cut hardware costs by **over 50%**. It polls up to 16 Modbus devices, plots live data over Wi-Fi and supports OTA updates.

[Hardware photos](https://github.com/snehshah-tech-2004/IntelliConnect) · [Watch the demos ↗](https://github.com/snehshah-tech-2004/IntelliConnect#-demo-videos)

</td>
<td width="50%" valign="top">
<a href="https://github.com/snehshah-tech-2004/Tilt-Tris"><img src="./profile-assets/tilt-tris.svg" width="100%" alt="Tilt-Tris · Bare-metal AVR, SPI, I²C" /></a>

Tilt the board to move a piece. Flick your wrist to rotate it. I wrote the drivers from the datasheets. The ATmega328P runs **10 state machines** on a **50 ms tick**.

[Firmware](https://github.com/snehshah-tech-2004/Tilt-Tris) · [Tilt algorithm ↗](https://github.com/snehshah-tech-2004/Tilt-Tris/blob/4bf679bd64b1d50445e2dbd996ed6c395874b70f/src/sshah278_lab_project_tetris_final.cpp#L831-L891)

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/snehshah-tech-2004/IntelliScan"><img src="./profile-assets/intelliscan.svg" width="100%" alt="IntelliScan · Python, PyQt5" /></a>

I built a Windows app for live temperature plots, CSV logging and PDF reports. **Over 100 clients** used it to generate **about 9,000 reports** in three months.

[Product overview](https://github.com/snehshah-tech-2004/IntelliScan) · [Screenshots ↗](https://github.com/snehshah-tech-2004/IntelliScan#screenshots)

</td>
<td width="50%" valign="top">
<a href="https://github.com/snehshah-tech-2004/RPi-Modbus-Drive-Logger"><img src="./profile-assets/pi-logger.svg" width="100%" alt="Raspberry Pi logger · Python, Modbus RTU, Google Drive" /></a>

My Raspberry Pi logger records up to **192 channels** over RS-485. It keeps writing local CSV files during network outages and resumes Google Drive uploads when Wi-Fi returns.

[Python source](https://github.com/snehshah-tech-2004/RPi-Modbus-Drive-Logger) · [Upload worker ↗](https://github.com/snehshah-tech-2004/RPi-Modbus-Drive-Logger/blob/1f02c41c5dd88dc7ead923e62741a7205bb78e04/Final_3_v3_Latest.py#L208-L227)

</td>
</tr>
</table>

<details>
<summary><b>Inside Tilt-Tris · How I kept the controls steady</b></summary>

A piece can bounce between columns when the board sits near a tilt threshold. I filtered the pitch readings and added hysteresis. From the center, the angle must pass **7°** to move one column, then drop below **3°** to move back.

[Motion controls](https://github.com/snehshah-tech-2004/Tilt-Tris/blob/4bf679bd64b1d50445e2dbd996ed6c395874b70f/src/sshah278_lab_project_tetris_final.cpp#L831-L891) · [MPU-6050 I²C driver](https://github.com/snehshah-tech-2004/Tilt-Tris/blob/main/include/mpu6050.h) · [MAX7219 SPI driver](https://github.com/snehshah-tech-2004/Tilt-Tris/blob/main/include/max7219.h)

</details>

<details>
<summary><b>More hardware · CanSat telemetry and maze robotics</b></summary>

- **CanSat telemetry station** — I interfaced a 9-axis IMU and a BMP280 barometer with a Raspberry Pi 4, logged readings every 10 ms and displayed them in Grafana.
- **Robofest 4.0 maze solver** — I combined three ultrasonic sensors with IMU yaw feedback to steer a mecanum-wheel robot and designed a four-layer PCB in KiCad.

</details>

## <img src="./profile-assets/tools.svg" width="28" align="middle" alt="" /> Hardware & tools

<img src="./profile-assets/toolkit.svg" width="100%" alt="C · C++ · Python · ESP32 · AVR · Raspberry Pi · PyQt5 · Linux · Git" />

<details>
<summary><b>Interfaces, development tools and current interests</b></summary>

- **Firmware** — UART, I²C, SPI, timers, interrupts, PWM, EEPROM and over-the-air updates
- **Industrial communication** — RS-485, Modbus RTU, MQTT and Wi-Fi
- **Development and debugging** — PlatformIO, KiCad, Linux, Git, Wireshark and oscilloscopes
- **Currently exploring** — STM32 on the Nucleo-F446RE, CUDA and concurrent embedded design

</details>

## <img src="./profile-assets/research.svg" width="28" align="middle" alt="" /> Research experience

**IIT Gandhinagar · 5G Lab**  
I wrote a QUIC filter in C for an NVIDIA BlueField-2 DPU. Using DOCA and DPDK, I steered UDP traffic to Arm cores and tracked destination connection IDs to detect connection migration.

**Space Applications Centre · ISRO**  
I designed a microstrip low-pass filter with a **2.475 GHz cutoff**. It fits in a 0.75-inch square and provides over 30 dBc of rejection from 7.725 to 10.125 GHz.

## <img src="./profile-assets/paper.svg" width="28" align="middle" alt="" /> IEEE publications

<a href="https://ieeexplore.ieee.org/document/10987520/"><img src="./profile-assets/award.svg" width="100%" alt="Best Paper Award · IEEE AIDE 2025 · LIVES, secure communication for delivery drones" /></a>

| Conference | Paper on IEEE Xplore |
| :--- | :--- |
| **AIDE 2025** 🏆 | [LIVES: XAI-based Secure UAV Communication Framework for Essential Items Delivery](https://ieeexplore.ieee.org/document/10987520/) |
| **GLOBECOM 2025** | [Explainable TinyML-Based Energy Efficient Secure Telesurgery Framework for Healthcare with 6G](https://ieeexplore.ieee.org/document/11637366/) |
| **ICC 2025** | [CHILD: AI-Based E-Health Framework for Infant Sleep Disorder Identification in 5G Smart Home](https://ieeexplore.ieee.org/document/11161612/) |
| **ICETICS 2026** | [A Deep Generative Framework for Realistic Colorization of Grayscale Astronomical Images](https://ieeexplore.ieee.org/document/11651143/) |

<p align="center">
  <a href="mailto:snehshah.tech@gmail.com"><img src="./profile-assets/contact.svg" width="100%" alt="Let's talk firmware · snehshah.tech@gmail.com" /></a>
</p>
