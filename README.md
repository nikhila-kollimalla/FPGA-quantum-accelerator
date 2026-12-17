# FPGA-Based Hardware Accelerator for Quantum Circuit Simulation

Configurable Verilog RTL accelerator implemented on a **Digilent Basys 3 (Artix-7 XC7A35T, 100 MHz)** FPGA to simulate 1–4 qubit quantum circuits (up to 16 instructions).

## Features
- **Supported Gates:** H, X, S, SDG, and CNOT
- **Arithmetic:** Signed Q2.14 fixed-point representation ($1.5 \times 10^{-5}$ quantization error)
- **Dual Control:**
  - **Method A:** Direct on-board operation via switches, push buttons, and LEDs
  - **Method B:** Python GUI communicating with the FPGA over UART (115200 baud, 8N1)

## Results
| Test Case | FPGA Cycles | FPGA Execution Time | Python Average | Speedup (FPGA vs Python) |
| :--- | :---: | :---: | :---: | :---: |
| 1. H-Gate | 20 | 200 ns | 5,141 ns | 25.71× |
| 2. X-Gate | 20 | 200 ns | 3,033 ns | 15.17× |
| 3. H-CNOT | 32 | 320 ns | 7,796 ns | 24.36× |
| 4. H-S | 37 | 370 ns | 11,412 ns | 30.84× |
| 5. H-X | 39 | 390 ns | 7,373 ns | 18.91× |
- **Execution Latency:** 200–390 ns (20–39 clock cycles at 100 MHz)
- **Performance:** 15.17×–30.84× speedup over the Python reference simulator across five benchmarked test cases
- **Verification:** Bit-exact Q2.14 match verified against a Python golden reference model in Xilinx Vivado and on physical hardware

### 1. Execution Time & Speedup Analysis
<img width="1594" height="596" alt="image" src="https://github.com/user-attachments/assets/b89bc99d-8b8b-4f4a-b757-60e0c5496787" />

## Screenshots (Test Case: H → S on Qubit q0)

### 2. Digilent Basys 3 FPGA Hardware Output
<img width="1278" height="958" alt="Basys 3 FPGA Hardware Output" src="https://github.com/user-attachments/assets/3b244558-5b1f-43fd-be97-291e285ab798" />

### 3. Vivado Simulation Waveform (370 ns / 37 Cycles)
<img width="1058" height="582" alt="Vivado Simulation Waveform" src="https://github.com/user-attachments/assets/f0023111-6bbb-48d2-b9c5-e470f3f15cda" />

### 4. Python Golden Reference Verification (Bit-Exact Q2.14 Match)
<img width="1280" height="720" alt="Python Golden Reference Verification" src="https://github.com/user-attachments/assets/86e3d822-85e0-42dd-8bbd-9f690b98d1e9" />
