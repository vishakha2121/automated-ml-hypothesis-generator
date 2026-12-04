# 🧪 Automated ML Research Hypothesis Generator

An AI-powered research assistant that transforms ML experiment results into testable research hypotheses and validates them through automated controlled experiments.

![Status](https://img.shields.io/badge/status-in%20development-yellow)
![Python](https://img.shields.io/badge/Python-3.10+-blue)
![React](https://img.shields.io/badge/React-18-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green)
![License](https://img.shields.io/badge/license-MIT-purple)

## 🎯 What It Does

1. **Ingest** ML experiment results (accuracy, loss, hyperparameters, model configs)
2. **Generate** research hypotheses automatically using Google Gemini API
3. **Validate** hypotheses by running controlled sklearn experiments
4. **Report** verdicts (Supported / Rejected / Inconclusive) with metric comparisons

## 💡 Example Workflow

**Input Experiment:**
- Model: RandomForest, Accuracy: 0.85, max_depth=10
- Model: RandomForest, Accuracy: 0.82, max_depth=5, dropout=0.3

**AI-Generated Hypothesis:**
> "Increasing max_depth beyond 10 while adding regularization may improve generalization accuracy by 2-4%"

**Validation:**
System runs the controlled experiment → compares baseline vs hypothesis config → returns verdict with delta metrics.

## ✨ Features

- 🤖 Gemini API-powered hypothesis generation with prompt engineering
- 🧬 Controlled experiment validation engine (sklearn)
- 📊 Interactive dashboard with real-time charts
- 🎨 Modern glassmorphism UI (React + Tailwind + Framer Motion)
- 💾 SQLite persistence for experiments, hypotheses, validations
- 🔬 Reproducible experiment tracking
- 📈 Metric comparison (accuracy, F1, precision, recall)

## 🛠️ Tech Stack

| Layer      | Technology                                      |
|------------|------------------------------------------------|
| Frontend   | React, Vite, TailwindCSS, Recharts, Framer Motion |
| Backend    | Python, FastAPI, SQLAlchemy, Pydantic           |
| AI         | Google Gemini API (gemini-1.5-flash)            |
| ML Engine  | scikit-learn, pandas, numpy                     |
| Database   | SQLite                                          |
| Testing    | pytest                                          |

## 🏗️ Architecture

## 🚀 Quick Start

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
echo "GEMINI_API_KEY=your_key_here" > .env
python run.py

cd frontend
npm install
npm run dev