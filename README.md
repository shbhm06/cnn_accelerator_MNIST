# FPGA-Based CNN Accelerator for MNIST Digit Recognition

A fully pipelined Convolutional Neural Network (CNN) inference engine
implemented in Verilog RTL, capable of classifying handwritten MNIST
digits (0–9) in real time. Synthesized and deployed on the Xilinx Kria
KV260 Vision AI Starter Kit at 100 MHz.

---

## Architecture Overview

```
Input Image (28×28, 8-bit pixels)
            |
      Conv Layer 1          5×5 filter, 3 output channels, 4-stage MAC pipeline
            |
    MaxPool + ReLU 1        2×2 pooling — 24×24 → 12×12
            |
      Conv Layer 2          5×5 filter, 3 input × 3 output channels, 4-stage MAC pipeline
            |
    MaxPool + ReLU 2        2×2 pooling — 8×8 → 4×4
            |
    Fully Connected         48 inputs → 10 outputs, 5-stage MAC pipeline
            |
       Comparator           Argmax of 10 scores
            |
     Output Digit (0–9)
```

---

## Repository Structure

```
├── rtl/
│   ├── module/             Synthesizable Verilog RTL source files
│   │   ├── axis_cnn_mnist.v          Top-level AXI4-Stream wrapper
│   │   ├── conv1_layer.v             Conv layer 1 (conv1_buf + conv1_calc)
│   │   ├── conv1_buf.v               Sliding window circular line buffer
│   │   ├── conv1_calc.v              3-filter MAC engine, 4-stage pipeline
│   │   ├── conv2_layer.v             Conv layer 2 (3×conv2_buf + 3×conv2_calc)
│   │   ├── conv2_buf.v               Sliding window buffer for 12×12 input
│   │   ├── conv2_calc.v              Multi-channel MAC engine
│   │   ├── maxpool_relu.v            Parameterized 2×2 max pooling + ReLU
│   │   ├── fully_connected.v         FC layer 48→10, 5-stage MAC pipeline
│   │   ├── comparator.v              Argmax comparator, 3-stage tree
│   │   ├── conv1_weight_1.mem        Trained CNN weights and biases (hex)
│   │   ├── conv1_weight_2.mem
│   │   ├── conv1_weight_3.mem
│   │   ├── conv1_bias.mem
│   │   ├── conv2_weight_11.mem
│   │   ├── conv2_weight_12.mem
│   │   ├── conv2_weight_13.mem
│   │   ├── conv2_weight_21.mem
│   │   ├── conv2_weight_22.mem
│   │   ├── conv2_weight_23.mem
│   │   ├── conv2_weight_31.mem
│   │   ├── conv2_weight_32.mem
│   │   ├── conv2_weight_33.mem
│   │   ├── conv2_bias.mem
│   │   ├── fc_weight.mem
│   │   └── fc_bias.mem
│   │
│   ├── testbench/          Simulation testbenches
│   │   ├── axis_cnn_mnist_tb.v        Single image AXI-Stream testbench
│   │   ├── axis_cnn_mnist_1000_tb.v   1000-image accuracy testbench
│   │   ├── top_tb.v                   Single image raw pipeline testbench
│   │   └── top_tb_1000.v              1000-image raw pipeline testbench
│   │
│   └── testvector/         Test input images in hex format
│       ├── 0_0.txt                    Single test image for digit 0
│       ├── 1_0.txt                    Single test image for digit 1
│       ├── 2_0.txt
│       ├── 3_0.txt
│       ├── 4_0.txt
│       ├── 5_0.txt
│       ├── 6_0.txt
│       ├── 7_0.txt
│       ├── 8_0.txt
│       ├── 9_0.txt
│       └── input_1000.txt             1000-image batch test file
```

---

## Tools and Technologies

| Category           | Details                                      |
|--------------------|----------------------------------------------|
| HDL                | Verilog RTL                                  |
| Synthesis          | Xilinx Vivado                                |
| Target Board       | Xilinx Kria KV260 Vision AI Starter Kit      |
| Interface          | AXI4-Stream, AXI DMA                         |
| Simulation         | Vivado Simulator                             |
| Clock Frequency    | 100 MHz                                      |

---

## Key Design Features

**Fully pipelined**
All 10 layers operate concurrently. A new image can enter the pipeline
while the previous image is still propagating through later stages.

