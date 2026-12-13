# Traffic Light Controller – FPGA Implementation

<div align="center">
  <video src="https://github.com/user-attachments/assets/0210030c-b44d-43ad-a431-b32779bebde6"
         width="320"
         controls>
  </video>
  <p><i>Traffic Light FSM running on Vicharak SHRIKE LITE FPGA.</i></p>
</div>

A Finite State Machine (FSM)-based traffic light controller designed using Verilog RTL and deployed on the **Vicharak SHRIKE LITE** hybrid RP2040–FPGA development board.

The project explores the implementation of deterministic control logic on FPGA hardware, taking the design from RTL development and functional verification to physical I/O interfacing and hardware validation.

## Overview

The objective was to model a real-world traffic light as a deterministic hardware system using a Finite State Machine.

The controller was designed in Verilog, functionally verified using a testbench, and subsequently deployed on the Renesas FPGA integrated into the Vicharak SHRIKE LITE board.

External LEDs connected to the FPGA I/O pins provide a physical representation of the traffic light signals.

## Hardware Platform

**Vicharak SHRIKE LITE**

- Microcontroller: RP2040
- FPGA: Renesas FPGA (1120 LUTs)
- External LEDs connected to FPGA GPIO pins
- On-board flash storage for bitstream deployment

## Design Workflow

The development process involved the following stages:

### 1. RTL Design

- Developed the traffic light controller using Verilog.
- Modelled the traffic light behaviour using FSM logic.
- Used Xilinx Vivado for initial RTL development.

### 2. Functional Verification

- Created a Verilog testbench to verify the FSM behaviour.
- Simulated the design to validate state transitions and output logic.

### 3. Logic Synthesis

- Synthesized the RTL design into a gate-level representation.
- Prepared the design for FPGA implementation.

### 4. FPGA I/O Mapping

- Mapped the design signals to the FPGA's physical I/O pins.
- Configured the output interfaces for external LED connections.

### 5. Bitstream Generation

- Used Vicharak's Go Software Hub toolchain for board-specific FPGA bitstream generation.

### 6. Bitstream Deployment

- Used LittleFS to store the generated FPGA bitstream in the board's flash memory.
- Deployed the design onto the SHRIKE LITE FPGA.

### 7. Hardware Validation

- Connected external LEDs to the FPGA I/O pins.
- Verified the traffic light controller through physical hardware outputs.

## Development Tools

| Tool / Platform | Purpose |
|---|---|
| Verilog HDL | RTL design |
| Xilinx Vivado | Initial RTL development and simulation |
| Verilog Testbench | Functional verification |
| Go Software Hub | FPGA bitstream generation and board workflow |
| LittleFS | Bitstream storage in flash |
| Vicharak SHRIKE LITE | FPGA hardware platform |

## Implementation Flow

```text
       Verilog RTL
            |
            v
      FSM Development
            |
            v
     Testbench Simulation
            |
            v
       Logic Synthesis
            |
            v
       FPGA I/O Mapping
            |
            v
    Bitstream Generation
      (Go Software Hub)
            |
            v
       LittleFS Storage
            |
            v
      SHRIKE LITE FPGA
            |
            v
     External LED Outputs
```

## Key Takeaways

- Practical experience with FSM-based RTL design.
- Understanding the transition from RTL to synthesized logic.
- Exposure to FPGA I/O mapping and bitstream generation.
- Experience deploying FPGA configurations using flash storage.
- Hands-on hardware validation of digital logic.

## Future Improvements

- Extend the controller to support multiple intersections.
- Introduce pedestrian crossing logic.
- Implement configurable timing parameters.
- Explore more complex FSM architectures and verification scenarios.

## Repository

This repository contains the Verilog RTL, simulation resources, and Vivado project files associated with the traffic light controller.

---

**Designed and implemented by Shreyas**

Electronics and Telecommunications Engineering  
Interested in Digital Design, FPGA Development and Embedded Systems.
