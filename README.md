<a href="https://kevin200010.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Kevin Patel, AI/ML Engineer. I build AI systems that show their work." src="assets/banner-dark.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://kevin200010.github.io/"><img src="https://img.shields.io/badge/Portfolio-kevin200010.github.io-7cf0c5?style=for-the-badge&labelColor=08090c" alt="Portfolio"></a>
  <a href="https://kevin200010.github.io/Kevin_Patel_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-a78bfa?style=for-the-badge&labelColor=08090c" alt="Resume"></a>
  <a href="https://www.linkedin.com/in/connect-kevin-patel/"><img src="https://img.shields.io/badge/LinkedIn-connect--kevin--patel-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=08090c" alt="LinkedIn"></a>
  <a href="https://medium.com/@kevin18patel"><img src="https://img.shields.io/badge/Medium-@kevin18patel-eceef1?style=for-the-badge&logo=medium&logoColor=white&labelColor=08090c" alt="Medium"></a>
  <a href="mailto:kevin18patel@gmail.com"><img src="https://img.shields.io/badge/Email-kevin18patel@gmail.com-eceef1?style=for-the-badge&logo=gmail&logoColor=white&labelColor=08090c" alt="Email"></a>
</p>

AI/ML engineer with **5+ years** shipping agentic workflows, retrieval and validation layers, document intelligence, forecasting and real-time vision across healthcare, compliance, retail and enterprise. I care most about the unglamorous part: **grounding, evaluation, and saying so when the data says no.**

| **5+** years shipping ML & GenAI | **7.3×** faster time-to-first-token | **60%** less manual compliance work | **675+** companies profiled with GenAI |
|:---|:---|:---|:---|
| since 2021 | Ring Attention, 8 devices @ 32k | CompliTru AI multi-agent platform | Westlake Chemical segmentation |

## Right now

- **Curie, Founding AI Engineer (telehealth).** Evidence retrieval and patient-onboarding search for agentic healthcare assistance, with a clinician-review-first design: every guidance draft traces back to a curated source and reaches patients only after a provider approves it.
- **RICEFW Technologies, Senior AI Engineer (retail AI).** Invoice-to-inventory extraction, real-time produce recognition and per-SKU forecasting for a multi-tenant POS, plus multi-agent RFP/RFE and ticket-intelligence services on Cloud Run.

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Ring Attention × long-context RAG</h3>
      <sub>RESEARCH · MLX · Qwen3-4B</sub>
      <p><b>7.3×</b> faster time-to-first-token on 8 devices. A 32k-token RAG prompt drops from 27.9 s to 3.8 s with zigzag sharding, and the logits match normal prefill.</p>
      <a href="https://github.com/kevin200010/ring-attention-ttft">Code &amp; results →</a>
    </td>
    <td width="50%" valign="top">
      <h3>Dossier</h3>
      <sub>PRODUCT · IN DEVELOPMENT · React Native, FastAPI, Claude</sub>
      <p>One master career profile, truthful role-specific resumes. The LLM writes wording only; every bullet cites its source record and a grounding check flags anything unsupported.</p>
      <sub>Private repo, demo on request</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Medical Evidence Agent</h3>
      <sub>HEALTHCARE AI · LangGraph</sub>
      <p>Asks a clarifying question when needed, then answers with citations from four tiers of sources: PubMed, Cochrane, StatPearls, 16 guideline bodies, FDA labels. 12 clinical calculators are computed in code, never by the model.</p>
      <a href="https://github.com/kevin200010/search-med-agent">Code →</a>
    </td>
    <td valign="top">
      <h3>PII Guard</h3>
      <sub>PRIVACY TOOL · Rust, Tauri, ONNX</sub>
      <p>A Windows sidebar that flags personal data as you type or copy it, before it reaches a chatbot or a ticket. Regex fast-path plus a local DeBERTa NER model; fully offline.</p>
      <a href="https://github.com/kevin200010/PII-Gaurd">Code →</a>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>CompliTru AI</h3>
      <sub>ENTERPRISE · GMS · LangGraph, ECS Fargate, OpenSearch</sub>
      <p>Multi-turn agentic platform that answers compliance questions, runs cost analysis and triggers security scans. <b>60%</b> less manual work, <b>35%</b> higher task success; grounded RAG <b>40%</b> faster.</p>
      <sub>Proprietary</sub>
    </td>
    <td valign="top">
      <h3>Civic Pulse DPI</h3>
      <sub>SYSTEMS DESIGN · FastAPI, Kafka, Qdrant</sub>
      <p>Event-driven backend that ingests, clusters and deduplicates multilingual citizen grievances at population scale. Int8 quantization cuts vector RAM 75%.</p>
      <a href="https://github.com/kevin200010/civic-pulse-dpi">Code →</a>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Real-time voice assistant</h3>
      <sub>VOICE AI · Amazon Nova Sonic, Bedrock</sub>
      <p>Bidirectional speech-to-speech streaming with knowledge-base and benefits-policy tool calls mid-conversation, deployed on EC2 behind NGINX.</p>
      <a href="https://github.com/kevin200010/nova-sonic-application">Code →</a>
    </td>
    <td valign="top">
      <h3>Inverse DNN for engineering design</h3>
      <sub>SIEMENS CAPSTONE · PyTorch</sub>
      <p>Forward classifier plus inverse network and mixture density network to predict Pareto-optimal designs: 15% shorter design iterations, <b>$220K</b> projected loss avoided.</p>
      <a href="https://github.com/kevin200010/STT-890-Capstone-Siemens">Code →</a>
    </td>
  </tr>
