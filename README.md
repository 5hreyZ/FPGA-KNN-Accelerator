# FPGA-based k-Nearest Neighbor (kNN) Hardware Accelerator

## Overview
This project presents a hardware-efficient implementation of the k-Nearest Neighbor (kNN) classification algorithm using Verilog HDL. The design explores three different distance metrics—Euclidean, Manhattan, and Chebyshev—to evaluate trade-offs in FPGA resource utilization, power consumption, and performance.

A unified hardware architecture was used across all distance metrics to ensure a fair comparison. The dataset and classification logic remained identical for all implementations. The design targets real-time and low-power AI inference on FPGA platforms.

---

## Key Features
- RTL implementation of kNN classification
- Support for multiple distance metrics:
  - Euclidean
  - Manhattan
  - Chebyshev
- Common pipelined datapath for fair architectural comparison
- Fixed-point hardware-friendly implementation
- Streaming input dataset through testbench
- Functional and post-implementation verification
- FPGA synthesis and implementation on Artix-7
- Area, power, and thermal trade-off analysis

---

## Design Methodology

### Fixed-point Implementation
The dataset was preprocessed and converted to fixed-point representation to enable efficient hardware execution.

### Common Hardware Architecture
A single datapath and control structure was used for all three distance metrics. This ensured:
- Identical latency and throughput
- Fair comparison of resource and power trade-offs
- Consistent classification accuracy

### Distance Metric Implementations
- Euclidean distance uses multipliers and DSP blocks
- Manhattan distance uses subtraction and absolute operations
- Chebyshev distance uses comparison logic

---

## Simulation and Verification

### Functional and Post-Implementation Waveforms
![EP Waveform](EPW.png)
![Simulation](simulation.png)

The input dataset was streamed into the hardware accelerator using a testbench. Functional correctness was verified through both simulation and post-implementation validation. All three implementations produced identical classification results.

---

## Synthesis and Implementation

### Post-Synthesis Hardware Architecture
![Schematic](schem.png)

### Expanded Schematic
![Expanded Schematic](schem2.png)

The designs were synthesized and implemented on an Artix-7 FPGA to evaluate utilization, power, and thermal characteristics.

---

## FPGA Resource Utilization

### Euclidean Distance Utilization
![Euclidean Utilization](euc_util.png)

### Manhattan Distance Utilization
![Manhattan Utilization](man_util.png)

### Chebyshev Distance Utilization
![Chebyshev Utilization](cheb_util.png)

The Euclidean distance metric consumed the highest resources due to multipliers and DSP usage. Manhattan and Chebyshev implementations showed significant hardware savings.

---

## Power Analysis

### Euclidean Distance Power
![Euclidean Power](euc_power.png)

### Manhattan Distance Power
![Manhattan Power](man_power.png)

### Chebyshev Distance Power
![Chebyshev Power](cheb_power.png)

Manhattan distance achieved the lowest power consumption, making it suitable for low-power AI inference.

---

## Results and Observations

- Functional correctness was validated across all three implementations.
- Latency and throughput remained identical due to a common pipeline.
- Euclidean distance showed the highest resource usage and power consumption.
- Manhattan distance demonstrated the lowest hardware complexity and energy consumption.
- Chebyshev distance provided a balanced trade-off.
- Euclidean design exhibited higher switching activity and thermal stress.
- Simpler distance metrics achieved equivalent classification performance with significantly lower hardware cost.

---

## Key Insights
This work highlights the importance of hardware-aware algorithm design. Simpler distance metrics such as Manhattan and Chebyshev can provide comparable accuracy while improving power efficiency and thermal reliability in FPGA-based AI accelerators.

---

## Applications
- Edge AI and embedded inference
- Low-power classification systems
- Real-time signal and pattern recognition
- IoT and wearable AI
- Energy-efficient hardware accelerators

---

## Future Work
- Integration into SoC platforms
- Support for dynamic datasets
- ASIC implementation and PPA optimization
- AXI-based system integration
- Low-power and clock-gating techniques


---

## Author
**Shrey Painuli**  
M.Tech, Sensors and Internet of Things  
Indian Institute of Technology Jodhpur
