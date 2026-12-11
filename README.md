### 👋 Hi there, I'm Alexander

21-year-old developer in China, working at the intersection of **AIoT, edge AI, and embedded systems** — and lately, at the boundary between AI and quantitative research.

![Profile Views](https://komarev.com/ghpvc/?username=Alexander390370&color=blueviolet&style=flat)
![Focus](https://img.shields.io/badge/Focus-AIoT_%2B_Edge_AI_%2B_Local_LLM-purple)
![Hardware](https://img.shields.io/badge/Hands--on-BGA_Rework_%2B_Motherboard_Repair-orange)

---

### 🛠️ What I'm Working With

| Area | Stack |
|---|---|
| **Hardware** | BGA rework, motherboard repair, edge device integration |
| **IoT / Embedded** | ESP32 / ESP32-S3 / ESP32-CAM, MQTT, multi-sensor fusion |
| **AI / Edge** | Ollama, llama.cpp, YOLOv8, Whisper, local LLM deployment |
| **Agent Infra** | DeepSeek Harness plugins, MCP servers, multi-model orchestration |
| **Full-Stack** | WSL2, Docker, FastAPI, Python 3.12 |

---

### 🚀 Featured Projects

#### 🔬 Quant Research

| Repo | What it is | Outcome |
|---|---|---|
| **[ashare-quant-research](https://github.com/Alexander390370/ashare-quant-research)** | Full engineering log: A-share screening + Qlib factor backtest + mutation-tested validation | **9 strategies validated, 0 survived** — a negative-result study |

#### 🧠 Agent Infrastructure

| Repo | What it is | Key number |
|---|---|---|
| **[dsh-multi-model-orchestration](https://github.com/Alexander390370/dsh-multi-model-orchestration)** | Route tasks to Kimi / Qwen / GLM / DeepSeek by strength, with config self-check | 30 KB, pure local |
| **[dsh-laya-mcp](https://github.com/Alexander390370/dsh-laya-mcp)** | Typed-decision model as an MCP server for DeepSeek Harness | **~55 ms/item, zero tokens** |

#### 🧪 Decision Models & On-Device LLM

| Repo | What it is | Key number |
|---|---|---|
| **[decision-model-code-audit](https://github.com/Alexander390370/decision-model-code-audit)** | Can decision models (Laya / Kev / Clef / Jev) audit code? 4-model benchmark on 40 samples / 17 paired cases | **AUC 0.921 vs 0.547 vs 0.445** |
| **[magic-conch](https://github.com/Alexander390370/magic-conch)** | Turn MNN-Pocket-0.3B's confident nonsense into a product — Android + Windows, fully offline | **183 MB APK, 1.8 s/answer** |

![Code Audit](https://img.shields.io/badge/Code_Audit-AUC_0.921-brightgreen?style=flat-square)
![Conch](https://img.shields.io/badge/Magic_Conch-MNN--Pocket_0.3B-blue?style=flat-square)
![Both](https://img.shields.io/badge/Model_Size-0.3B_%2F_125M_%2F_9B-orange?style=flat-square)

> **decision-model-code-audit** — the interesting finding: reading Clef's GGUF metadata shows
> it's plain Qwen3.5-9B (32 layers / 4096 dim). What audits code is the *backbone*, not the
> "decision model" label. A 125M code encoder hits 0.664 accuracy in-distribution at **5.9 ms**,
> but collapses to a constant out-of-distribution — so the bottleneck is data, not architecture.

#### 🖥️ Local LLM on Consumer GPU

| Repo | What it is | Key number |
|---|---|---|
| **[Bonsai 27B on 8GB VRAM](https://github.com/Alexander390370/Bonsai-27B-8GB-VRAM-Setup)** | Ternary 27B at 16K–64K context on RTX 4060 | 18.8–20.5 tok/s |
| **[Qwen3.5 4B on 8GB VRAM](https://github.com/Alexander390370/Qwen35-4B-8GB-VRAM-Setup)** | Two 4B models at 64K context + "is uncensored really uncensored?" test | 4.3 GB, 47–60 tok/s |

#### 🏭 Data & Generation Pipelines

| Repo | What it is | Key number |
|---|---|---|
| **[OmniForge](https://github.com/Alexander390370/OmniForge-Data-Annotation)** | Full-modal private annotation (text/image/audio/video) + local AI pre-labeling | 20–30 person teams |
| **[AIGC Local Image Pipeline](https://github.com/Alexander390370/aigc-local-image-pipeline)** | Batch generation + API client on Stable Diffusion Forge | Fully local |
| **[SD Forge on 8GB VRAM](https://github.com/Alexander390370/sd-forge-8gb-vram-setup)** | Deployment log for Forge on constrained hardware | CUDA 12.1 + Torch 2.12 |

#### 🔌 Embedded

| Repo | What it is |
|---|---|
| **[ESP32 Edge AI Security](https://github.com/Alexander390370/esp32-edge-ai-security)** | Two-node (S3 + CAM) sensor gateway + local 4B multimodal judgement → TTS + WeChat |
| **[ESP32 PWM Fan Controller](https://github.com/Alexander390370/esp32-pwm-fan-controller)** | DC motor control with transistor switch, Web UI, and OLED status |

---

### 📌 What I'm Focused On Right Now

- **OmniForge** — AI-assisted data annotation for startup clients
- **DeepSeek Harness plugins** — making multi-model orchestration actually reliable
- **Squeezing big models into small VRAM** — 27B on 8 GB is a solved problem now
- **Honest negative results** — the quant repo documents 9 dead strategies, because "this doesn't work" is worth publishing too

---

### 💡 A Principle I Work By

> Document what **actually happened**, not what was supposed to happen.
>
> Every repo here includes the traps, the silent failures, and the measured numbers —
> because the next person's afternoon is worth more than my vanity.

---

### 📫 How to Reach Me

- GitHub: [@Alexander390370](https://github.com/Alexander390370)
- Email: 3424672413@qq.com
- zhangjiulong130@gmail.com

---

*"Bringing AI from the cloud to the edge, one device at a time."*