</table>

<p align="right"><a href="https://kevin200010.github.io/#work">All 14 projects, with animated demos, on the portfolio →</a></p>

## Research spotlight: can Ring Attention make long RAG prompts fast?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ring-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/ring-light.svg">
  <img alt="Time to first token falls from 27.9 s on 1 device to 3.8 s on 8 devices with zigzag Ring Attention" src="assets/ring-dark.svg" width="640">
</picture>

Zigzag sharding fixes causal load imbalance and lifts the 8-device speedup from 5.0× to 7.3× (91% scaling efficiency at 32k tokens), and KV memory per device drops 4.8 GB → 1.2 GB on 4 devices. [Methodology and raw data →](https://github.com/kevin200010/ring-attention-ttft)

## Experience

| | Role | |
|:---|:---|:---|
| **Curie** | Founding AI Engineer | Jul 2026 – now |
| **RICEFW Technologies** | Senior AI Engineer | Mar 2026 – now |
| **Global Mobility Services** | AI Engineer | Jan 2024 – Mar 2026 |
| **Siemens** | ML Engineer · Capstone | Dec 2023 – Apr 2024 |
| **Westlake Chemical** | Data Scientist · Capstone | Aug 2023 – Jan 2024 |
| **VERN.ai** | AI Engineer | Aug 2022 – Dec 2023 |
| **India Meteorological Department** | Data Scientist | May 2021 – Jun 2022 |

- 🎓 Master's in Data Science, Michigan State University · Bachelor's in Computer Science, Pandit Deendayal Energy University
- 🏆 Best Presentation & Visualization Award, AGRI Datathon (HDSI Data Initiative), 2024

## Writing

- [Stop Guessing Which LLM Is Right: Let Them Decide Together](https://medium.com/@kevin18patel/stop-guessing-which-llm-is-right-let-them-decide-together-6cb18d91e6c2) · Jan 2026
- [Embeddings in GenAI: The Invisible Engine Powering LLMs, RAG, and Multi-Agent Systems](https://medium.com/@kevin18patel/embeddings-in-genai-the-invisible-engine-powering-llms-rag-and-multi-agent-systems-d9157ec94f26) · Dec 2025
- [Diffusion Models and DreamBooth: Fine-Tuning Stable Diffusion with PyTorch](https://medium.com/@kevin18patel/diffusion-models-and-dreambooth-fine-tuning-stable-diffusion-with-pytorch-52665c9fcae5) · Aug 2025
- [Fine-Tuning a Large Language Model on an Instruction Dataset](https://medium.com/@kevin18patel/unveiling-the-power-of-language-fine-tuning-a-large-language-model-on-an-instruction-dataset-e955aa55e0fd) · Apr 2024

## Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=python,go,ts,pytorch,tensorflow,fastapi,postgres,kafka,docker,aws,gcp,azure,terraform,react,rust,linux&perline=16" alt="Python, Go, TypeScript, PyTorch, TensorFlow, FastAPI, PostgreSQL, Kafka, Docker, AWS, GCP, Azure, Terraform, React, Rust, Linux">
</p>

- **Agentic AI & GenAI:** LangGraph · LangChain · tool calling · multi-agent orchestration · RAG · hybrid reranking · grounded generation · structured extraction · LLM evaluation · MCP · Bedrock / Nova Sonic · Azure OpenAI · OpenAI / Gemini / Claude
- **Machine learning:** PyTorch · TensorFlow · Hugging Face · LoRA / QLoRA · scikit-learn · LightGBM · XGBoost · forecasting · computer vision · NER
- **Backend & data:** Python · Go · SQL · FastAPI · PostgreSQL · pgvector · Qdrant · ChromaDB · Kafka · PySpark · Docker · Terraform · CI/CD

<p>
  <a href="https://www.kaggle.com/kevinpatel12345">Kaggle</a> ·
  <a href="https://leetcode.com/u/kevin18patel/">LeetCode</a> ·
  <a href="https://twitter.com/kevinpatel27842">X / Twitter</a>
</p>

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=kevin200010&show_icons=true&hide_border=true&theme=transparent&title_color=7cf0c5&icon_color=a78bfa&text_color=9499a6" alt="GitHub stats">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs?username=kevin200010&layout=compact&hide_border=true&theme=transparent&title_color=7cf0c5&text_color=9499a6" alt="Top languages">
</p>

<sub>Open to senior AI engineering roles and research collaborations · <a href="https://kevin200010.github.io/#contact">get in touch</a></sub>
