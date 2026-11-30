<div align="center">

# Nguyễn Võ Đăng Khoa

**Applied AI & Data Engineering**

I build software that recognizes products in images, answers questions from documents with source citations, and turns operational data into reports. My work spans data preparation, evaluation, APIs, and user interfaces.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/khoadang18/) [![Repositories](https://img.shields.io/badge/Repositories-312E81?style=flat-square&logo=github&logoColor=white)](https://github.com/khoavd18?tab=repositories)

[Popular Repositories](#popular-repositories) · [Featured Projects](#featured-projects) · [Technical Skills](#technical-skills) · [GitHub Activity](#github-activity)

</div>

## Popular Repositories

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/khoavd18/hr-ats">HR ATS</a></h3>
      <a href="https://github.com/khoavd18/hr-ats"><img src="https://img.shields.io/github/stars/khoavd18/hr-ats?style=flat-square&amp;color=7C3AED&amp;label=Stars" alt="GitHub stars for HR ATS" /></a>
      <p>A Vietnamese recruiting app with CV parsing, AI-assisted candidate ranking for recruiter review, and reminders via n8n.</p>
      <p>
        <a href="https://github.com/khoavd18/hr-ats#quick-start">Demo with sample CVs</a> ·
        <a href="https://github.com/khoavd18/hr-ats/blob/main/docs/specs/01-architecture.md">Architecture</a>
      </p>
      <p align="center">
        <a href="https://github.com/khoavd18/hr-ats/blob/main/docs/assets/hr-ats-demo.png"><img src="https://raw.githubusercontent.com/khoavd18/hr-ats/main/docs/assets/hr-ats-demo.png" width="70%" alt="HR ATS dashboard ranking sample candidates for a job opening" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/khoavd18/skills">Agent Skills Library</a></h3>
      <a href="https://github.com/khoavd18/skills"><img src="https://img.shields.io/github/stars/khoavd18/skills?style=flat-square&amp;color=7C3AED&amp;label=Stars" alt="GitHub stars for Agent Skills Library" /></a>
      <p>A Python CLI that installs <strong>32 reusable skills</strong> for Claude Code and Codex across seven roles, with pinned versions and file hash checks.</p>
      <p>
        <a href="https://github.com/khoavd18/skills#quick-start">Install guide</a> ·
        <a href="https://github.com/khoavd18/skills/blob/main/library.json">Skill catalog</a>
      </p>
      <p align="center">
        <a href="https://github.com/khoavd18/skills/blob/main/assets/skills-manager-preview.png"><img src="https://raw.githubusercontent.com/khoavd18/skills/main/assets/skills-manager-preview.png" width="100%" alt="Agent Skills CLI previewing a version-pinned install" /></a>
      </p>
    </td>
  </tr>
</table>

## Featured Projects

### Unilever SKU Recognition

**Retail computer vision**

Built a mobile workflow to identify products from shelf photos. The FastAPI service stitches images into a panorama, detects products with YOLOv8, and ranks catalog matches with MobileNetV3 embeddings. An Expo app captures photos and displays results.

**Scope** · The detector covers **21 brands**. The gallery contains **459 product variants (SKUs)**, and the app shows ranked candidate matches.

[Repository](https://github.com/khoavd18/unilever-sku-recognition) · [Recognition pipeline](https://github.com/khoavd18/unilever-sku-recognition/blob/main/docs/ARCHITECTURE.md)

### AI Maintenance Copilot

**Maintenance operations and analytics**

Built work-order and asset tracking, an assistant that cites maintenance manuals, and incremental reporting pipelines with PostgreSQL, Airflow, and dbt.

**Benchmark** · Processed **7.7M+ synthetic rows**. After tuning concurrency and caching, median API p95 response time dropped from **4.28 s to 2.81 s** in a local load test with 50 clients.

[Repository](https://github.com/khoavd18/AI_maintain) · [Project summary](https://github.com/khoavd18/AI_maintain/blob/main/docs/portfolio/project-summary.md) · [Load test report](https://github.com/khoavd18/AI_maintain/blob/main/docs/analytics-api-load-test-stage11.md)

### Company Info Chatbot

**Document search and retrieval-augmented generation (RAG)**

Built a chatbot that answers questions about an architecture firm and shows its sources. Combined keyword and semantic search in Qdrant with a reranker to select the evidence used in each answer.

**Evaluation** · The repository includes a **40-question suite** for checking answers end to end.

[Repository](https://github.com/khoavd18/AI_Chatbot_CompanyInfo) · [Evaluation cases](https://github.com/khoavd18/AI_Chatbot_CompanyInfo/blob/main/evaluation/eval_cases.py)

### Wrong Lane App

**Traffic video analysis**

Built a Streamlit app that flags vehicles using the wrong lane in recorded footage. Combined YOLOv8 vehicle detection with OpenCV video processing and configurable lane zones.

**Example** · The repository includes sample footage and a JSON lane configuration.

[Repository](https://github.com/khoavd18/Wrong-lane-app) · [Example lane configuration](https://github.com/khoavd18/Wrong-lane-app/blob/main/config/lanes_phamvandong.json)

<details>
<summary><strong>More computer vision, NLP and forecasting projects</strong></summary>

| Project | Focus |
| --- | --- |
| [Supermarket Checkout](https://github.com/khoavd18/Supermarket-Checkout) | Product detection, counting and live checkout invoices. |
| [ABTE Sentiment DL](https://github.com/khoavd18/ABTE-Sentiment-DL) | Aspect-based sentiment analysis with deep learning. |
| [Sentiment Reviews ML](https://github.com/khoavd18/Sentiment-Reviews-ML) | Sentiment classification for review text. |
| [Bitcoin Price Forecasting · GRU](https://github.com/khoavd18/Bitcoin-Price-Forecasting-GRU-DL) | Time-series forecasting with GRU networks. |
| [Bitcoin Price Forecasting · ML](https://github.com/khoavd18/Bitcoin-Price-Forecasting-ML) | Bitcoin price forecasting with machine learning. |
| [Sales Forecasting · ML](https://github.com/khoavd18/Sale-Forecasting-ML) | Machine learning for sales forecasting. |

</details>

## Technical Skills

| Area | Skills and tools |
| --- | --- |
| Computer vision | Object detection, image embeddings and similarity search · YOLOv8, OpenCV, ONNX |
| RAG and search | Hybrid retrieval, reranking and source attribution · Qdrant |
| Data engineering | Incremental batch pipelines and data quality checks · SQL, PostgreSQL, Airflow, dbt |
| Data science and evaluation | Offline evaluation and performance benchmarking · Python, pandas, scikit-learn |
| Application development | APIs, web and mobile interfaces, and local demos · FastAPI, Next.js, React Native, Docker |

## GitHub Activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=khoavd18&amp;theme=tokyonight" width="100%" alt="Khoa's GitHub contribution overview" />
</p>

<details>
<summary><strong>Contribution graphs and language statistics</strong></summary>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=khoavd18&amp;theme=tokyonight" width="49%" alt="Languages used across Khoa's repositories" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=khoavd18&amp;theme=tokyonight" width="49%" alt="Khoa's GitHub statistics" />
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=khoavd18&amp;theme=tokyonight" width="49%" alt="Languages represented in Khoa's commits" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=khoavd18&amp;theme=tokyonight&amp;utcOffset=7" width="49%" alt="Khoa's commit activity by hour in Vietnam time (UTC+7)" />
</p>

<!-- PROFILE_ACTIVITY:START -->
## 📈 Activity in Motion

<p align="center">
  <img src="./assets/generated/activity.svg" width="100%" alt="Khoa's GitHub contributions over the last 31 days, using UTC dates" />
</p>
<!-- PROFILE_ACTIVITY:END -->

<!-- PROFILE_3D:START -->
## 🌃 My Contribution Skyline

<p align="center">
  <img src="./profile-3d-contrib/profile-night-rainbow.svg" width="100%" alt="Khoa's GitHub contributions as a 3D skyline" />
</p>
<!-- PROFILE_3D:END -->

<!-- PROFILE_SNAKE:START -->
## 🐍 One Contribution at a Time

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/generated/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/generated/snake.svg" />
    <img src="./assets/generated/snake.svg" width="100%" alt="An animated snake moving through Khoa's GitHub contribution grid" />
  </picture>
</p>
<!-- PROFILE_SNAKE:END -->

</details>

---

<div align="center">

[LinkedIn](https://www.linkedin.com/in/khoadang18/) · [Facebook](https://www.facebook.com/khoa.ang.18) · [Discord](https://discord.gg/apolo11)

</div>
