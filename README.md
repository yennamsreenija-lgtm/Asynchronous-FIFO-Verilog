# Asynchronous FIFO Design Using Verilog HDL

## 1. Project Overview
This project implements an **Asynchronous First-In First-Out (FIFO)** memory using Verilog HDL.

An asynchronous FIFO is used to safely transfer data between two independent clock domains. It allows data to be written using one clock (`wr_clk`) and read using another (`rd_clk`), preventing metastability and data loss across clock domains.

## 2. Design Specifications

| Parameter | Specification |
| :--- | :--- |
| **FIFO Type** | Asynchronous FIFO |
| **Data Width** | 8 bits |
| **Memory Depth** | 16 locations |
| **Write Clock (`wr_clk`)** | 10 ns period (100 MHz) |
| **Read Clock (`rd_clk`)** | 16 ns period (62.5 MHz) |
| **Pointer Width** | 5 bits (4-bit address + 1 MSB for full/empty detection) |
| **HDL** | Verilog |
| **Simulation Tool** | Xilinx Vivado 2022.2 |

## 3. Port Description

| Signal | Direction | Width | Description |
| :--- | :--- | :--- | :--- |
| `wr_clk` | Input | 1 bit | Write domain clock |
| `rd_clk` | Input | 1 bit | Read domain clock |
| `reset` | Input | 1 bit | Resets pointers and status flags |
| `wr_en` | Input | 1 bit | Enables writing `wr_data` into the FIFO |
| `wr_data` | Input | 8 bits | Data input to be written |
| `rd_en` | Input | 1 bit | Enables reading `rd_data` from the FIFO |
| `rd_data` | Output | 8 bits | Data output read from the FIFO |
| `full` | Output | 1 bit | High when the FIFO is full |
| `empty` | Output | 1 bit | High when the FIFO is empty |

## 4. Repository Structure
* `async_fifo.v` — RTL Verilog implementation of the Asynchronous FIFO
* `tb_async_fifo.v` — Testbench for verifying write, read, full, and empty operations
* `tb_async_fifo_behav.wcfg` — Vivado waveform configuration file
* `async_fifo_waveform.png` — Behavioral simulation waveform output

## 5. Simulation Results
The behavioral simulation in Xilinx Vivado 2022.2 verifies:
1. **Reset behavior:** Initializes the FIFO with `empty = 1` and `full = 0`.
2. **Write operation:** Writes 8-bit data values (`00` to `0F`) on `wr_clk` until `full` asserts high.
3. **Read operation:** Reads stored data values in FIFO order on `rd_clk` until `empty` asserts high.

![Asynchronous FIFO Simulation Waveform](async_fifo_waveform.png)

## 6. How to Simulate in Vivado
1. Open **Xilinx Vivado 2022.2** and create a new RTL project.
2. Add `async_fifo.v` as a **Design Source**.
3. Add `tb_async_fifo.v` as a **Simulation Source**.
4. In the Flow Navigator, click **Run Simulation** -> **Run Behavioral Simulation**.

## 7. Future Improvements
* **Parameterized Design:** Make data width and FIFO depth configurable using Verilog `parameter` declarations for easier reuse across different projects.
* **Almost-Full & Almost-Empty Flags:** Add programmable threshold flags to provide early backpressure and smoother flow control in high-speed pipelines.
* **First-Word Fall-Through (FWFT) Mode:** Implement pre-read/FWFT logic so the first valid data word is immediately available on `rd_data` without an extra read-cycle latency.
* **Advanced Verification:** Expand the testbench with randomized stress tests, SystemVerilog Assertions (SVA), or formal verification to check Clock Domain Crossing (CDC) corner cases.
* **FPGA Hardware Implementation:** Synthesize, implement, and test the design on a physical FPGA board (such as an Artix-7) with timing constraints and utilization analysis.

