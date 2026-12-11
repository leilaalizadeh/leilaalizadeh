<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=32&duration=3500&pause=800&color=0969DA&center=true&vCenter=true&width=600&lines=Hi%2C+I'm+Leila+Alizadeh;Deep+Learning+%7C+Computer+Vision;Medical+Imaging+%7C+LLMs+%26+RAG" alt="Typing SVG" />

---

<a href="https://github.com/leilaalizadeh"><img src="https://img.shields.io/badge/GitHub-leilaalizadeh-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://www.linkedin.com/in/leila-alizadeh-3b3b6996"><img src="https://img.shields.io/badge/LinkedIn-Leila_Alizadeh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="./Leila_Alizadeh_AI_ML_Resume.pdf"><img src="https://img.shields.io/badge/Download_CV-PDF-FF5722?style=for-the-badge" alt="CV" /></a>
<a href="mailto:alizadehleila94@gmail.com"><img src="https://img.shields.io/badge/Email-alizadehleila94%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

---

</div>

## About Me

Computer engineer with an **M.Sc. in Artificial Intelligence and Data Analytics** and **seven years of production software experience**.

- 🎓 MSc in **Computer Engineering (AI & Data Analytics)** – Politecnico di Torino
- 🔬 Focus on **deep learning for medical imaging**, computational pathology and whole-slide image analysis
- 🧠 Building **retrieval and LLM systems** (RAG, GraphRAG, semantic search) measured on purpose-built evaluation sets
- 🏗️ Background as a **full-stack developer** (C#, ASP.NET, Django) shipping systems for healthcare facilities
- 📍 Based in **Turin, Italy**

---

## Education

| Degree | Institution | Period | Notes |
|---|---|---|---|
| **MSc Computer Engineering – AI & Data Analytics** | Politecnico di Torino | 2023 – 2026 | Thesis: Semi-automated computation of HISTALDO-B2R from CYP11B2-stained whole-slide images |
| **BSc Information Technology Engineering** | Azarbaijan Shahid Madani University | 2013 – 2017 | Capstone: AI-integrated pharmaceutical information platform |

### 🔬 Master's Thesis

**"Semi-automated computation of HISTALDO-B2R from CYP11B2-stained whole-slide images"**, supervised by Prof. Francesco Ponzio and Prof. Santa Di Cataldo.

Developed a deep learning method that segments aldosterone-producing nodules in adrenal whole-slide images and computes the **HISTALDO-B2R** ratio, a marker of lesion dominance in primary aldosteronism that pathologists currently measure by hand.

- Trained a **U-Net** on pathologist annotations from **43 patients (182 slides)** with patient-level splits: **pixel Dice 0.881** in five-fold cross-validation.
- Built the slide-to-patient pipeline: tiling, Macenko normalisation, nodule extraction, diameter measurement and per-patient ratio. On **7 held-out patients** it detected **32 of 35 nodules**, with diameter bias +0.055 mm (95% limits **−1.46 to +1.56 mm**).
- In collaboration with **Molinette Hospital (AOU Città della Salute e della Scienza di Torino)**, as part of a research project funded by **Fondazione CRT**.

---

## Experience

**Full Stack Developer · Intellihoma**  
*Sep 2019 – Sep 2023*

- Built and deployed **Grammidor**, a multimedia translation platform for text, video and audio (Python, Django)
- Developed **oPrema**, a preventive maintenance system for university and meteorological equipment (C#, ASP.NET MVC, AngularJS)

**Full Stack Developer · Aftab-e-Shafa**  
*Apr 2016 – Sep 2019*

- Developed **iPrim**, an inspection management system for medical equipment across **ten healthcare facilities**
- Built Windows applications (**SCMS**, **SPCMS**) in C# and .NET for polyclinics and medical offices

---

## Projects

### AI, LLM & Computer Vision Projects

| Repository | Description | Tech |
|---|---|---|
| [paper_rag](https://github.com/leilaalizadeh/paper-rag) | **RAG system built from scratch** answering questions about PDFs and slides with page-level citations; **GraphRAG** raised correct answers from 15/16 to **16/16**; 57 unit tests with CI | `Python` `ChromaDB` `pgvector` `Ollama` `Docker` `Streamlit` |
| [semantic_search](https://github.com/leilaalizadeh/Semantic_Search) | Product search over **5,000 Amazon products** (keyword, embeddings, FAISS/HNSW, BM25, hybrid); hand-labeled eval set lifted **nDCG@10 from 0.56 to 0.73**; RAG precision **58% → 91%** | `PyTorch` `sentence-transformers` `FAISS` `FastAPI` |
| [langchain_rag](https://github.com/leilaalizadeh/langchain-rag) | The same RAG system **rebuilt with LangChain** and measured the same way (LangChain top-1 retrieval 13/16 vs 12/16), then extended with a tool-calling **LangGraph agent** with memory and a guardrail that stopped made-up citations (refusals 2/4 → 4/4) | `Python` `LangChain` `LangGraph` `Ollama` |
| [tenant_bias_LLM](https://github.com/leilaalizadeh/Tenant-bias-LLM) | **Bias audit of two open-weight LLMs** across 4,800 tenant-screening decisions, isolating gender, national background and income effects | `Python` `LLMs` `Prompt Engineering` `Statistics` |
| Glomeruli Segmentation | **YOLOv8x-seg** glomeruli segmentation in kidney WSIs (**0.993 mAP50**, 0.926 Dice) and unsupervised necrotization profiling with **DINOv2** embeddings | `YOLOv8` `DINOv2` `PyTorch` `HDBSCAN` |
| [visual place recognition](https://github.com/leilaalizadeh/VPR) | **Adaptive re-ranking for Visual Place Recognition**: benchmarked 4 models with 3 image matchers on 4 city datasets; re-ranking doubles accuracy for a weak model (NetVLAD Recall@1 27% → 54%) but can hurt a strong one. An adaptive trigger (inlier count plus descriptor margin) kept the accuracy of always re-ranking while cutting matching time by up to 38% for NetVLAD and 90–95% for MegaLoc | `PyTorch` `FAISS` `SuperGlue` `LoFTR` `LightGlue` |

---

## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,opencv,cs,dotnet,postgres,fastapi,django,react,docker,git,github,githubactions,linux&perline=8" alt="Tech stack" />

</div>

| Domain | Technologies |
|---|---|
| **Languages** | Python, C#, SQL |
| **LLMs & Retrieval** | RAG, GraphRAG, LangChain, LangGraph, AI agents and tool calling, knowledge graphs, embeddings, semantic search, FAISS, HNSW, BM25, hybrid search (RRF), fine-tuning, prompt engineering, LLM evaluation, Ollama, Anthropic / OpenAI APIs |
| **Deep Learning & Vision** | PyTorch, Hugging Face, sentence-transformers, U-Net, YOLOv8, DINOv2, CNNs, semantic and instance segmentation, digital pathology (whole-slide images), Macenko stain normalization |
| **Evaluation & Data** | Test set design, data labeling, inter-annotator agreement, nDCG, Dice / IoU / mAP, agreement analysis, clustering (K-Means, HDBSCAN), NumPy, Pandas, scikit-learn, OpenCV |
| **Engineering** | Docker, PostgreSQL + pgvector, ChromaDB, FastAPI, Streamlit, pytest, Git, GitHub Actions (CI), SLURM / GPU training, ASP.NET Core, Entity Framework, Django, React |

---

## What I'm Working On

- 🔬 Deep learning for **computational pathology**
- 🧠 **LLM agents** and evaluation of retrieval systems
- 🚀 Looking for **ML / Computer Vision roles and PhD positions**

---

## Languages

| Language | Level |
|---|---|
| English | Fluent |
| Persian | Native |
| Turkish | Fluent |
| Italian | A2 |

---

## GitHub Stats

<div align="center">

<img src="https://github-readme-stats-fast.vercel.app/api?username=leilaalizadeh&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="Leila Alizadeh's GitHub Stats" height="170" />
<img src="https://streak-stats.demolab.com?user=leilaalizadeh&theme=tokyonight&hide_border=true" alt="Leila Alizadeh's GitHub Streak" height="170" />

<img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=leilaalizadeh&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Leila Alizadeh's Top Languages" />

</div>

---

## Contact

<div align="center">

<a href="mailto:alizadehleila94@gmail.com"><img src="https://img.shields.io/badge/Email-alizadehleila94%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/leila-alizadeh-3b3b6996"><img src="https://img.shields.io/badge/LinkedIn-Leila_Alizadeh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

</div>
