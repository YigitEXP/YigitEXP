# Yiğit Can Aktürk

**Hardware-Software Co-Design** & **Edge AI** engineer focused on bridging quantized deep learning models and silicon execution. I take raw biosignal and telemetry pipelines from fixed-point quantization to synthesized FPGA datapaths, backed by automated verification and hardened system infrastructure.

*Computer Engineering (3rd Year) @ Süleyman Demirel University*

### Selected Engineering Work

- **1D-CNN ECG Accelerator on Artix-7 FPGA (Edge AI & RTL):** End-to-end hardware-software co-design pipeline taking PyTorch biosignal models through static INT8 ONNX quantization down to synthesized Verilog (`Xilinx Vivado`). Architected a 32-channel parallel MAC datapath utilizing 32 `DSP48E1` slices and 256-bit wide weight memory, verified bit-exact (16,000/16,000 outputs) via a Python Golden Reference self-checking testbench.
- **CircuitVR — Open-Source RTL Verification & Co-Design Studio:** Browser-based hardware design and verification environment supporting Verilog synthesis, interactive schematics, critical-path bottleneck detection, fixed-point 1D-CNN analysis, and RTL security linting (`Yosys`, `Verilator`, `FastAPI`, `React`).
- **Automated Verification & DevSecOps Infrastructure:** Reproducible, containerized build/test pipelines and hardened edge-ready deployments incorporating automated security auditing and load benchmarking (`Docker`, `Linux`, `Nginx`, `Pytest`, `Trivy`, `OWASP ZAP`, `Grafana k6`).
- **Valvitor — Real-Time Automotive Telemetry:** Live OBD-II / ELM327 diagnostics and multi-sensor fusion platform for low-latency vehicle telemetry and driving dynamics analytics (`OBD-II`, `BLE`, `Kotlin`, `Swift`).

### Technical Stack

- **Hardware & RTL:** Verilog, SystemVerilog, Xilinx Vivado, Yosys, Verilator, Self-Checking Testbenches
- **Edge AI & Signal Processing:** Python, PyTorch, ONNX (Static INT8 Quantization), NumPy, SciPy, Scikit-Learn
- **Systems, Automation & DevSecOps:** Linux, Docker, Bash, Nginx, GitHub Actions, Pytest, Trivy, OWASP ZAP, Grafana k6
- **Supporting Tooling & Backend:** C, FastAPI, React, MongoDB, Redis

### Links
- [LinkedIn](https://www.linkedin.com/in/yi%C4%9Fit-can-akt%C3%BCrk-6b48262b6/)
- [CircuitVR Live](https://circuit-vr.vercel.app)

![Profile Views](https://api.visitorbadge.io/api/visitors?path=YigitEXP&label=VIEWS&labelColor=%23333333&countColor=%230077b5&style=flat)
![MIT-BIH Clones](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/YigitEXP/0fad18a493699b3b735570aa8a14f086/raw/mit-bih_clones.json)
![CircuitVR Clones](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/YigitEXP/0fad18a493699b3b735570aa8a14f086/raw/circuitvr_clones.json)
![Valvitor Clones](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/YigitEXP/0fad18a493699b3b735570aa8a14f086/raw/valvitor_clones.json)
