# Utkarsh Gupta

I'm a data scientist in Seattle, doing an MS in Data Science at the University of Washington. Before that I spent close to two years at Air India (Tata Group) building LLM and forecasting systems for flight operations. I studied chemical engineering at IIT Bombay, with a minor in computer science.

This quarter most of my time goes into [Peak Finder](https://utg1209.github.io/Peak-Finder_DATA511/), a trip planner for 23 famous hikes in 17 US national parks that I'm building with three classmates for DATA 511. It tells you which quarter suits a trail and roughly what the trip will cost, all from public data.
<!-- TODO: add anything else you're working on right now (research, internship search, other projects) -->

[Website](https://utg1209.github.io) · [LinkedIn](https://www.linkedin.com/in/utkarsh-gupta1209/) · [Email](mailto:utg1209@uw.edu)

## At Air India

I was a data scientist in the Digital and Technology team from November 2024 to September 2026. The code for these three projects is internal to Air India, so there's nothing to link.

**Flight operations analytics chatbot.** Staff ask flight operations questions in plain English inside Microsoft Teams, and a GPT-4 chatbot built on Azure and PostgreSQL answers them. I designed the NL2SQL pipeline behind it, which returns an answer in 8 seconds end to end. More than 100 non-technical people use it, so every request goes through two layers of input and output sanitization, plus 65+ guardrails aligned with OWASP guidance against prompt injection and sensitive data leakage.

**Crew feedback intelligence pipeline.** RoBERTa-MNLI, with bi-encoder retrieval and re-ranking in front of it, classifies crew feedback across 10 behavioral dimensions. It reaches 97% accuracy. That matches a frontier LLM at zero extra API cost. The pipeline runs on Databricks with PySpark, Azure DevOps and automated ingestion triggers, and it has processed over 100k entries. Work that took days by hand now takes a few hours.

**Route-level demand forecasting.** Seat estimates for each route, built from 1.1M+ records. I wrote the PySpark feature pipeline (spatial, statistical and holiday signals) and got forecast error down to 5% MAPE with Bayesian hyperparameter optimization. New cities have no history, so an autoencoder learns city embeddings from demographic and economic signals to give the model a cold start.

## Projects

**[Guideline to Form](https://github.com/UtG1209/Medic-Mobile---AWS-Breaking-Barrier-)**, AWS Breaking Barriers hackathon, November 2026. I led a 7-person team that won Medic Mobile's track and placed in the top 12 in the US. Updating a Community Health Toolkit (CHT) form after a guideline changes used to take weeks; our MVP takes a clinician from guideline to tested form in about 4 minutes. Claude Haiku extracts the rules into a JSON logic model and Llama 4 Scout verifies them, and the generated form asks 48% fewer questions. Everything runs serverless on AWS (Bedrock, Lambda, API Gateway, DynamoDB, S3) at $0.07 per draft and passes 85 checks.

**Cross-electrophile coupling**, IIT Bombay, with Prof. Debabrata Maiti (Chemistry), August 2024 to April 2025. I trained 190 XGBoost models that predict DFT descriptors straight from 1024-bit Morgan fingerprints, so phosphine ligands can be screened from structure. Median R² is 0.86 and the best model reaches 0.96. Feature selection is domain-specific, with thresholds tuned across the chosen DFT descriptors.
<!-- TODO: the ligand code (ML_ligand, Ligand-prediction, Catalyst-Prediction-and-Generation) is private. Add a link here if you make one public, or the paper link once it's out. -->

**[axon](https://github.com/UtG1209/axon)** is a personal AI assistant that runs on my Mac. It's an Electron app in React and TypeScript, built on the Claude Agent SDK. The main idea is sections: each one bundles some skills, a tool policy and a default model, and opening it starts a chat with exactly that context. Chats sync to a markdown vault that you can browse as a graph. File tools are confined by path and Bash runs in the SDK's OS-level sandbox, a fix I added after one section read files from my home directory without being asked.
<!-- TODO: description is from axon's CLAUDE.md and HANDOFF.md (the README is still the Electron template). Check it's how you want axon described. -->

## Research

**Hyperspectral unmixing**, CSRE, IIT Bombay, with Prof. Soumyashree Kar, June 2025 to February 2026. This became *Hyperspectral Unmixing Algorithms with Explainability: An Assessment of Geometric and Deep Learning Methods* (Utkarsh Anshu Gupta, Soumyashree Kar), accepted as an oral presentation at IEEE IGARSS 2026. I benchmarked 63 unmixing algorithms on 4 hyperspectral datasets with an automated evaluation framework. A config-driven PyTorch framework runs 3 deep architectures on all 4 datasets. DDPM-based augmentation cut endmember reconstruction error by 28%, which closed 87% of the gap to the state of the art. I compared 34 checkpoints with Hungarian matching, so each predicted endmember is scored against the right ground truth.
<!-- TODO: add the IGARSS paper link (IEEE Xplore or arXiv) once available. Code is in the private ml-hyperspectral-vegetation-unmixing repo. -->

**Medical data augmentation**, KCDH, IIT Bombay, July to October 2023. A pipeline of three co-distillation diffusion models that augments medical data and then classifies it. I started with 4 baseline models and measured how much feature subset selection algorithms improved them.
<!-- TODO: no repo found for the KCDH work. Add a link if there is one. -->

## Tools I use

<table>
  <tr>
    <td><b>Cloud</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=aws,dynamodb" height="40" alt="AWS, DynamoDB"><br>
      <img src="https://img.shields.io/badge/Bedrock-FF9900?style=flat-square" alt="Amazon Bedrock">
      <img src="https://img.shields.io/badge/Lambda-FF9900?style=flat-square" alt="AWS Lambda">
      <img src="https://img.shields.io/badge/API_Gateway-FF9900?style=flat-square" alt="Amazon API Gateway">
      <img src="https://img.shields.io/badge/S3-FF9900?style=flat-square" alt="Amazon S3">
      <img src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square" alt="Azure DevOps">
    </td>
  </tr>
  <tr>
    <td><b>Data and MLOps</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=postgres,docker,githubactions" height="40" alt="PostgreSQL, Docker, GitHub Actions"><br>
      <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks">
      <img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="PySpark">
      <img src="https://img.shields.io/badge/CI%2FCD-555555?style=flat-square" alt="CI/CD">
    </td>
  </tr>
  <tr>
    <td><b>LLMs and agentic AI</b></td>
    <td>
      <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph">
      <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claudecode&logoColor=white" alt="Claude Code">
      <img src="https://img.shields.io/badge/OpenAI_Agents_SDK-412991?style=flat-square" alt="OpenAI Agents SDK">
      <img src="https://img.shields.io/badge/RAG-555555?style=flat-square" alt="RAG">
      <img src="https://img.shields.io/badge/LoRA-555555?style=flat-square" alt="LoRA">
    </td>
  </tr>
  <tr>
    <td><b>Machine learning</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=pytorch,sklearn,opencv" height="40" alt="PyTorch, scikit-learn, OpenCV"><br>
      <img src="https://img.shields.io/badge/XGBoost-555555?style=flat-square" alt="XGBoost">
      <img src="https://img.shields.io/badge/SBERT-555555?style=flat-square" alt="SBERT">
      <img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face Transformers">
    </td>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=py,matlab,r,cpp,cs,ts,latex" height="40" alt="Python, MATLAB, R, C++, C#, TypeScript, LaTeX"><br>
      <img src="https://img.shields.io/badge/SQL-555555?style=flat-square" alt="SQL">
    </td>
  </tr>
</table>

## Earlier work

Before Air India I did two short startup stints in 2024. At NYX, from July to August, I built an image-to-image generation pipeline on JuggernautV9 that cut total customer acquisition cost by 30%, using BRIA-RMBG-1.4 for background segmentation and RealVisXL V4.0 for masking. At Feynn Labs, in June and July, I forecast daily demand with XGBoost (RMSE 0.94), segmented products with ABC analysis and built a route optimizer on Google OR-Tools with a Plotly dashboard for delivery planning. Those notebooks are in [Supply-Chain-Optimization](https://github.com/UtG1209/Supply-Chain-Optimization). In the summer of 2023 I interned at Reliance Industries, where an ASPEN process model raised cryogenic ethylene throughput by 50% with downstream operating conditions held fixed.

Older repos, mostly from college: [ML-for-Trading](https://github.com/UtG1209/ML-for-Trading) · [Tissue-Image-Segmentation](https://github.com/UtG1209/Tissue-Image-Segmentation) · [GUI-based-CoVID-19-detection](https://github.com/UtG1209/GUI-based-CoVID-19-detection) · [Smart-Attendance-System](https://github.com/UtG1209/Smart-Attendance-System) · [Gesture-and-Drowsiness-Detection](https://github.com/UtG1209/Gesture-and-Drowsiness-Detection-) · [Fake-News-Detection](https://github.com/UtG1209/Fake-News-Detection) · [GAN](https://github.com/UtG1209/GAN)
