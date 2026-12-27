# SWYNEX VLSI Internship – Task 4
## Document Timing and Results

### Project Overview
This project focuses on documenting simulation timing, validating digital logic outputs, and analysing waveforms using Verilog HDL.

The digital logic design was simulated using EDA Playground and Icarus Verilog. EPWave was used to observe the input and output signal transitions.

### Objective
- To simulate the digital logic design.
- To verify different input combinations.
- To observe input and output waveforms.
- To document timing assumptions and simulation results.
- To compare expected and observed outputs.

### Tools and Technologies
- Verilog HDL
- EDA Playground
- Icarus Verilog
- EPWave
- GitHub

### Design Details

**Input Signals:**
- reset
- enable
- input_a
- input_b

**Output Signal:**
- expected_output

**Boolean Expression:**

`expected_output = (~reset) & enable & input_a & input_b`

### Timing Assumptions
- Timescale: 1ns/1ps
- Test cases: 6
- Time interval per test case: 10 ns
- Total simulation duration: 60 ns

### Simulation Results
Six test cases were executed. The observed outputs matched the expected outputs in all six cases.

### EDA Playground
[Open Task 4 Simulation](https://edaplayground.com/x/Lb_x)

### Project Folder Structure

```text
SWYNEX-Simulate-Testbench/
│
├── Input/
│   ├── practice-data.csv
│   ├── data-dictionary.csv
│   └── validation-template.csv
│
├── Working/
│   └── task4-working-data.csv
│
├── Testbench/
│   ├── design.sv
│   └── testbench.sv
│
├── Evidence/
│   ├── Task4_Simulation_Output.png
│   └── Task4_Waveform.png
│
└── Documentation/
    └── Task4_Simulation_Report.md
```

### Evidence
The Evidence folder contains:
1. Simulation output screenshot.
2. EPWave waveform screenshot.

### Assumptions and Limitations
- Synthetic practice data was used.
- Functional simulation assumes ideal digital logic.
- Physical hardware testing was not performed.
- Propagation delay and physical timing signoff were not evaluated.

### Conclusion
The digital logic design was simulated successfully using Verilog HDL. All six test cases produced the expected outputs. Simulation results and waveform observations were documented as part of Task 4.

### Author
**Kameshwari S**  
Second-Year Electronics and Communication Engineering Student
