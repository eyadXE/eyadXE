# Eyad Magdy Kamal

**AI Engineer · LLM agents, RAG and computer vision · IEEE-published researcher**

I build AI systems and measure whether they work. What I love most is **interpretability**: finding out why a model gave the answer it did. You can [open up a small neural network](https://eyadxe.github.io/#inside) on my site. Currently an **AI Engineering Resident at Finaira** (fintech) and an open-source research contributor at **Cohere Labs** (AI safety and interpretability). BSc Computer Science at MSA University, Cairo, GPA 3.7, graduating in 2027.

**Open to AI Engineer, ML Engineer and LLM Developer roles.**

[![Portfolio](https://img.shields.io/badge/Portfolio-eyadxe.github.io-4f46e5?style=flat-square)](https://eyadxe.github.io) [![LinkedIn](https://img.shields.io/badge/LinkedIn-eyad--magdy-0a66c2?style=flat-square)](https://www.linkedin.com/in/eyad-magdy/) [![Email](https://img.shields.io/badge/Email-eyadmagdywork%40gmail.com-444444?style=flat-square)](mailto:eyadmagdywork@gmail.com)

**Jump to:** [Start here](#start-here) · [LLM agents](#llm-agents) · [RAG and NLP](#rag-and-nlp) · [Computer vision](#computer-vision-and-deep-learning) · [Full-stack AI](#full-stack-ai-products) · [Publications](#publications) · [Experience](#experience)

## Start here

Three projects that show how I work.

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/eyadXE/FinexaAgent"><img src="assets/finexa.png" alt="Finexa dashboard with revenue, expenses and spending by category"></a>
      <h3><a href="https://github.com/eyadXE/FinexaAgent">Finexa</a></h3>
      <p>An accountant for small businesses, living in Telegram, in Arabic and English.</p>
      <p><b>How:</b> turns a message or voice note into <b>14 accounting fields</b>, checks them against 5 rules, and learns each owner's vocabulary.</p>
      <p><sub>LangChain · Groq · Whisper · FastAPI</sub></p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/eyadXE/banking-assistant"><img src="assets/banking.png" alt="A prompt-injection request is escalated to a human and the balance stays at $420.50"></a>
      <h3><a href="https://github.com/eyadXE/banking-assistant">Banking assistant</a></h3>
      <p>A chat assistant whose transfer limits live in code, where no prompt can change them.</p>
      <p><b>Result:</b> the right outcome in <b>15 of 15</b> evaluation cases, including a prompt-injection attack. <a href="https://eyadxe.github.io/#guard">Try to break it</a>.</p>
      <p><sub>Tool calling · Gemini · FastAPI</sub></p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/eyadXE/AnatoMotion"><img src="assets/anatomotion.png" alt="Touch-free 3D anatomy viewer"></a>
      <h3><a href="https://github.com/eyadXE/AnatoMotion">AnatoMotion</a></h3>
      <p>A 3D anatomy tutor controlled by hand, pen and gaze through one webcam.</p>
      <p><b>Result:</b> a CNN trained from scratch, with false positives in a real empty room cut from <b>368 to 0 in 452 frames</b>.</p>
      <p><sub>OpenCV · MediaPipe · ONNX · React</sub></p>
    </td>
  </tr>
</table>

## LLM agents

| Project | What it shows | Stack |
|---|---|---|
| [**Finexa**](https://github.com/eyadXE/FinexaAgent) | Accounting assistant for small businesses, working through Telegram in Arabic and English. Takes text, voice notes and receipt photos, and learns each user's categories. | FastAPI · LangChain · Groq · Railway |
| [**Support agent**](https://github.com/eyadXE/support-agent-langgraph) | E-commerce agent that answers from tools and documents, and pauses for human approval before any refund. Evaluated with an LLM judge, and rebuilt in n8n for comparison. | LangGraph · RAG · n8n · Docker |
| [**Banking assistant**](https://github.com/eyadXE/banking-assistant) | Transfer limits are enforced in code, not in the prompt, so a documented prompt-injection attack moves no money. 15 test cases score both the outcome and the process. | Tool calling · Gemini · FastAPI |

## RAG and NLP

| Project | What it shows | Stack |
|---|---|---|
| [**RAG vs. long context**](https://github.com/eyadXE/NLP_Project/blob/main/NLP_Project/REPORT.md) | A study over 12,000 LLM calls. At 32k tokens, dense retrieval was more accurate than the full document with 25x fewer input tokens. | Ollama · BGE · BM25 |
| [**AI-Gov**](https://github.com/eyadXE/AI-Gov) | Privacy gateway that detects personal data, replaces it before the LLM call, and blocks the request if anything would leak. | GLiNER · Chroma · FastAPI |
| [**WikiSearch**](https://github.com/eyadXE/WikiSearch_RAG_App) | Question answering grounded in Wikipedia, with each retrieval step written by hand instead of hidden in a framework. | Groq · FastAPI |
| [**RKO**](https://github.com/eyadXE/RKO) | Matches a CV to live job posts, with a TF-IDF search engine built from scratch. *Joint project with [Adel Sobhy](https://github.com/AdelSobhy).* | Llama 3.3 · FastAPI · Streamlit |

## Computer vision and deep learning

| Project | What it shows | Stack |
|---|---|---|
| [**Facial emotion recognition**](https://github.com/eyadXE/Face_Emotion_Recognition) | Four custom networks against four pretrained ones. The calibrated ensemble reaches 72.8% on FER2013, with significance tests and an API. | PyTorch · ONNX · Docker |
| [**AnatoMotion**](https://github.com/eyadXE/AnatoMotion) | Real-time hand, face and gaze tracking on a laptop CPU, with a user study. | OpenCV · MediaPipe · React |
| [**What accuracy doesn't tell you**](https://github.com/eyadXE/what-accuracy-doesnt-tell-you) | Seven models show how calibration and out-of-distribution behaviour hide behind one accuracy number. [Read the article](https://eyadxe.github.io/blog.html). | PyTorch |
| [**Chest X-ray classification**](https://github.com/eyadXE/Pneumonia-APP) | Five architectures over four classes. I led the team and built the best model, EfficientNet-B3 with attention (97.3%). [Live demo](https://huggingface.co/spaces/eyad222/Pnu_App). | PyTorch · Hugging Face |
| [**Self-driving car**](https://github.com/eyadXE/Self-Driving-Car) | Steers a simulated car from camera images by imitating a human driver. | PyTorch · Flask |

## Full-stack AI products

| Project | What it shows | Stack |
|---|---|---|
| [**Production planning**](https://github.com/eyadXE/ai-production-planning-system) | Turns a plain-language request into a priced production plan. The LLM only reads the request; a rules engine computes every number and people approve it. | Next.js · FastAPI · SQLAlchemy |
| [**Document checks**](https://github.com/eyadXE/hospitality-operations-demos) | Reads invoices and passports locally with OCR, then approves or flags them with explicit rules. | Tesseract · FastAPI |
| [**Budget management**](https://github.com/eyadXE/budget-management-system) | From requirements to a working demo, with spending limits, approval routing and an audit trail. | FastAPI · Docker |

[See all repositories](https://github.com/eyadXE?tab=repositories)

## Publications

1. **Where Does Redundancy Live? A Level-Aware Benchmark of RAG Context Compression.** Presented at ICCTA 2026, Alexandria, December 2026.
2. **Characterizing Redundancy in RAG: A Taxonomy of Semantic and Inferential Overlap.** MIUCC 2026, IEEE. [DOI](https://doi.org/10.1109/MIUCC70118.2026.11794671)
3. **A Hybrid Oversampling Framework for Addressing Class Severe Imbalance in Network Intrusion Detection Systems Using Dynamic SMOTE.** ICAIII 2026, IEEE. [DOI](https://doi.org/10.1109/ICAIII69475.2026.11521185) · [Code](https://github.com/eyadXE/DSmote) · [Demo](https://huggingface.co/spaces/eyad222/DSMOTE)
4. **From Data to Defense: An Analytical Overview of Machine and Deep Learning Models for Network Intrusion Detection Systems.** ICAIII 2026, IEEE. [DOI](https://doi.org/10.1109/ICAIII69475.2026.11521722)

## Experience

| Role | Where | When |
|---|---|---|
| AI Engineering Resident | Finaira, Cairo | Oct 2026 – present |
| Open-source research contributor | Cohere Labs, remote | 2026 – present |
| AI and automation intern | Exology Pioneer Program, Cairo | Mar – Aug 2026 |
| Machine learning intern | Orange Digital Center Egypt, Cairo | Sep – Oct 2024 |

## Skills

- **LLM engineering:** LangChain, LangGraph, tool calling, RAG, structured outputs, evaluation, guardrails
- **Machine learning:** PyTorch, TensorFlow, scikit-learn, Hugging Face, ONNX, OpenCV, MediaPipe
- **Software:** Python, C, C++, SQL, FastAPI, Docker, PostgreSQL, MongoDB, Git, GitHub Actions, AWS

**Certifications:** Machine Learning Specialization (Stanford and DeepLearning.AI) · CCNA courses (Cisco) · Mathematics for ML: Linear Algebra (Imperial College London)

**Languages:** Arabic (native) · English (C1)

---

**Hiring?** The quickest way to reach me is [eyadmagdywork@gmail.com](mailto:eyadmagdywork@gmail.com).
