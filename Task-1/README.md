# 🧠 LangChain Prompt Engineering Assignment

## 📌 Overview
This project demonstrates how to design **reusable, modular prompt systems** using LangChain instead of writing hardcoded prompts.

The goal is to move from simple string-based prompting to **structured prompt engineering pipelines** used in real-world Generative AI applications.

---

## 🚀 Features
- Reusable PromptTemplate implementations
- Multi-input dynamic prompt generation
- Prompt variation engine (teaching, interview, storytelling)
- Chat-based prompt system using roles
- Input validation layer
- Modular prompt generator function
- Template reusability testing

---

## 🛠️ Tech Stack
- Python 🐍
- LangChain 🦜🔗
- Jupyter Notebook 📓

---

## 📂 Project Structure
```
├── Assignment_1_Mastering_Prompt_Templates_in_LangChain.ipynb   # Main notebook with all tasks
├── README.md                 # Project documentation
```

---

## 📋 Tasks Implemented

### ✅ Task 1: Replace Hardcoded Prompts
Converted static string prompts into reusable `PromptTemplate`.

### ✅ Task 2: Multi-Input Prompt System
Created dynamic prompts using multiple input variables:
- topic
- audience
- tone

### ✅ Task 3: Prompt Variations Engine
Built different prompt styles:
- Teaching
- Interview
- Storytelling

### ✅ Task 4: ChatPromptTemplate System
Implemented role-based prompting using:
- Teacher
- Interviewer
- Motivator

### ✅ Task 5: Input Validation Layer
Ensures valid inputs for:
- Audience → beginner, intermediate, expert
- Tone → formal, casual, fun

Invalid inputs are handled using default values.

### ✅ Task 6: Prompt Generator App
A modular function that:
1. Validates inputs
2. Selects style
3. Generates final prompt

### ✅ Task 7: Template Reusability Test
Demonstrates how a single template can generate multiple outputs with different inputs.

---

## 🔄 Pipeline Flow
```
User Input → Validation → Prompt Template → Dynamic Prompt Generation → Output
```

---

## ▶️ How to Run
1. Clone the repository:
```
git clone https://github.com/Anharo/IN226027902_GEN_AI.git
```

2. Navigate to the project folder:
```
cd Assignment_1_Mastering_Prompt_Templates_in_LangChain
```

3. Install dependencies:
```
pip install langchain
```

4. Open Jupyter Notebook:
```
jupyter notebook
```

5. Run all cells in `Assignment_1_Mastering_Prompt_Templates_in_LangChain`

---

## 📊 Example Output
```
Explain Neural Networks for beginner in a fun storytelling style
```

---

## 🎯 Learning Outcomes
- Understanding PromptTemplate usage
- Designing reusable prompt systems
- Handling dynamic inputs effectively
- Building structured GenAI pipelines

---

## 📌 Submission Details
- GitHub Repository Link
- Jupyter Notebook (.ipynb)
- LinkedIn Post Link

---

## 🤝 Contributing
Feel free to fork this repo and improve the implementation.

---

## 📜 License
This project is for educational purposes.

---

## 💡 Author
Anish Sharma