**Circular line buffer**
Only 140 bytes of on-chip memory are needed to stream 5×5 convolution
over a 28×28 image. No full frame storage required — the buffer stores
only the last 5 rows at any time.

**Fixed-point arithmetic**
8-bit signed weights and 12-bit activations throughout. Multi-stage
binary adder trees (4–5 stages) are used for MAC operations to meet
timing closure at 100 MHz.

**Parameterized modules**
`maxpool_relu` and `conv2_buf` are fully parameterized and reused for
both pooling stages simply by changing HALF_WIDTH and HALF_WIDTH_BIT
parameters at instantiation.

**AXI4-Stream interface**
Compatible with Xilinx DMA IP for processor-to-accelerator pixel
transfer on the Kria KV260. The top-level module handles backpressure
via `s_axis_tready` and signals completion via `m_axis_tvalid`.

---

## Module Descriptions

| Module               | Description                                                        |
|----------------------|--------------------------------------------------------------------|
| `axis_cnn_mnist`     | Top-level AXI4-Stream wrapper with global sequencer FSM            |
| `conv1_layer`        | Instantiates conv1_buf and conv1_calc for the first conv stage     |
| `conv1_buf`          | Circular sliding-window buffer — extracts 5×5 patches from stream  |
| `conv1_calc`         | 3-filter parallel MAC engine with 4-stage pipelined adder tree     |
| `conv2_layer`        | Instantiates 3×conv2_buf and 3×conv2_calc for multi-channel conv   |
| `conv2_buf`          | Same as conv1_buf but parameterized for 12×12 input                |
| `conv2_calc`         | Sums MAC results from 3 input channels into one output channel     |
| `maxpool_relu`       | Parameterized 2×2 max pooling + ReLU using a flag/state FSM        |
| `fully_connected`    | 48→10 FC layer with two-state FSM and 5-stage MAC pipeline         |
| `comparator`         | 3-stage pipelined comparison tree — finds argmax of 10 FC outputs  |

---

## How to Simulate

**Step 1 — Clone the repository**

```bash
git clone https://github.com/shbhm06/cnn_accelerator_MNIST.git
cd cnn_accelerator_MNIST
```

**Step 2 — Open Vivado and create a new project**

- Add all files from `rtl/module/` as design sources
- Add files from `rtl/testbench/` as simulation sources
- Set `axis_cnn_mnist_tb.v` as the top-level simulation file

**Step 3 — Copy weight and test vector files**

Copy all `.mem` files from `rtl/module/` and all `.txt` files from
`rtl/testvector/` into the Vivado simulation run directory:

```
<your_project>/project.sim/sim_1/behav/xsim/
```

**Step 4 — Run behavioral simulation**

In Vivado: Flow → Run Simulation → Run Behavioral Simulation

To run the 1000-image accuracy test, change the top simulation module
to `axis_cnn_mnist_1000_tb.v` and re-run.

---

## Data Flow Summary

| Stage            | Input Size         | Output Size        | Bit Width |
|------------------|--------------------|--------------------|-----------|
| Input            | 28×28              | 28×28              | 8-bit     |
| Conv Layer 1     | 28×28 × 1ch        | 24×24 × 3ch        | 12-bit    |
| MaxPool + ReLU 1 | 24×24 × 3ch        | 12×12 × 3ch        | 12-bit    |
| Conv Layer 2     | 12×12 × 3ch        | 8×8 × 3ch          | 12-bit    |
| MaxPool + ReLU 2 | 8×8 × 3ch          | 4×4 × 3ch          | 12-bit    |
| Fully Connected  | 48 (4×4×3)         | 10 scores          | 12-bit    |
| Comparator       | 10 scores          | 1 digit (0–9)      | 4-bit     |

---

## Results

- Successfully classifies MNIST handwritten digits 0–9
- Verified using single-image functional testbench and
  1000-image batch accuracy testbench
- Operating frequency: 100 MHz on Xilinx Kria KV260

---

## Author

**Shubham Shreekumar**
B.Tech Electronics and Communication Engineering
National Institute of Technology, Rourkela

[![LinkedIn](https://img.shields.io/badge/LinkedIn-shubham--shreekumar-blue)](https://www.linkedin.com/in/shubham-shreekumar-521526272/)
[![GitHub](https://img.shields.io/badge/GitHub-shbhm06-black)](https://github.com/shbhm06)
