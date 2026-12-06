# 📚 StudyMate AI

### Your Personal AI-Powered Study Assistant

StudyMate AI is an intelligent study assistant that helps students understand and revise educational materials more efficiently. By using Google's Gemini AI, it transforms uploaded PDF documents into interactive learning experiences.

Instead of manually going through lengthy study materials, students can upload their PDFs, ask questions, generate summaries, and practice through automatically generated quizzes.

---

## 🚀 Features

### 1. PDF Upload
- Upload educational PDF documents.
- Extract text from uploaded documents.
- Supports PDF files up to 25 MB.
- Identifies readable content for further processing.

### 2. AI-Powered Question Answering
- Ask questions based on uploaded study materials.
- Get clear and simple explanations.
- Uses relevant document content to generate answers.
- Designed to avoid introducing information that is not supported by the supplied PDF sections.

### 3. Automatic Study Summarization
- Generate summaries of uploaded documents.
- Organizes information into meaningful sections.
- Highlights important topics, definitions, concepts, and formulas.
- Combines section summaries into an organized study summary.

### 4. AI Quiz Generation
- Automatically generates multiple-choice questions from uploaded PDFs.
- Generates four options for each question.
- Provides the correct answer and a short explanation.
- Allows students to generate between 1 and 15 questions.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| Google Gemini API | AI-powered processing |
| Google Gen AI SDK | Gemini API integration |
| PyMuPDF | PDF text extraction |
| HTML, CSS, JavaScript | Frontend (if applicable) |

---

## ⚙️ How It Works

1. The student uploads a PDF document.
2. The Flask backend extracts readable text using PyMuPDF.
3. Relevant document content is selected based on the requested operation.
4. The content is sent to Google's Gemini API.
5. Gemini processes the content according to the selected feature.
6. The generated response is returned to the application.

### System Architecture

**User → Frontend → Flask Backend → PDF Processing → Gemini API → Generated Response → User**

---

## 💻 Installation and Setup

### Prerequisites

- Python 3.10 or later
- pip package manager
- Google Gemini API key

### Step 1: Clone the Repository

```bash
git clone https://github.com/aavaniaduthila-pixel/StudyMate-AI
cd StudyMate-AI
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file in the project root directory.

Add the following:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash
GEMINI_FALLBACK_MODELS=
```

Obtain your Gemini API key from:

https://aistudio.google.com/app/apikey

**Important:** Never upload your actual `.env` file or API key to GitHub.

### Step 4: Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

---

## 📁 Project Structure

```text
StudyMate-AI/
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── templates/
│   └── index.html
│
└── static/
    ├── style.css
    └── script.js
```

*Note: Update the filenames above if your actual project structure is different.*

---

## 🔐 Security

- API credentials are stored using environment variables.
- The `.env` file is excluded from version control.
- Users should configure their own Gemini API credentials when running the project locally.
- Production deployments should store API credentials as private environment variables.

---

## 🌐 Live Demo

**Application:** https://studymate-ai-kzx9.onrender.com
**Source Code:** https://github.com/aavaniaduthila-pixel/StudyMate-AI

---

## 🎯 Project Objective

StudyMate AI aims to make studying more interactive and accessible by reducing the time spent manually processing lengthy educational documents.

By combining document processing with generative AI, the application provides students with a convenient way to understand concepts, revise important topics, and evaluate their knowledge.

---

## 🔮 Future Enhancements

- Support for additional document formats.
- Personalized learning recommendations.
- Progress tracking and quiz performance analysis.
- Improved multi-user document management.
- More interactive learning features.

---

## Known Limitations

- **PDF Re-upload:** Currently, users may need to upload the PDF again when switching between features such as Summarization, Ask AI, and Quiz Generation.
- **Internet Connection:** An active internet connection is required to access the AI-powered features.
- **AI Response Limitations:** Generated summaries, answers, and quizzes may occasionally contain inaccuracies. Users should verify important information against the original study material.

**StudyMate AI – Making Learning Smarter, Simpler, and More Interactive.** 📚
