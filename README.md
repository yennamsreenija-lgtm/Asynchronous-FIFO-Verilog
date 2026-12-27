Asynchronous FIFO Design Using Verilog HDL

1. Project Overview

This project implements an Asynchronous First-In First-Out (FIFO) memory using Verilog HDL.

An asynchronous FIFO is used to transfer data between two independent clock domains. It allows data to be written using one clock and read using another clock.

 2. Design Specifications

| Parameter | Specification |
| :--- | :--- |
| **FIFO Type** | Asynchronous FIFO |
| **Data Width** | 8 bits |
| **Memory Locations** | 16 |
| **Write Clock** | 10 ns period |
| **Read Clock** | 16 ns period |
| **Pointer Width** | 5 bits |
| **HDL** | Verilog |
| **Simulation Tool** | Xilinx Vivado 2022.2 |



4. Key Features

- Independent write and read clocks.
- Binary write and read pointers.
- Gray-code pointer generation.
- Two-stage synchronizers for clock-domain crossing.
- FIFO full and empty status indicators.
- Separate write and read operations.

4. Project Files

- "async_fifo.v" – FIFO design implementation.
- "tb_async_fifo.v" – Verilog testbench.
- "tb_async_fifo_behav.wcfg" – Waveform configuration (if included).
- "simulation/async_fifo_waveform.png" – Simulation waveform screenshot.

5. Working Principle

Write Operation:

- Data is written into FIFO memory on the positive edge of the write clock.
- The write pointer advances after an accepted write.

Read Operation:

- Data is read from FIFO memory on the positive edge of the read clock.
- The read pointer advances after an accepted read.

Clock Domain Synchronization:

- Binary pointers are converted into Gray code.
- Gray-coded pointers are synchronized across clock domains using two-stage synchronizers.

Status Flags:

- "full" indicates that further writes are blocked.
- "empty" indicates that no data is available to read.

6. Simulation

The design was simulated using Xilinx Vivado 2022.2 with a Verilog testbench.

The testbench generates independent write and read clocks, applies reset, performs write and read operations, and observes the FIFO status signals.

7. Tools Used

- Verilog HDL
- Xilinx Vivado 2022.2
- XSIM Behavioral Simulator

8. Future Improvements

- Verify full-depth FIFO operation.
- Add self-checking testbench assertions.
- Test simultaneous read and write operations.
- Verify behavior under different clock-frequency ratios.

---

Project: Asynchronous FIFO Design
Domain: Digital Electronics / RTL Design
