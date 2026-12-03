# AI Resume Analyzer (`resume_builder`)

A Python-based web application built with **Streamlit** that analyzes PDF resumes, extracts skills and resume sections, calculates an ATS (Applicant Tracking System) score, identifies missing skills, and generates career feedback and recommendations.

> **Project Background:**  
> This was my **2nd Semester Python Project**. I didn't use any AI coding tools or automated agents to build this website—I took code snippets from **ChatGPT**, pasted them into **VS Code**, and put everything together myself to make the website work end-to-end.

---

## Features

- **PDF Resume Upload & Parsing:** Extracts text from uploaded `.pdf` resumes using `PyPDF2`.
- **Multi-Domain & Career Selection:** Supports **Engineering**, **Medical**, and **Commerce** domains in the UI.
- **Smart Skill Extraction:** Detects skills using exact matching, alias mapping (e.g., `DSA`, `DBMS`, `OOP`, `AWS`, `JS`), and fuzzy string matching (`rapidfuzz`).
- **Section Detection:** Extracts **Projects**, **Internships**, and **Certifications** sections from resume text.
- **ATS Score Calculator (0–100%):** Scores resumes across four weighted categories:
  - **Skills Match:** 60%
  - **Projects:** 15% (5 marks per project, up to 15)
  - **Internships:** 15% (up to 15)
  - **Certificates:** 10% (5 marks per certificate, up to 10)
- **Missing Skills & Analysis Report:** Highlights missing role-specific skills along with job readiness level, strengths, weaknesses, and learning recommendations.
- **Extra Modules Included in the Repository:** Career roadmaps, domain detection, interview questions, skill explanations, and experimental `spaCy` NLP helpers.

---

## Project Structure

```text
resume_builder/
├── app.py                        # Main Streamlit web application (Home, Upload Resume, Results, About)
├── ai/                           # Rule-based report & recommendation modules
│   ├── final_report.py           # Combines feedback, readiness, strengths, weaknesses, recommendations
│   ├── feedback.py               # Overall resume feedback based on ATS score
│   ├── readiness.py              # Job readiness classification (High / Moderate / Low)
│   ├── strengths.py              # Highlights matched key skills per career
│   ├── weakness.py               # Lists missing skills as weaknesses
│   ├── recommendation.py         # Actionable recommendations for missing skills
│   └── carrer_advice.py          # Career advice dictionary
├── data/                         # Static datasets & mappings
│   ├── career_data.py            # Required skills database (Software Engineer, Doctor, Accountant)
│   ├── skill_aliases.py          # Skill alias mappings (e.g., Data Structures -> dsa)
│   ├── roadmap_data.py           # Career learning roadmaps
│   ├── interview_questions.py    # Role-specific interview questions
│   └── skill_info.py             # Skill descriptions
├── utils/                        # Core parsing, scoring, and detection utilities
│   ├── pdf_reader.py             # PDF text extraction via PyPDF2
│   ├── skill_extractor.py        # Exact, fuzzy (rapidfuzz), and alias-based skill extractor
│   ├── missing_skills.py         # Missing skills comparison
│   ├── ats_score.py              # Weighted ATS score calculation
│   ├── section_extractor.py      # Line-based section parser
│   ├── project_detector_v2.py    # Extracts projects from resume lines
│   ├── internship_detector_v2.py # Extracts internships from resume lines
│   ├── certificate_detector_v2.py# Extracts certifications from resume lines
│   ├── career_logic.py           # Domain auto-detection & missing skill helper
│   ├── career_selector.py        # CLI career selection helper
│   ├── roadmap_helper.py         # Roadmap lookup helper
│   ├── interview_helper.py       # Interview questions lookup helper
│   ├── skill_advisor.py          # Explains missing skills
│   ├── spacy_helper.py           # Optional spaCy NLP loader (en_core_web_sm)
│   └── spacy_internship_detector.py # Experimental NER-based internship detector
├── sample_resume.pdf             # Sample resume PDFs for testing
├── Doctor.pdf
├── Dr.pdf
├── commerce.pdf
└── test_*.py                     # Standalone test scripts for individual modules
```

---

## Tech Stack

- **Language:** Python
- **Web Framework:** Streamlit
- **PDF Parsing:** PyPDF2
- **Fuzzy Matching:** RapidFuzz
- **Optional NLP:** spaCy (`en_core_web_sm`, used in `utils/spacy_helper.py` and `test_spacy*.py`)

---

## How to Run Locally

1. **Clone the repository** and navigate to the project folder:
   ```bash
   cd resume_builder
   ```

2. **Create and activate a virtual environment** (recommended):
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install required dependencies:**
   ```bash
   pip install streamlit PyPDF2 rapidfuzz
   ```
   *(Optional, only needed if running the `spaCy` helper/tests)*:
   ```bash
   pip install spacy
   python -m spacy download en_core_web_sm
   ```

4. **Run the Streamlit app:**
   ```bash
   streamlit run app.py
   ```

5. Open the local URL shown in your terminal (usually `http://localhost:8501`), go to **📤 Upload Resume**, upload a PDF resume (or try one of the included sample PDFs like `sample_resume.pdf`), choose a domain and career, and click **🚀 Analyze Resume**.

---

## Notes & Limitations

- The live ATS scoring and required skills check in `data/career_data.py` currently has skill lists defined for **Software Engineer**, **Doctor**, and **Accountant** (other career options in the dropdown default to empty required skills in `app.py` unless added to `career_db`).
- Section detection (`project_detector_v2.py`, `internship_detector_v2.py`, `certificate_detector_v2.py`) looks for specific uppercase section headers (`PROJECTS`, `INTERNSHIPEXPERIENCE`, `CERTIFICATIONS`, `ACHIEVEMENTS`).
- The **📊 Results** tab in `app.py` displays a static sample dashboard preview, while live uploaded resume results are shown directly on the **📤 Upload Resume** page after clicking **🚀 Analyze Resume**.

---

## Team Credits (from `app.py`)

- **Pragna** – Website UI
- **Parthiban S** – AI & ATS Analysis Developer
- **Pooja** – Resume Processing & Data Extraction
- **Prathviraj** – Testing & Documentation
