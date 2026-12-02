<div align="center">
  <h1>Hi, I'm Utkarsh 👋</h1>
  <h3>Data Scientist | MS Data Science @ UW | IIT Bombay</h3>
  <p>An engineer by education and a data scientist by role, most interested in where the two meet.</p>

  <a href="https://www.linkedin.com/in/utkarsh-gupta1209/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat" alt="LinkedIn"></a>
  <a href="mailto:utg1209@uw.edu"><img src="https://img.shields.io/badge/Email-EA4335?logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://utg1209.github.io"><img src="https://img.shields.io/badge/Portfolio-255E63?style=flat" alt="Portfolio"></a>
</div>

---

### 👨‍💻 About me

I adapt to whatever domain the problem lives in. The common thread in my work is that I start with the problem and then pick the tool, not the other way around. Moving between chemistry, aviation, remote sensing and public health has made me good at translating a problem statement from one field into another.

I enjoy hands-on work that turns ML into something people actually use day to day.

📫 I'm **looking for internships**. If you're working on **LLMs, applied ML, interpretable AI or AI for science**, I'd like to hear from you.

* 🎓 **MS in Data Science**, University of Washington, Seattle (Sep 2026 to Jun 2028). B.Tech in Chemical Engineering with a CS minor, **IIT Bombay**.
* 💼 Data Scientist at **Air India (Tata Group)** from Nov 2024 to Sep 2026, working on LLM chatbots, NLP pipelines and route-level demand forecasting.
* 🏆 Led a 7-person team that won **Medic Mobile's track at AWS Breaking Barriers 2026** (top 12 in the US).
* 📄 Paper on hyperspectral unmixing with Prof. Soumyashree Kar, accepted as an oral presentation at **IEEE IGARSS 2026**.
* 🔭 Right now: building [Peak Finder](https://utg1209.github.io/Peak-Finder_DATA511/) for DATA 511 with three classmates.
<!-- TODO: optional "beyond the code" line (hobbies), if you want one like the reference profile -->

---

### 💼 At Air India

The code for these is internal to Air India, so there's nothing to link.

* **Flight operations analytics chatbot:** GPT-4 chatbot in Microsoft Teams, built on Azure and PostgreSQL. My NL2SQL pipeline answers plain-English questions in 8 seconds end to end, and 65+ OWASP-aligned guardrails plus two-layer input/output sanitization protect its 100+ non-technical users from prompt injection and data leakage.
* **Crew feedback intelligence pipeline:** RoBERTa-MNLI with bi-encoder retrieval and re-ranking classifies feedback across 10 behavioral dimensions at 97% accuracy, level with a frontier LLM at zero extra API cost. Runs on Databricks (PySpark, Azure DevOps, automated ingestion) over 100k+ entries, cutting days of manual work to a few hours.
* **Route-level demand forecasting:** PySpark feature pipeline over 1.1M+ records (spatial, statistical and holiday signals), tuned with Bayesian hyperparameter optimization to 5% MAPE. An autoencoder learns city embeddings from demographic and economic signals for cities with no history.

---

### 🚀 Featured projects

* **[Guideline to Form](https://github.com/UtG1209/Medic-Mobile---AWS-Breaking-Barrier-):** Turns a health guideline into a tested Community Health Toolkit form in about 4 minutes instead of weeks. Claude Haiku extracts the rules into a JSON logic model, Llama 4 Scout verifies them, and the form asks 48% fewer questions. Serverless on AWS (Bedrock, Lambda, API Gateway, DynamoDB, S3) at $0.07 per draft, passing 85 checks. Won Medic Mobile's track.
* **[Peak Finder](https://github.com/UtG1209/Peak-Finder_DATA511):** Trip planner for 23 famous hikes in 17 US national parks. It shows which quarter suits a trail and roughly what the trip costs, all from public data.
* **[axon](https://github.com/UtG1209/axon):** Personal AI assistant for my Mac, an Electron app in React and TypeScript on the Claude Agent SDK. Each "section" bundles skills, a tool policy and a default model; chats sync to a markdown vault you can browse as a graph, and Bash runs in the SDK's OS-level sandbox.
* **Cross-electrophile coupling:** 190 XGBoost models that predict DFT descriptors from 1024-bit Morgan fingerprints for phosphine ligand screening (median R² 0.86, best 0.96). With Prof. Debabrata Maiti, Chemistry, IIT Bombay.
<!-- TODO: ligand code is private. Add a link if you make a repo public or the paper comes out. -->
<!-- TODO: axon description is from its CLAUDE.md and HANDOFF.md; the repo README is still the Electron template. -->

---

### 🔬 Research

* **Hyperspectral unmixing** (CSRE, IIT Bombay, Jun 2025 to Feb 2026): *Hyperspectral Unmixing Algorithms with Explainability: An Assessment of Geometric and Deep Learning Methods*, oral presentation at IEEE IGARSS 2026. Benchmarked 63 algorithms on 4 datasets; DDPM-based augmentation cut endmember reconstruction error by 28%, closing 87% of the gap to the state of the art. 34 checkpoints compared with Hungarian matching, on a config-driven PyTorch framework covering 3 architectures.
* **Medical data augmentation** (KCDH, IIT Bombay, Jul to Oct 2023): a pipeline of three co-distillation diffusion models for augmenting and classifying medical data, measured against 4 baseline models with feature subset selection.
<!-- TODO: add the IGARSS paper link once it's on IEEE Xplore or arXiv. -->

---

### 🛠️ Tech stack and tools

**Cloud**
<p>
  <img src="https://img.shields.io/badge/AWS_Bedrock-232F3E?style=for-the-badge" alt="AWS Bedrock" />
  <img src="https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge" alt="AWS Lambda" />
  <img src="https://img.shields.io/badge/API_Gateway-FF4F8B?style=for-the-badge" alt="Amazon API Gateway" />
  <img src="https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge" alt="Amazon S3" />
  <img src="https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge" alt="Amazon DynamoDB" />
  <img src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge" alt="Azure DevOps" />
</p>

**Data and MLOps**
<p>
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" alt="Databricks" />
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="PySpark" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/CI%2FCD-555555?style=for-the-badge" alt="CI/CD" />
</p>

**LLMs and agentic AI**
<p>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claudecode&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/OpenAI_Agents_SDK-412991?style=for-the-badge" alt="OpenAI Agents SDK" />
  <img src="https://img.shields.io/badge/RAG-555555?style=for-the-badge" alt="RAG" />
  <img src="https://img.shields.io/badge/LoRA-555555?style=for-the-badge" alt="LoRA" />
</p>

**Machine learning**
<p>
  <img src="https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge" alt="XGBoost" />
  <img src="https://img.shields.io/badge/SBERT-555555?style=for-the-badge" alt="SBERT" />
  <img src="https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face Transformers" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
</p>

**Languages**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge" alt="SQL" />
  <img src="https://img.shields.io/badge/MATLAB-E16737?style=for-the-badge" alt="MATLAB" />
  <img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" alt="R" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge" alt="C#" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white" alt="LaTeX" />
</p>

---

### 🌱 Earlier work

* **NYX** (AI Engineer, Jul to Aug 2024): image-to-image generation pipeline on JuggernautV9, with BRIA-RMBG-1.4 for background segmentation and RealVisXL V4.0 for masking. Cut total customer acquisition cost by 30%.
* **Feynn Labs** (DS Engineer, Jun to Jul 2024): XGBoost daily demand forecasting (RMSE 0.94), ABC product segmentation and a Google OR-Tools route optimizer with a Plotly dashboard. Notebooks in [Supply-Chain-Optimization](https://github.com/UtG1209/Supply-Chain-Optimization).
* **Reliance Industries** (Technical Intern, May to Jul 2023): ASPEN process model that raised cryogenic ethylene throughput by 50% with downstream conditions held fixed.
* **Older repos:** [ML-for-Trading](https://github.com/UtG1209/ML-for-Trading) · [Tissue-Image-Segmentation](https://github.com/UtG1209/Tissue-Image-Segmentation) · [GUI-based-CoVID-19-detection](https://github.com/UtG1209/GUI-based-CoVID-19-detection) · [Smart-Attendance-System](https://github.com/UtG1209/Smart-Attendance-System) · [Gesture-and-Drowsiness-Detection](https://github.com/UtG1209/Gesture-and-Drowsiness-Detection-) · [Fake-News-Detection](https://github.com/UtG1209/Fake-News-Detection) · [GAN](https://github.com/UtG1209/GAN)

---

### 📈 GitHub analytics

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=UtG1209&theme=radium&hide_border=true" alt="Utkarsh's GitHub streak" width="48%" />
</div>

<!-- TODO: the reference profile ends with a favourite quote. Add one here if you want it. -->
