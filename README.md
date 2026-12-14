⚡ UART-Sky130 — 8N1 UART Transceiver (RTL to GDS)

A complete digital design project focused on developing an 8N1 UART transceiver from scratch using Verilog and taking it through the complete ASIC implementation flow — from RTL design and simulation to synthesis, physical design, and final GDSII generation using OpenLane 2 and the SkyWater 130nm PDK.

🔧 Project Overview

The design includes a UART transmitter and receiver with configurable baud-rate timing. The receiver uses a 2-flop synchronizer, 16× oversampling, and majority voting to improve data reliability and reject noise.

Key Features:

8N1 UART communication protocol
Configurable baud rate (default: 115200 baud)
555? No — fully RTL-based TX/RX implementation
16× receiver oversampling with majority voting
Start and stop bit detection
Self-checking simulation testbench
🛠️ Tools & Technologies
Verilog HDL
Icarus Verilog
Verilator
Yosys
OpenLane 2
Sky130 PDK
OpenROAD
KLayout
GTKWave
📊 Implementation Results
Check	Result
Functional Simulation	17/17 tests passed
RTL Lint	0 warnings
Synthesis	394 cells
Final Standard Cells	566
Die Area	11,503 µm²
Operating Frequency	50 MHz
Total Power	0.482 mW
DRC Violations	0
LVS Violations	0

<badge color="success">RTL-to-GDS Completed</badge>

📚 Skills & Concepts Practiced
RTL design using Verilog
UART serial communication
Finite State Machines (FSMs)
Digital simulation and verification
Logic synthesis and timing analysis
ASIC floorplanning and place & route
Physical verification using DRC and LVS
Understanding the complete RTL-to-GDS workflow
🔮 Future Improvements
Add TX/RX FIFOs
Integrate an APB or AXI4-Lite interface
Develop a cocotb/UVM verification environment
Explore Tiny Tapeout submission
👤 Author

Mukesh Vanwani
Electronics and Telecommunication Engineering Student
