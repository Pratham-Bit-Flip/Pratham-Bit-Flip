<p align="center">
  <img src="assets/banner.png" alt="Prathamesh Desai — Digital hardware, FPGA and computer architecture" width="100%">
</p>

I'm an Electronics and Telecommunication Engineering graduate interested in how computing systems work — from digital logic and memory access to processor architecture.

I like building hardware projects around a specific question, then taking them through simulation, synthesis and implementation where possible. I am also interested in making open-source FPGA workflows easier to reproduce and debug.

## Selected projects

| Project | What I worked on |
| :--- | :--- |
| [FLOW — FPGA Logic Open Workflow](https://github.com/Pratham-Bit-Flip/FLOW) | Open-source FPGA build flow for an RV32I-subset SoC on the Numato Mimas A7. Extended work related to Project Deccan at IIT Dharwad; the repository documents a working LED-based board demonstration and a UART bootloader still under development. |
| [Adaptive Decision Engine](https://github.com/Pratham-Bit-Flip/adaptive-decision-engine) | Explored how memory arbitration could respond to changing CPU and DMA traffic. Built a Verilog arbiter with FIFO/priority switching, hysteresis and dwell logic. RTL and mapped-netlist tests passed; iCE40 bitstream generated, not board-tested. |
| [APB-Controlled DMA Engine](https://github.com/Pratham-Bit-Flip/APB-Controlled-DMA-Engine-RTL-to-GDSII) | A 32-bit DMA datapath and APB configuration interface, with an educational SKY130HD implementation using OpenROAD. GDSII generated; LVS remains unresolved. |
| [pnr-preflight](https://github.com/Pratham-Bit-Flip/pnr-preflight) | Python prototype for checking Yosys netlists, resource limits, primitive compatibility and pin assignments before placement and routing on Artix-7. |
| [I²C Address Translator](https://github.com/Pratham-Bit-Flip/i2c_translator) | A Verilog bridge exploring address collisions between I²C devices, with simulation and synthesis artifacts. |
| [Single- and Dual-Clock FIFOs](https://github.com/Pratham-Bit-Flip/Single-Clock-and-Dual-Clock-FIFO-Design-and-Verification) | Synchronous and asynchronous buffering designs with testbenches and Gray-coded pointer synchronization. |

## Tools I've worked with

- **RTL & simulation:** Verilog, Icarus Verilog, GTKWave
- **FPGA workflows:** Yosys, nextpnr, Project X-Ray, IceStorm, Crucible (beta)
- **ASIC flow exploration:** OpenROAD, SKY130HD
- **Automation:** Python, Make, Linux, Git

## What I'm interested in exploring next

Processor and GPU architecture, memory scheduling, accelerator design, and hardware-aware software tools.

## Other work

- [VGA display controller](https://github.com/Pratham-Bit-Flip/VGA-Display-Controller) — raster timing, counters and RGB generation.
- [AHB-to-APB bridge](https://github.com/Pratham-Bit-Flip/AHB-TO-APB-Bridge-Design) — bus-interface RTL and simulation.
- [iCE40 PWM demo](https://github.com/Pratham-Bit-Flip/ice40-pwm-fpga-demo) — forked Crucible verification example; no physical deployment.
- [RISC-V Edge AI](https://github.com/Pratham-Bit-Flip/RISC-V-Edge-AI-with-VSDSquadron-Pro) — workshop-based embedded inference exploration, simulation only.
- [Tcl lab](https://github.com/Pratham-Bit-Flip/TCL-Lab) — scripting exercises.

