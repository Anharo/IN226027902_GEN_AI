# 🧠 AI Resume Screening System

An intelligent resume screening system built using **LangChain + LLMs** that evaluates candidates based on a given job description.

---

## 🚀 Overview

This project simulates a real-world **AI-powered recruiter tool**.

### 🔁 Pipeline Flow

```
Resume → Skill Extraction → Matching → Scoring → Explanation
```

### 🎯 Objective

Given:

* 📄 Resume
* 📄 Job Description

The system:

* Extracts relevant information
* Matches candidate skills with job requirements
* Assigns a **Fit Score (0–100)**
* Provides a **clear explanation** for the score

---

## 🏗️ Project Structure

```
Resume_Screening/
│
├── chains/
│   ├── explanation_chain.py
│   ├── extraction_chain.py
│   ├── matching_chain.py
│   └── scoring_chain.py
│
├── prompts/
│   ├── explanation_prompt.py
│   ├── extraction_prompt.py
│   ├── matching_prompt.py
│   └── scoring_prompt.py
│
├── data/
│   ├── resume.py
│   └── job_description.py
│
├── screenshots/
│   ├── Strong_Candidate.png
│   ├── Average_Candidate.png
│   ├── Weak_Candidate.png
│
├── main.py
├── requirements.txt
└── .env
```

---

## ⚙️ Features

### ✅ 1. Skill Extraction

* Extracts:

  * Skills
  * Experience
  * Tools/Technologies

### ✅ 2. Matching Logic

* Compares extracted resume data with job requirements
* Identifies:

  * Matching skills
  * Missing skills

### ✅ 3. Scoring System

* Assigns a **score between 0–100** based on:

  * Skill overlap
  * Experience relevance
  * Tool familiarity

### ✅ 4. Explanation Generation

* Provides **human-readable reasoning**
* Clearly explains:

  * Why candidate scored high/low

### ✅ 5. LangChain Implementation

* Uses:

  * `PromptTemplate`
  * `LCEL (LangChain Expression Language)`
  * `.invoke()` method

### ✅ 6. LangSmith Tracing (Mandatory)

* Full pipeline tracing enabled
* Tracks:

  * Each chain execution
  * Intermediate outputs

---

## 🔬 Sample Inputs

### 📌 Job Role

* Data Scientist

### 📄 Resumes Used

* 🟢 Strong Candidate
* 🟡 Average Candidate
* 🔴 Weak Candidate

---

## 🧠 Pipeline Architecture

### Step 1: Extraction

Extract structured data from resume

### Step 2: Matching

Compare resume with job description

### Step 3: Scoring

Generate a numerical score

### Step 4: Explanation

Explain reasoning behind score

---

## 🧪 LangSmith Tracing

Tracing is enabled using:

```bash
LANGCHAIN_TRACING_V2=true
```

### ✔️ Requirements Covered

* 3 runs (Strong, Average, Weak)
* All pipeline steps visible
* Debugging incorrect outputs

---

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone "https://github.com/Anharo/IN226027902_GEN_AI"
cd Resume_Screening
```

### 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate    # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Setup Environment Variables

Create a `.env` file:

```
OPENAI_API_KEY=your_api_key
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=your_langsmith_key
```

---

## ▶️ Running the Project

```bash
python main.py
```

---

## 📊 Output Example

```
Candidate: Strong
Score: 88

Explanation:
The candidate has strong alignment with required skills such as Python, Machine Learning, and SQL...
```

---

## ⚠️ Important Rules Followed

* ❌ No hardcoded outputs
* ❌ No hallucinated skills
* ✅ Strict prompt constraints
* ✅ Modular architecture
* ✅ Full pipeline execution

---

## ✨ Bonus Features

* Structured outputs (JSON-like)
* Clean modular design
* Debugging using LangSmith

---

## 📈 Evaluation Coverage

| Criteria          | Status |
| ----------------- | ------ |
| Pipeline Design   | ✅      |
| LangChain Usage   | ✅      |
| Scoring Logic     | ✅      |
| Explainability    | ✅      |
| LangSmith Tracing | ✅      |
| Code Quality      | ✅      |

---

## 🧑‍💻 Tech Stack

* Python
* LangChain
* OpenAI / HuggingFace
* LangSmith

---

## 📌 Future Improvements

* UI Dashboard for recruiters
* Resume upload (PDF parsing)
* Advanced scoring using embeddings
* Fine-tuned models

---

## 🙌 Acknowledgements

This project was built as part of a **GenAI/LLM Engineering assignment** to simulate real-world AI system design.

---

🔥 *This project demonstrates transition from prompt engineering → production-ready AI systems.*
