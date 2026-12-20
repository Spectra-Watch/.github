<div align="center">
  <h1> Spectra Watch </h1>
  <h3> Spectra-Live: Audiovisual Decision Modeling for Efficient Proactive Video Assistance </h3>
  <p><em>Continuous perception. Selective reasoning. Proactive assistance.</em></p>
  <p><a href="https://github.com/Spectra-Watch/spectra-live"><img alt="System code and installation" src="https://img.shields.io/badge/Code%20%26%20Install-24292f?style=for-the-badge&amp;logo=github"></a> <a href="https://spectra-watch.github.io/"><img alt="Project website" src="https://img.shields.io/badge/Project-Website-087c78?style=for-the-badge"></a> <a href="https://huggingface.co/spaces/puneetUMD/Spectra-Watch"><img alt="Recorded showcase" src="https://img.shields.io/badge/🤗-Showcase-f2c94c?style=for-the-badge"></a> <a href="https://huggingface.co/puneetUMD/Spectra-30B-A3B"><img alt="Model" src="https://img.shields.io/badge/🤗-Model-2563eb?style=for-the-badge"></a> <a href="https://huggingface.co/datasets/puneetUMD/OmniDecisionBench"><img alt="Dataset" src="https://img.shields.io/badge/🤗-Dataset-7c3aed?style=for-the-badge"></a></p>
  <p><a href="https://huggingface.co/spaces/puneetUMD/OmniDecisionBench-Viewer">Benchmark viewer</a> · <a href="https://youtu.be/GhABTu6O_cA">Demo video</a></p>
  <p>Puneet Mathur · Dinesh Manocha<br>University of Maryland, College Park</p>
</div>

## Overview

**Spectra-Live** is a proactive video assistance system that separates continuous audiovisual perception from selective multimodal reasoning. Given a standing user instruction, it monitors causal audiovisual windows, scores candidate decisions, and invokes a frontier reasoner only when relevant events require verification or a grounded response.

## Install and run Spectra-Live

The [**installable Spectra-Live repository**](https://github.com/Spectra-Watch/spectra-live) is now available under Apache-2.0. Run the system on your own GPU to monitor uploaded audiovisual clips, inspect option probabilities, verify candidate events, replay their evidence and export JSON/CSV traces.

**Requirements:** Linux, Python 3.10–3.12, ffmpeg, a compatible CUDA/PyTorch environment, approximately 70 GB of model storage, and an NVIDIA GPU setup with at least 66 GB of total VRAM. A Gemini API key is used for instruction compilation and optional verification.

```bash
git clone https://github.com/Spectra-Watch/spectra-live.git
cd spectra-live
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -e .

# Configure GEMINI_API_KEY in your environment
hf auth login
spectra-live doctor
spectra-live download
spectra-live serve
```

Open `http://localhost:8000` once the server is running. For multiple GPUs, use `spectra-live serve --device auto`.

See the [complete installation guide](https://github.com/Spectra-Watch/spectra-live#quick-start) for configuration and troubleshooting. If you prefer not to install the application, the [Spectra Watch showcase](https://huggingface.co/spaces/puneetUMD/Spectra-Watch) replays curated examples in your browser.

## Research resources

| Resource | Description | Link |
| --- | --- | --- |
| **Spectra-Live** | Installable system, source code and local GPU inference | [Code & installation](https://github.com/Spectra-Watch/spectra-live) |
| **Spectra Watch** | Recorded showcase with decision traces and timestamped alerts | [Explore showcase](https://huggingface.co/spaces/puneetUMD/Spectra-Watch) |
| **Spectra-30B-A3B** | Audiovisual decision model with merged weights, LoRA adapter and inference scorer | [Model card](https://huggingface.co/puneetUMD/Spectra-30B-A3B) |
| **OmniDecisionBench** | Benchmark of 8,585 test decisions across ten categories | [Dataset card](https://huggingface.co/datasets/puneetUMD/OmniDecisionBench) |
| **OmniDecisionBench Viewer** | Interactive exploration of benchmark questions and audiovisual evidence | [Dataset viewer](https://huggingface.co/spaces/puneetUMD/OmniDecisionBench-Viewer) |

## How it works

```mermaid
flowchart LR
    A[Standing instruction + audiovisual stream] --> B[Spectra-30B-A3B: option scoring]
    B --> C{Candidate event?}
    C -->|No| D[Continue monitoring]
    C -->|Yes| E[Selective frontier verification]
    E --> F[Grounded alert or rejection]
    C -->|Local-only mode| G[Direct event alert]
```

Spectra is based on Qwen3-Omni-30B-A3B-Instruct and trained on approximately 92K audiovisual decisions. It produces option probabilities in one forward pass rather than generating and parsing a textual answer.

## Highlights

| Evaluation | Result |
| --- | ---: |
| OmniDecisionBench public test accuracy (released adapter) | 75.9% |
| OmniDecisionBench private test accuracy (released adapter) | 74.8% |
| OmniPro evidence-time Joint F1 with verification | 0.41 → 0.51 |
| False alarms eliminated by selective verification | 65.5% |
| API expenditure reduction vs. periodic frontier inference (development comparison) | 18.6× |

The model results follow the released [model card](https://huggingface.co/puneetUMD/Spectra-30B-A3B); the system results are reported in the research manuscript. The expenditure comparison concerns API costs rather than total operating costs.

## Research and responsible use

**Spectra-Live: Audiovisual Decision Modeling for Efficient Proactive Video Assistance** — Puneet Mathur and Dinesh Manocha.

See the [project website](https://spectra-watch.github.io/) for an overview, the [system repository](https://github.com/Spectra-Watch/spectra-live) for installation instructions, and the Hugging Face cards for evaluation protocols, reproduction instructions and licensing details. Use only audiovisual media you are authorized to process; model predictions are not guaranteed to be correct.
