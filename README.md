# Julio Fuganti

**AI / Machine Learning Engineer · Applied ML Researcher · Startup Co-Founder**

University of São Paulo (USP), Brazil  
LinkedIn: <https://www.linkedin.com/in/julio-fuganti/> · Publications: <https://aclanthology.org/2026.semeval-1.401/> · <juliocesarfuganti@gmail.com>

I build machine learning systems across the model lifecycle, from experimental design and post-training to evaluation, inference, and application infrastructure. My work combines multilingual NLP, multimodal reasoning, and agentic systems with an engineering focus on reliability, computational efficiency, and measurable performance.

I study Data Science at the University of São Paulo (ICMC-USP), contribute to applied AI research at RAIA, and have co-founded AI-driven products. My experience spans academic collaborations, early-stage startups, and international engineering teams.

## Selected results

| Area | Outcome |
| :--- | :--- |
| Multilingual NLP — SemEval 2026 | Task 3 macro-F1: **0.333 → 0.492**; 7th of 16 complete-coverage systems |
| Agentic Text-to-SQL — TextToInsight | Spider 2.0 exact match: **20% → 50%** with iterative self-correction |
| Retrieval optimization — TextToInsight | **20% lower latency** and **23% fewer input tokens** in internal evaluations |
| Conversational AI — Remy.AI | Intent classifier: **0.97 macro-F1**, &lt;1 ms classification latency, &lt;10 KB memory footprint |
| Product validation — Remy.AI | **300+ real-world user interactions** |

## Research & publications

### Multilingual and multitask learning — SemEval 2026

**First author · Association for Computational Linguistics (ACL), 2026**

Paper: <https://aclanthology.org/2026.semeval-1.401/> · Research code: <https://github.com/Fugant1/UMUSP-SemEval2026-Task9>

In collaboration with the ALGORITMI Centre at the University of Minho, we investigated negative transfer in multilingual polarization detection across 22 languages and three subtasks. Our approach uses selective encoder fine-tuning to limit detrimental parameter sharing across languages and tasks. The specialist ensemble improved Task 3 macro-F1 and reduced cross-lingual performance dispersion (CV: 0.613 → 0.321).

### AGORA — Acoustic-Grounded Omni Reasoning for Affect

**Ongoing research · Multimodal post-training and reinforcement learning**

Research code: Not available until the submission.

Investigating acoustically grounded speech emotion recognition in large audio-language models using GRPO, parameter-efficient fine-tuning, and reward functions grounded in measurable speech features. The research explores how data quality, reward design, and acoustic verification influence model reasoning and robustness. Related work includes comparative evaluation of Audio Flamingo 3, Qwen2.5-Omni, and WhisperX + Mistral-7B on MELD and IEMOCAP.

### TextToInsight — Agentic database reasoning

**Co-author · Brazilian Symposium on Databases (SBBD), 2026 · RAIA / ICMC-USP**

Paper: <https://sol.sbc.org.br/index.php/sbbd_estendido/article/view/44113/43876> · Open-source library: <https://github.com/gruporaia/TextToInsight>

Co-developed an 11-node LangGraph system for natural-language database querying, integrating schema retrieval, SQL generation, execution feedback, human-in-the-loop interaction, and automated visualization. My contributions include GraphRAG optimization, Critic–Planner self-correction, and evaluation on Text-to-SQL benchmarks.

## Product & engineering experience

| Project / organization | Engineering scope |
| :--- | :--- |
| [Remy.AI](https://remy-ai.com/) — Co-Founder / AI/ML Engineer | Conversational scam prevention for WhatsApp and Telegram; hybrid ML/LLM routing, RAG, messaging integrations, and cloud infrastructure. Selected by IPT for further development and validation. |
| [Houmy](https://houmy.tech/) — Co-Founder / Software & ML Engineer | Low-latency geospatial matchmaking and asynchronous service infrastructure using Rust, H3, Redis, PostgreSQL, and RabbitMQ. |
| EstateBotics — AI Engineer | Multi-agent speech processing and call analysis, LLM-driven lead reactivation, and backend integration for a German real-estate technology team. |

## Selected open-source projects

- **AGORA** — Multimodal reinforcement learning, acoustic grounding, and speech emotion recognition.
  <https://github.com/Fugant1/AGORA>
- **UMUSP — SemEval 2026** — Multilingual encoder specialization and shared-task evaluation.
  <https://github.com/Fugant1/UMUSP-SemEval2026-Task9>
- **TextToInsight** — Multi-agent Text-to-SQL, retrieval, iterative validation, and human feedback.
  <https://github.com/gruporaia/TextToInsight>
- **ML-TutorBot** — Multilingual ML education assistant with retrieval and modular agent workflows.
  <https://github.com/Fugant1/ML-TutorBot>
- **ML Model Factory** — Automated machine learning pipelines, optimization, and experiment tracking.
  <https://github.com/Fugant1/ml-model-factory>
- **Unfaker** — NLP-based screening of potentially misleading social media content through a browser extension and API.
  <https://github.com/Fugant1/Unfaker>

## Technical expertise

| Domain | Methods & tools |
| :--- | :--- |
| Model development & post-training | PyTorch, Hugging Face Transformers, PEFT / LoRA, SFT, GRPO, DPO, scikit-learn |
| Applied ML & research | Multilingual NLP, multimodal AI, speech processing, reward design, model evaluation, error analysis |
| LLM systems | LangGraph, LangChain, RAG, GraphRAG, multi-agent orchestration, vLLM |
| Software & infrastructure | Python, Rust, C/C++, SQL, FastAPI, PostgreSQL, Redis, RabbitMQ, Docker |
| Cloud & MLOps | AWS, Azure, MLflow, CI/CD, experiment tracking |

## Collaboration

Open to international AI/ML engineering opportunities, applied research collaborations, and technically ambitious early-stage teams working on model post-training, multimodal AI, or reliable ML systems.

LinkedIn: <https://www.linkedin.com/in/julio-fuganti/> · <juliocesarfuganti@gmail.com>
