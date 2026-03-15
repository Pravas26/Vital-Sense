# Multi-Model AI Health Agent

An AI-powered system designed to simplify the understanding of blood reports by automatically analyzing medical parameters and generating easy-to-understand insights, recommendations, and structured reports.

---

# Overview

Understanding blood reports can be difficult for non-medical users because they contain technical terminology and numerical values. This project provides an intelligent system that allows users to upload their blood reports and receive simplified health insights.

The system extracts important medical parameters, analyzes them using rule-based clinical logic, and generates structured outputs such as parameter interpretation, analytical summaries, synthesized findings, recommended actions, and a system confidence score.

It also includes an interactive feature that allows users to ask questions about their report using a **locally hosted language model**, ensuring privacy and offline capability.

---

# Key Features

• Upload blood reports in **PDF, PNG, JPG, JPEG, or JSON format**  
• **OCR-based extraction** of medical parameters from images and scanned reports  
• Automated **parameter interpretation** using medical reference ranges  
• **Rule-based health analysis** for transparent and explainable results  
• Generation of **structured insights and recommendations**  
• Interactive **report-based question answering**  
• **System confidence scoring** to indicate reliability of the analysis  
• **Downloadable PDF report generation**

---

# System Workflow

1. User uploads a blood report
2. Input is parsed using OCR or file parsing
3. Medical parameters are extracted and validated
4. Parameters are interpreted using reference ranges
5. Risk analysis and contextual adjustments are applied
6. Findings are synthesized into user-friendly insights
7. Recommendations are generated
8. Final report is displayed and can be downloaded as PDF

---


---

# Technologies Used

• Python  
• Streamlit  
• Pandas  
• NumPy  
• Tesseract OCR  
• ReportLab  
• Ollama (Phi-3 Mini)  
• Rule-Based Clinical Logic  

---

# Installation

Clone the repository:
git clone https://github.com/Pravas26/Vital-Sense.git


Install the required dependencies:
pip install -r requirements.txt


---

# Install Ollama (Local LLM)

This project uses **Ollama** to run the **phi3:mini language model locally** for generating recommendations and answering report-based questions.

### 1. Install Ollama

Download and install Ollama from:

https://ollama.com/download

Verify installation:
ollama --version

---

### 2. Start Ollama Server

Run the following command:
ollama serve

---

### 3. Download the Required Model

Pull the phi3 mini model:

---

### 3. Download the Required Model

Pull the phi3 mini model:
ollama pull phi3:mini

Test the model:
ollama run phi3:mini


---

# Running the Application

Start the Streamlit application:
streamlit run app.py

---

# Usage

1. Upload a blood report (PDF, image, or JSON)
2. Click **Submit** to analyze the report
3. View generated insights and recommendations
4. Ask questions about the report using the chat interface
5. Download the complete analysis as a **PDF report**

---

# Learning Outcomes

• Designing modular AI system architectures  
• Implementing explainable rule-based healthcare analytics  
• Integrating OCR for medical report processing  
• Using local LLMs for privacy-preserving conversational AI  
• Building end-to-end AI-powered applications  

---

# Disclaimer

This system provides **supportive health insights only** and is not intended to replace professional medical advice.

Always consult a qualified healthcare professional for clinical decisions.


