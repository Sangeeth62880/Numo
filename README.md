# Numo: AI-Powered Math Adventure 🚀

**Numo** (formerly NeuroPlay) is a scientifically grounded, gamified screening tool designed to identify early signs of dyscalculia in children aged 5-10. Unlike traditional clinical assessments, Numo uses a conversational, puzzle-based approach to assess cognitive arithmetic skills in a stress-free environment.

![Numo Dashboard](https://via.placeholder.com/800x400?text=Numo+App+Preview)

## ✨ key Features

- **Gamified Assessment**: Interactive "Adventure Mode" replaces boring tests with story-driven puzzles.
- **AI-Driven Adaptation**: An intelligent backend (FastAPI + State Machine) adjusts difficulty in real-time based on the child's performance.
- **Emotion Aware**: Integrated `EmotionMonitor` (MediaPipe) detects frustration or confusion via webcam and adjusts the experience instantly.
- **Conversational Interface**: Kids can speak their answers! Powered by Web Speech API and intelligent voice matching.
- **Professional Insights**: Detailed "Parent Insights" dashboard visualizes cognitive strengths and risk areas without clinical jargon.

## 🏗️ Architecture

The project is structured into two main components:

- **`/frontend`**:  
  - **Framework**: Next.js 14 (App Router)
  - **Styling**: Tailwind CSS + Framer Motion (for smooth, kid-friendly animations)
  - **State**: Zustand (Test State)
  - **AI Integration**: Web Speech API (Voice), MediaPipe (Face/Emotion)
  - **Design**: "Glassmorphism" UI with warm, vibrant colors (Purple/Pink/Cream).

- **`/backend`**:  
  - **Framework**: FastAPI (Python)
  - **AI Engine**: Google Gemini (via Groq) for generating scientifically valid questions and empathetic feedback.
  - **ML Model**: Scikit-Learn classifier for risk assessment.
  - **Logic**: Custom `DifficultyStateMachine` for adaptive testing.

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Python 3.10+
- A working webcam and microphone.

### 1. Setup Frontend
```bash
cd frontend
npm install
npm run dev
# App runs at http://localhost:3000
```

### 2. Setup Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python main.py
# API runs at http://localhost:8000
```

### 3. Environment Variables
Create a `.env` file in `backend/` with your keys:
```env
GROQ_API_KEY=your_groq_api_key_here
```

## 🧠 Scientific Basis
Numo generates tasks based on three core cognitive domains associated with Dyscalculia:
1.  **Number Sense**: Magnitude comparison (e.g., "Which is more?").
2.  **Mental Arithmetic**: Working memory & calculation (e.g., "3 + 4?").
3.  **Sequence Memory**: Serial order processing (e.g., "Recall the pattern").

---

*Built with ❤️ for every unique mind.*
