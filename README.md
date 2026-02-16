# FPGA_Image_processing_SOM
## Multi-Layer CNN on KRIA KV260 FPGA with Hardware Acceleration

---

## 📌 Project Overview

This project implements a **Multi-Layer Convolutional Neural Network (CNN)** on the **KRIA KV260 Vision AI Starter Kit** using FPGA hardware acceleration.

The design leverages:

- ✅ Programmable Logic (PL) for CNN acceleration  
- ✅ ARM Cortex-A53 (Processing System - PS) for control & preprocessing  
- ✅ AXI interfaces for high-speed data transfer  
- ✅ Hardware-software co-design for real-time image processing  

The goal is to achieve **low latency**, **high throughput**, and **energy-efficient AI inference**.

---

---

## 🏗 Hardware Platform

- Board: KRIA KV260 Vision AI Starter Kit
- SoC: Zynq UltraScale+ MPSoC
- Processing System:
  - Quad-core ARM Cortex-A53
- Programmable Logic:
  - Custom CNN Accelerator
- Memory:
  - DDR4

---

## ⚙️ CNN Hardware Design (PL)

### Implemented Layers:

1. Convolution Layer
2. ReLU Activation
3. Max Pooling
4. Fully Connected Layer
5. Softmax (optional in PS)

### Hardware Optimization Techniques:

- Loop unrolling
- Pipelining
- Fixed-point arithmetic (Q-format)
- Parallel MAC units
- On-chip BRAM buffering

---


---

## 🧩 Software Flow (ARM Cortex)

1. Capture or load image
2. Resize image (e.g., 28x28 or 64x64)
3. Normalize pixel values
4. Transfer data to PL via AXI
5. Start CNN accelerator
6. Read classification output
7. Display result

---

## 🚀 Build Instructions

### Hardware (Vivado)

1. Open Vivado
2. Create project for KRIA KV260
3. Add RTL files
4. Add constraints (.xdc)
5. Synthesize → Implement → Generate Bitstream
6. Export hardware

### Software (Vitis)

1. Create platform from exported hardware
2. Create Application Project
3. Add driver and preprocessing files
4. Build and run on target

---

## 📊 Performance Goals

| Parameter        | Target Value |
|------------------|-------------|
| Latency          | < 10 ms     |
| Throughput       | Real-time   |
| Power Efficiency | Optimized   |
| Accuracy         | > 90% (depending on dataset) |

---

## 🔬 Future Improvements

- Add DMA-based high-speed transfer
- Implement quantized INT8 CNN
- Add DPU integration
- Deploy YOLO-based object detection
- Add HDMI display output

---

## 📜 Applications

- Smart Surveillance
- Medical Imaging
- Industrial Inspection
- Edge AI Systems
- Autonomous Robotics

---


## 📌 License

This project is open-source for academic and research purposes.


