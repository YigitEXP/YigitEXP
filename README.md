<div align="center">

# Yiğit Can Aktürk

**Hardware-Software Co-Design · FPGA (Verilog) · Edge AI Quantization · DevSecOps**  
*Computer Engineering (3rd Year) @ Süleyman Demirel University*

<p>
  <a href="https://www.linkedin.com/in/yi%C4%9Fit-can-akt%C3%BCrk-6b48262b6/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://circuit-vr.vercel.app">CircuitVR Live</a> &nbsp;·&nbsp;
  <a href="https://valvitor.web.app">Valvitor</a> &nbsp;·&nbsp;
  <a href="mailto:ygtcann981@gmail.com">Email</a>
</p>

<p>
  <a href="https://github.com/YigitEXP?tab=repositories"><img alt="Total Clones" src="https://img.shields.io/endpoint?style=flat&url=https://gist.githubusercontent.com/YigitEXP/0fad18a493699b3b735570aa8a14f086/raw/total_clones.json" /></a>
  <img alt="Profile Views" src="https://api.visitorbadge.io/api/visitors?path=YigitEXP&label=PROFILE%20VIEWS&labelColor=%2322272e&countColor=%230077b5&style=flat" />
</p>

<p>
  <a href="https://github.com/YigitEXP/mitbih-quantization-norm-benchmark"><img alt="MIT-BIH Clones" src="https://img.shields.io/endpoint?style=flat&url=https://gist.githubusercontent.com/YigitEXP/0fad18a493699b3b735570aa8a14f086/raw/mit-bih_clones.json" /></a>
  <a href="https://github.com/YigitEXP/CircuitVR"><img alt="CircuitVR Clones" src="https://img.shields.io/endpoint?style=flat&url=https://gist.githubusercontent.com/YigitEXP/0fad18a493699b3b735570aa8a14f086/raw/circuitvr_clones.json" /></a>
  <a href="https://github.com/YigitEXP/valvitor-releases"><img alt="Valvitor Clones" src="https://img.shields.io/endpoint?style=flat&url=https://gist.githubusercontent.com/YigitEXP/0fad18a493699b3b735570aa8a14f086/raw/valvitor_clones.json" /></a>
</p>

</div>

---

I work on taking signal processing and deep learning models from PyTorch quantization down to synthesized Verilog datapaths on FPGA, supported by automated verification and containerized Linux infrastructure.

### Selected Work

| Project | Overview | Stack & Output |
| :--- | :--- | :--- |
| **[MIT-BIH 1D-CNN Accelerator](https://github.com/YigitEXP/mitbih-quantization-norm-benchmark)** | Static INT8 ONNX quantization of ECG arrhythmia models and a 32-channel parallel MAC/requantization datapath on Artix-7 (`xc7a100t`) with 256-bit packed weight memory. | `Verilog` `Vivado` `PyTorch` `ONNX`<br>**32 DSP48E1 · 5,580 LUTs · 16,000/16,000 bit-exact** |
| **[CircuitVR](https://github.com/YigitEXP/CircuitVR)** ([Live](https://circuit-vr.vercel.app)) | Browser-based RTL synthesis and analysis tool generating gate-level schematics, critical-path bottleneck checks, and basic RTL lint rules inside isolated containers. | `Verilog` `Yosys` `Verilator`<br>`FastAPI` `React` `Docker` |
| **[Valvitor](https://github.com/YigitEXP/valvitor-releases)** ([Live](https://valvitor.web.app)) | Cross-platform automotive telemetry app reading live ECU/CAN-BUS parameters over BLE ELM327 with accelerometer and GPS sensor fusion. | `OBD-II / CAN-BUS` `BLE`<br>`Kotlin` `Swift` |
| **DevSecOps & Hardening** | Containerized deployment pipelines, Linux VPS hardening with Nginx (CSP, rate limiting), automated image/web security scans, and load benchmarking. | `Linux` `Docker` `Nginx`<br>`Trivy` `OWASP ZAP` `Grafana k6` |

### Technical Stack

| Area | Tools & Technologies |
| :--- | :--- |
| **Hardware & RTL** | `Verilog` `SystemVerilog` `Xilinx Vivado` `Yosys` `Verilator` `Self-Checking Testbenches` `CAN-BUS / OBD-II` |
| **Edge AI & Signals** | `Python` `PyTorch` `ONNX (Static INT8)` `Fixed-Point Arithmetic` `NumPy` `SciPy` `Scikit-Learn` |
| **Systems & DevSecOps** | `Linux` `Docker` `Bash` `Nginx` `GitHub Actions` `Pytest` `Trivy` `OWASP ZAP` `Grafana k6` |
| **Software & Data** | `C` `FastAPI` `React` `Kotlin` `Swift` `Redis` `MongoDB` |
