# Hi, I'm Parsa Tavana 👋

**Python Developer | Django Backend Development | AI Workflows & System Design**

I build Python applications, work on Django backends, and design AI workflows that define what each agent does, what data it receives, and how its output is checked. My interests include OCR, computer vision, machine learning, and lightweight language models.

## Featured Project

### AA-ITS — Adaptive Math Learning System · Architecture & Local Prototypes

I'm designing AA-ITS, an early-stage EdTech project for adaptive high-school math learning. The architecture separates the **System**, which owns content, question generation, and access decisions, from the **Library**, which interprets learning evidence and derives progress reports.

- **Question generation and evidence tracking:** The design uses versioned source material, independent question review, and JSON Schema contracts. It traces which reports may need review when a source or answer key changes.
- **Rating prototype:** The Python Library design uses **Glicko‑2** as the basis for a period-based rating engine. The numerical core is separate from educational rules about which answers count as independent evidence. A second, Decimal-based calculation reproduced the local example; rating and volatility still differ from the published example at the stated tolerances.
- **Dashboard architecture:** The target stack uses **Python** for the Library, **PostgreSQL** for versioned storage, and **Node.js** to render authorized report views. Reopening the dashboard does not recalculate ratings or create learning evidence. The dashboard design distinguishes a measured zero from missing data.
- **Local validation:** The handoff records nine synthetic report-card cases checked with Python and Node.js and six source-tracing cases checked with in-memory SQLite. The package audit checks file integrity and replays these fixed examples; it does not validate a live deployment.

**Status:** The Library stack note (r6) and school-review package (r8) document the architecture and local prototypes. Live PostgreSQL and dashboard integration have not been tested in this handoff. Human review is pending, and product acceptance tests have not been run.

## Skills

### AI, Machine Learning & Agents

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-EF6C00?style=flat-square&logo=tensorflow&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-6D28D9?style=flat-square)
![Multi-Agent Workflow Design](https://img.shields.io/badge/Multi--Agent_Workflow_Design-0E7490?style=flat-square)
![Lightweight Language Models](https://img.shields.io/badge/Lightweight_Language_Models-4F46E5?style=flat-square)

### OCR & Computer Vision

![OpenCV](https://img.shields.io/badge/OpenCV-3655A0?style=flat-square&logo=opencv&logoColor=white)
![OCR](https://img.shields.io/badge/OCR-0F766E?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-404EAB?style=flat-square)
![Face Detection](https://img.shields.io/badge/Face_Detection-7E22CE?style=flat-square)

### Programming Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

### Backend & Databases

![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-35682D?style=flat-square&logo=nodedotjs&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-475569?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

### Web, Desktop & Dashboards

![HTML](https://img.shields.io/badge/HTML-C2410C?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![Tk](https://img.shields.io/badge/Tk-1D4ED8?style=flat-square)
![PyQt](https://img.shields.io/badge/PyQt-166534?style=flat-square&logo=qt&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-B91C1C?style=flat-square&logo=streamlit&logoColor=white)

### System Design & Automation

![Software Architecture](https://img.shields.io/badge/Software_Architecture-334155?style=flat-square)
![Workflow Automation](https://img.shields.io/badge/Workflow_Automation-0F766E?style=flat-square)
![JSON Schema](https://img.shields.io/badge/JSON_Schema-3730A3?style=flat-square)
![Data Contract Testing](https://img.shields.io/badge/Data_Contract_Testing-5B21B6?style=flat-square)
![Mermaid](https://img.shields.io/badge/Mermaid-BE185D?style=flat-square&logo=mermaid&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-166534?style=flat-square)

## Interested in my work?

[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gitparsa773@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-007EAD?style=flat-square&logo=telegram&logoColor=white)](https://t.me/parsaTprogram)
![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)
<!-- To make the LinkedIn badge clickable, replace the line above with:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/YOUR-LINKEDIN-SLUG/)
-->
