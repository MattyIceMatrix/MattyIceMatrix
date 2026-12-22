<a href="https://github.com/MattyIceMatrix">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="dark_mode.svg">
    <img alt="Matthew Moore — neofetch-style profile card" src="light_mode.svg">
  </picture>
</a>

## `$ whoami`

Edge AI and AI-governance engineer in Kaiserslautern, Germany. Eight years U.S. Army, now enterprise IT by day and AI systems the rest of the time.

I build in one direction: **AI you can hold accountable.** As agents start touching real infrastructure, the hard problem stops being capability and becomes evidence — can you prove what a system was allowed to do, what it actually did, and that a human stayed in the loop? Everything below is some part of that answer, or the edge hardware it has to run on when the network is gone.

**Start here →** [VLC-1](https://github.com/MattyIceMatrix/vlc-1) (the open specification) · [LANTERN](https://github.com/MattyIceMatrix/lantern) (the edge build) · [Project Atlas](https://github.com/MattyIceMatrix/project-atlas) (what's next)

---

## `$ ls ~/projects`

32 repositories, not counting forks: 9 public, 23 private. Private projects are listed by what they do; their code, methods and results are shared only on request, under NDA where needed.

### ⚡ Edge AI

| Project | What it does | Stack |
|---|---|---|
| **[LANTERN](https://github.com/MattyIceMatrix/lantern)** ![public](https://img.shields.io/badge/public-2ea043) | Offline edge-AI kit for flood search and rescue: perception, mission agents and a local LLM that keep working when the mobile network is gone. Phase 0 prototype, built in the open against the 2021 Ahr valley flood as the reference scenario. | `Python` `Jetson` `ROS 2` |
| **[tinyquant](https://github.com/MattyIceMatrix/tinyquant)** ![public](https://img.shields.io/badge/public-2ea043) | INT8 quantization and a C inference engine for running small models on constrained hardware. | `C` `Python` |
| **KRYPTON · Proving Ground** ![private](https://img.shields.io/badge/private-30363d) | Safety and validation tooling for machine-learning models that run on industrial machine controllers. Research prototype on simulated data. | `Python` `ONNX` `Edge inference` |
| **Bounce AI** ![private](https://img.shields.io/badge/private-30363d) | On-device basketball shooting coach (*Biomechanical Observation Unit for Neural Coaching at the Edge*). | `Python` `C` `TFLite` |

### 🔒 AI governance and formal verification

| Project | What it does | Stack |
|---|---|---|
| **[VLC-1](https://github.com/MattyIceMatrix/vlc-1)** ![public](https://img.shields.io/badge/public-2ea043) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22728393.svg)](https://doi.org/10.5281/zenodo.22728393) | Open specification and conformance checker for proving an AI audit log is complete, not just tamper-evident. Free to use, free to score against — [moore-labs.com](https://moore-labs.com). | `Python` `Coq` |
| **OCTA Observer / Sentinel** ![private](https://img.shields.io/badge/private-30363d) | Formally verified runtime enforcement for AI systems on Linux. Part of OCTA — *Observe, Connect, Transform, Adapt*. The Linux-tier decision function, its evidence journal and the classifier between a raw syscall argument and the proved decision are machine-checked, with harnesses binding each proof to the C that ships in the eBPF object and live-kernel measurement of the residual left at every step. | `Coq` `C` `eBPF` `Rust` |
| **OCTA Gateway** ![private](https://img.shields.io/badge/private-30363d) | A self-hosted gateway that governs what applications and AI agents may do, deployed inside the customer's own environment: classifies traffic, enforces need-to-know and deny-first policy, gates AI actions and egress, and keeps a tamper-evident record an auditor can check. Payloads never leave; only posture counters do. Policy replicates between gateways as a signed hash chain. | `Rust` |
| **MooreOS** ![private](https://img.shields.io/badge/private-30363d) | An experimental x86-64 kernel in Rust where privileged actions are decided at a single choke point before they run. Built and boot-tested under QEMU in CI; Merkle-attested logs; a TLS 1.3 client that sends nothing to a server whose certificate chain, host name and dates don't all check out. Research kernel, emulator only. | `Rust` `no_std` `QEMU` |
| **BULWARK** ![private](https://img.shields.io/badge/private-30363d) | Enforcement, scanning and incident intelligence for AI systems — chokepoints rather than a content filter. Every agent action is judged before it runs and written to a hash-chained ledger, under a policy pack whose rules each trace to a real incident and a regulatory control, with cross-sector correlation and posture escalation above it. | `Python` `Static analysis` |
| **[OCTA Voice Key](https://github.com/MattyIceMatrix/octa-voice-key)** ![public](https://img.shields.io/badge/public-2ea043) | A USB key that governs what an AI agent may do to your machine. You speak an intent; the key classifies it, reads destructive actions back aloud, and mints a single-use approval bound to the exact change shown — then signs a hash-chained record of every decision, including the ones it refused. Deny-by-default, keys never leave the secure element, rules machine-checked in Coq and cross-checked against a `no_std` Rust implementation. Design and simulation complete (625 tests, 22 machine-checked Coq proofs); **no hardware exists yet**, and every electrical and latency figure is modelled, not measured. | `Python` `Rust` `Coq` `RK3576` |

### 🏭 Compliance software

| Project | What it does | Stack |
|---|---|---|
| **Moore Labs** ![private](https://img.shields.io/badge/private-30363d) | Offline, bilingual (German/English) compliance and security tools for European companies: EU AI Act, Cyber Resilience Act, NIS2, DORA, GDPR and e-invoicing. | `Python` |
| **ATLAS HR** ![private](https://img.shields.io/badge/private-30363d) | Enterprise HR platform — recruitment, retention, compensation, performance and workforce planning, with a policy assistant and an EU AI Act governance console. Live on edge-serverless infrastructure; demonstration data is synthetic. | `Workers` `D1` `Workers AI` |

### 🗺 Engineering plans

| Project | What it does | Stack |
|---|---|---|
| **[Project Atlas](https://github.com/MattyIceMatrix/project-atlas)** ![public](https://img.shields.io/badge/public-2ea043) | Public catalogue of 121 build-ready project briefs across 16 tracks, from edge AI, generative AI and AI safety to cyber defence, MLOps and geospatial. Each one sized, phased and gated, so the scope is fixed before any code is written. | `Markdown` `YAML` |

### 🌐 Live web apps

| App | What it is |
|---|---|
| **[MineDime Terminal](https://mattyicematrix.github.io/minedime/)** | Commodity intelligence terminal with a quant research lab. Simulated data. |
| **[Wochenkorb](https://mattyicematrix.github.io/wochenkorb/)** | Weekly ALDI SÜD and LIDL deals, a budgeted shopping list and recipes built from the deals. |

### 🛠 Tooling I build for myself

| Project | What it is |
|---|---|
| **Moore Ecosystem** ![private](https://img.shields.io/badge/private-30363d) | A read-only layer over these repositories: it records what each project claims, re-runs the evidence behind each claim, and publishes one verification record, without ever writing into the projects it checks. |
| **EMBERWATCH** ![private](https://img.shields.io/badge/private-30363d) | A never-ending local training range: DevOps, AI/ML and architecture missions run from VS Code, with XP, ranks and a C++ mastery track aimed at edge work. |

### 🎓 Coursework projects (Udacity · MS in AI track)

32 graded projects passed, each reviewed against a rubric. Ten nanodegree certificates earned: Agentic AI · Agentic AI Engineer with LangChain and LangGraph · AI Programming with Python · Artificial Intelligence · Data Analyst · Deep Learning · Generative AI · Introduction to Machine Learning with PyTorch · Introduction to Machine Learning with TensorFlow · Natural Language Processing. Plus courses in Model Context Protocol, Building Convolutional Neural Networks for Computer Vision, Embedded Systems and Robotics Fluency, and AI Governance, Policy and the Public Good.

| Area | Projects |
|---|---|
| **Agentic AI and LLM systems** | AI Red-Teaming · AgentsVille Trip Planner (multi-agent travel assistant) · AI-Powered Agentic Workflow for Project Management · Beaver's Choice Paper Company (multi-agent inventory, quoting and sales) · Report-Building Agent · Autonomous Knowledge Agent · PriceScout (agentic analyst, Model Context Protocol) · EcoHome Energy Advisor (LangGraph) · Market Research Agent · NASA Mission Intelligence (RAG-based chat system) · OmniTrainer (multimodal customer service trainer) · Teaching an LLM to Count |
| **Machine learning, deep learning, NLP and classical AI** | Build an Adversarial Game Playing Agent · Build a Forward-Planning Agent · Build a Sudoku Solver · Part of Speech Tagging · Machine Translation · DNN Speech Recognizer · Build a Transformer-Based Q&A System · Landmark Classification & Tagging for Social Media · Synthetic Handwriting Generator for CAPTCHA Systems · Diabetes Risk Prediction with PyTorch · Model Salary Data with Linear Regression · Create Your Own Image Classifier, PyTorch (CIFAR-10 CNN, 88.6% test accuracy) · Create Your Own Image Classifier, TensorFlow · Transformers for Movie Review Sentiment Analysis (76.8% test accuracy) · Finding Donors for CharityML · Creating Customer Segments with Arvato · A Data-Driven Approach to AI and Python |
| **Data analysis** | Investigate a Dataset · Real World Data Wrangling with Python · Communicate Data Findings |

### 🗂 Earlier prototypes (2026)
Single-file web apps from the first phase of Moore Labs, all private: **OCTA Systems** (AI-governance dashboard), **SnapWave** (Wi-Fi planning and IoT fleet management), **Earth: Solved** (planetary scenario modelling), **ShellForge** (IT training) and **Precision Procurement Academy** (procurement training).

### 🤝 Open-source contributions
Gateway audit-log reports to Maxim AI (Bifrost, **fixed upstream**), the Linux Foundation's agentgateway (**fixed upstream**), IBM, NVIDIA, Docker (fix PR open) and Lasso Security; a comment on the LF Decentralized Trust Proof-of-Control draft; and the outside reviewers who have improved VLC-1. **[Full list →](CONTRIBUTIONS.md)**

### 📐 Standards and working groups
Tracking and contributing where agent audit evidence is being specified: IETF audit-architecture drafts, LF Decentralized Trust Proof-of-Control, and the AAIF governance, risk and regulatory working group. VLC-1 exists because a standard nobody can check isn't a standard.

---

## `$ cat ~/.contact`

Open to edge AI and generative AI engineering work, remote, based in Germany long-term. Secret clearance held during service (2016–2024), now expired.

📫 **hello@moore-labs.com** · 🌐 **[moore-labs.com](https://moore-labs.com)** · 💼 **[LinkedIn](https://www.linkedin.com/in/matthew-moore-35b982212/)**

*If you're building AI that has to answer for itself, open an issue on VLC-1 or send a log — I'll score it.*
