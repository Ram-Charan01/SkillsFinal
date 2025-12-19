# 🎯 Skill Passport 360 - AI Career Scorecard & Internship Matching

> **An AI-powered platform that generates a comprehensive Career Score by analyzing GitHub repositories, project portfolios, certificates, extracurricular activities, and learning platforms. It identifies skill gaps, suggests personalized upskilling paths, and auto-matches students with internships, mentors, and career opportunities.**

![Education Technology](https://img.shields.io/badge/Category-Education%20Technology-blue)
![AI Powered](https://img.shields.io/badge/AI-Gemini%20Powered-orange)
![Status](https://img.shields.io/badge/Status-Active-green)

---

## 📌 Table of Contents

- [Problem Statement](#-problem-statement)
- [Solution Overview](#-solution-overview)
- [Features](#-features)
- [System Architecture](#-system-architecture)
- [How the Backend Works](#-how-the-backend-works)
- [How Data is Processed & Scored](#-how-data-is-processed--scored)
- [Machine Learning & AI Components](#-machine-learning--ai-components)
- [Installation Guide](#-installation-guide)
- [Running the Project](#-running-the-project)
- [API Documentation](#-api-documentation)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)

---

## 🎯 Problem Statement

**CGPA does not represent real skills.** Students have:
- Projects on GitHub
- Hackathon participations
- Club work and freelancing
- Certifications from various platforms
- Extracurricular activities

But **achievements remain scattered and unmeasured**. Employers struggle to evaluate candidates beyond traditional metrics.

---

## 💡 Solution Overview

**Skill Passport 360** generates a **Career Score (0-1000)** similar to a credit score by analyzing:

| Data Source | What We Analyze |
|-------------|-----------------|
| 📊 GitHub | Repositories, commits, languages, stars, contribution patterns |
| 📝 Resume | ATS compatibility, skills extraction, experience mapping |
| 🎓 Certificates | Validation, relevance scoring, issuer reputation |
| 🏆 Projects | Portfolio quality, technical depth, innovation |
| 🎯 Activities | Extracurriculars, hackathons, volunteering |

The platform then:
- ✅ Identifies **skill gaps** for dream roles
- ✅ Suggests **personalized upskilling paths**
- ✅ **Auto-matches** with internships and opportunities
- ✅ Provides **AI-powered interview preparation**

---

## ✨ Features

### 1. 📊 Resume ATS Analysis
- **Upload PDF/DOCX/TXT** resumes
- **OCR Support** for scanned PDFs (using Tesseract)
- **ATS Score (0-100)** with detailed breakdown
- **Skill Extraction** using AI
- **Improvement Suggestions** from Gemini AI

### 2. 💻 GitHub Analysis
- **Profile scoring** based on activity
- **Repository analysis** with language breakdown
- **Contribution patterns** evaluation
- **Portfolio insights** with AI recommendations

### 3. 🎯 Job Matching
- **Match percentage** between resume and job descriptions
- **Missing skills** identification
- **Strength analysis** for specific roles

### 4. 🎓 Certification Tracking
- **Add and manage** certifications
- **AI validation** of certificate relevance
- **Skill mapping** to certifications
- **Popular certifications** recommendations

### 5. 🎤 Interview Preparation
- **AI-generated questions** based on your profile
- **Answer evaluation** with scoring
- **Feedback and tips** for improvement
- **STAR method** guidance

### 6. 📈 Career Score (0-1000)
- **Holistic scoring** across all dimensions
- **Level progression**: Newcomer → Beginner → Intermediate → Advanced → Expert
- **Score history** tracking
- **Personalized recommendations**

### 7. 🎯 Gap Analysis
- **Target role** requirements mapping
- **Skills you have** vs **skills needed**
- **Priority action items** with timelines
- **Learning path** generation

### 8. 🔍 Internship Matching
- **AI-powered** job matching
- **Skill-based** filtering
- **Application tips** and guidance

---

## 🏗 System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         FRONTEND                                 │
│                    (React + TypeScript + Vite)                   │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │Dashboard│ │ Resume  │ │ GitHub  │ │Interview│ │ Career  │   │
│  │  Page   │ │Analysis │ │Analysis │ │  Prep   │ │  Score  │   │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘   │
│       │           │           │           │           │         │
│       └───────────┴───────────┴───────────┴───────────┘         │
│                              │                                   │
│                    ┌─────────▼─────────┐                        │
│                    │   API Service     │                        │
│                    │   (api.ts)        │                        │
│                    └─────────┬─────────┘                        │
└──────────────────────────────┼──────────────────────────────────┘
                               │ HTTP/REST
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                         BACKEND                                  │
│                    (FastAPI + Python)                            │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    FastAPI Application                    │   │
│  │                       (main.py)                           │   │
│  └──────────────────────────┬───────────────────────────────┘   │
│                              │                                   │
│  ┌───────────────────────────┼───────────────────────────────┐  │
│  │                       ROUTERS                              │  │
│  │ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐   │  │
│  │ │Resume  │ │GitHub  │ │Career  │ │Interview│ │Learning│   │  │
│  │ │Router  │ │Router  │ │Score   │ │Router  │ │Router  │   │  │
│  │ └───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘   │  │
│  │ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐   │  │
│  │ │Certif. │ │Intern- │ │Gap     │ │Mentor- │ │Opport- │   │  │
│  │ │Router  │ │ship    │ │Analysis│ │ship    │ │unities │   │  │
│  │ └────────┘ └────────┘ └────────┘ └────────┘ └────────┘   │  │
│  └───────────────────────────┼───────────────────────────────┘  │
│                              │                                   │
│  ┌───────────────────────────┼───────────────────────────────┐  │
│  │                     CORE SERVICES                          │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │  │
│  │  │ Gemini AI   │  │ PDF Parser  │  │ OCR Engine  │        │  │
│  │  │ Client      │  │ (PyPDF2)    │  │ (Tesseract) │        │  │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘        │  │
│  └─────────┼────────────────┼────────────────┼───────────────┘  │
└────────────┼────────────────┼────────────────┼──────────────────┘
             │                │                │
             ▼                ▼                ▼
    ┌────────────────┐ ┌────────────┐ ┌────────────────┐
    │  Google Gemini │ │  Document  │ │   Tesseract    │
    │  AI API        │ │  Files     │ │   OCR Engine   │
    └────────────────┘ └────────────┘ └────────────────┘
```

---

## ⚙️ How the Backend Works

### Request Flow

1. **Frontend** sends HTTP request to FastAPI backend
2. **FastAPI Router** receives and validates the request
3. **Service Layer** processes the request:
   - For resume: Parse → Extract text → OCR if needed → Send to Gemini AI
   - For GitHub: Fetch from GitHub API → Calculate metrics → AI insights
   - For scoring: Aggregate all data → Apply scoring algorithm → Generate recommendations
4. **Gemini AI Client** handles all AI operations with structured prompts
5. **Response** is formatted and sent back to frontend

### Key Backend Components

```python
# main.py - FastAPI Application Entry Point
app = FastAPI(title="Skill Passport 360 API")

# Includes all routers:
# - /api/resume     - Resume upload, parsing, ATS scoring
# - /api/github     - GitHub profile analysis
# - /api/career-score - Career score calculation
# - /api/interview  - Interview question generation
# - /api/learning   - Learning path recommendations
# - /api/internship - Job matching
# - /api/certificates - Certification tracking
# - /api/gap-analysis - Skill gap identification
```

### Resume Processing Pipeline

```
┌──────────┐    ┌───────────┐    ┌───────────┐    ┌───────────┐
│  Upload  │───▶│  Detect   │───▶│  Extract  │───▶│  Analyze  │
│   File   │    │  Format   │    │   Text    │    │  with AI  │
└──────────┘    └───────────┘    └───────────┘    └───────────┘
                     │                │
                     ▼                ▼
              ┌────────────┐   ┌────────────┐
              │ PDF/DOCX/  │   │ OCR for    │
              │ TXT Parser │   │ Scanned    │
              └────────────┘   └────────────┘
```

### OCR for Scanned PDFs

The system uses **Tesseract OCR** to handle scanned PDFs:

```python
# When PDF text extraction yields insufficient content:
if len(text.strip()) < 50 and OCR_AVAILABLE:
    # Convert PDF pages to images
    images = convert_from_path(file_path, dpi=300)
    
    # Perform OCR on each page
    for image in images:
        text += pytesseract.image_to_string(image, lang='eng')
```

---

## 📊 How Data is Processed & Scored

### Career Score Calculation (0-1000)

The career score is a **holistic metric** calculated from 5 components:

| Component | Max Points | What's Measured |
|-----------|------------|-----------------|
| **Resume Quality** | 200 | ATS score, skills coverage, formatting |
| **GitHub Activity** | 200 | Repos, commits, stars, languages |
| **Certifications** | 200 | Number, relevance, issuer reputation |
| **Portfolio** | 200 | Project quality, technical depth |
| **Activities** | 200 | Extracurriculars, interview prep |

```python
# Score calculation logic
def calculate_career_score(profile_data):
    resume_score = (ats_score * 1.5) + (skills_count * 5)  # Max 200
    github_score = repos * 5 + commits/10 + stars * 2      # Max 200
    cert_score = num_certificates * 30                      # Max 200
    portfolio_score = portfolio_quality * 2                 # Max 200
    activity_score = activities + interview_sessions        # Max 200
    
    total = resume_score + github_score + cert_score + portfolio_score + activity_score
    return min(total, 1000)
```

### Level Progression

| Score Range | Level | Color |
|-------------|-------|-------|
| 800-1000 | 🌟 Expert | Green |
| 600-799 | 💎 Advanced | Blue |
| 400-599 | 🔷 Intermediate | Yellow |
| 200-399 | 🔹 Beginner | Indigo |
| 0-199 | ⚪ Newcomer | Gray |

### ATS (Applicant Tracking System) Scoring

```python
# ATS Score Components
{
    "overall_score": 0-100,
    "keyword_match_score": 0-100,  # How well resume matches job keywords
    "format_score": 0-100,          # ATS-friendly formatting
    "experience_score": 0-100,      # Relevant experience evaluation
    "skills_score": 0-100,          # Technical skills coverage
    "education_score": 0-100        # Education relevance
}
```

---

## 🤖 Machine Learning & AI Components

### Gemini AI Integration

The backend uses **Google Gemini AI** for intelligent analysis:

```python
# gemini_client.py - Core AI functions

# 1. ATS Score Calculation
calculate_ats_score_with_gemini(resume_text, job_description)
# Returns: score breakdown, strengths, weaknesses, recommendations

# 2. Resume Improvement Suggestions
generate_resume_improvements(resume_text, ats_analysis, job_description)
# Returns: specific, actionable improvements by section

# 3. Skill Extraction
extract_skills_with_gemini(resume_text)
# Returns: list of technical and soft skills

# 4. Job Matching
analyze_job_match(resume_text, job_description)
# Returns: match percentage, gaps, interview topics

# 5. Career Suggestions
generate_career_suggestions(skills, experience_level, interests)
# Returns: career paths with learning roadmaps

# 6. Interview Questions
generate_interview_questions(job_title, skills, difficulty)
# Returns: personalized questions with model answers
```

### AI Prompt Engineering

Structured prompts ensure consistent, high-quality responses:

```python
prompt = """You are an expert ATS analyzer.

RESUME: {resume_text}
JOB DESCRIPTION: {job_description}

Provide analysis in JSON format:
{
    "overall_score": <0-100>,
    "strengths": [...],
    "weaknesses": [...],
    "recommendations": [...]
}

Respond ONLY with JSON."""
```

### Skill Extraction Algorithm

Two-tier approach for reliability:

```python
# Tier 1: AI-powered extraction (Gemini)
skills = extract_skills_with_gemini(text)

# Tier 2: Pattern matching fallback
if not skills:
    skills = extract_skills_fallback(text)  # Uses COMMON_SKILLS list
```

---

## 📦 Installation Guide

### Prerequisites

- **Python 3.9+**
- **Node.js 18+** and npm
- **Tesseract OCR** (for scanned PDF support)

### Step 1: Install Tesseract OCR (Windows)

1. Download Tesseract installer from: https://github.com/UB-Mannheim/tesseract/wiki
2. Run the installer (use default path: `C:\Program Files\Tesseract-OCR`)
3. **Important**: During installation, check "Add to PATH"
4. Verify installation:
   ```powershell
   tesseract --version
   ```

### Step 2: Clone/Navigate to Project

```powershell
cd c:\Users\TEJA\OneDrive\Desktop\skills\skill360-hub
```

### Step 3: Install Backend Dependencies

```powershell
# Navigate to backend
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment (Windows)
.\venv\Scripts\Activate

# Install dependencies
pip install -r requirements.txt

# Download spacy model (if needed)
python -m spacy download en_core_web_sm
```

### Step 4: Install Frontend Dependencies

```powershell
# Navigate back to root
cd ..

# Install npm packages
npm install
```

### Step 5: Install Poppler (Required for pdf2image on Windows)

1. Download from: https://github.com/oschwartz10612/poppler-windows/releases
2. Extract to `C:\poppler`
3. Add `C:\poppler\Library\bin` to your system PATH

---

## 🚀 Running the Project

### Option 1: Run Both Simultaneously

**Terminal 1 - Backend:**
```powershell
cd c:\Users\TEJA\OneDrive\Desktop\skills\skill360-hub\backend
.\venv\Scripts\Activate
python main.py
```
Backend runs at: `http://localhost:8000`
API Docs at: `http://localhost:8000/docs`

**Terminal 2 - Frontend:**
```powershell
cd c:\Users\TEJA\OneDrive\Desktop\skills\skill360-hub
npm run dev
```
Frontend runs at: `http://localhost:5173`

### Option 2: Use Start Scripts

Create `start.bat` in project root:
```batch
@echo off
start cmd /k "cd backend && .\venv\Scripts\Activate && python main.py"
timeout /t 3
start cmd /k "npm run dev"
```

---

## 📚 API Documentation

Once the backend is running, visit: `http://localhost:8000/docs`

### Key Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/resume/upload` | POST | Upload and analyze resume |
| `/api/resume/analyze-text` | POST | Analyze resume text |
| `/api/resume/job-match` | POST | Match resume to job |
| `/api/github/analyze` | POST | Analyze GitHub profile |
| `/api/career-score/calculate` | POST | Calculate career score |
| `/api/interview/generate-questions` | POST | Generate interview questions |
| `/api/learning/learning-path` | POST | Get learning recommendations |
| `/api/internship/search` | POST | Search internships |
| `/api/gap-analysis/analyze` | POST | Analyze skill gaps |

---

## 🛠 Technology Stack

### Frontend
- **React 18** - UI Library
- **TypeScript** - Type Safety
- **Vite** - Build Tool
- **TailwindCSS** - Styling
- **shadcn/ui** - UI Components
- **React Router** - Navigation
- **TanStack Query** - Data Fetching
- **Supabase** - Authentication

### Backend
- **FastAPI** - Web Framework
- **Python 3.9+** - Language
- **Gemini AI** - AI/ML Engine
- **PyPDF2** - PDF Parsing
- **pytesseract** - OCR
- **pdf2image** - PDF to Image
- **Pydantic** - Data Validation

### External Services
- **Google Gemini AI** - Language Model
- **GitHub API** - Profile Data
- **Tesseract OCR** - Scanned Document Processing

---

## 📁 Project Structure

```
skill360-hub/
├── 📂 backend/
│   ├── 📂 routers/
│   │   ├── __init__.py
│   │   ├── resume.py        # Resume upload & analysis
│   │   ├── career_score.py  # Career scoring
│   │   ├── github.py        # GitHub analysis
│   │   ├── interview.py     # Interview prep
│   │   ├── learning.py      # Learning paths
│   │   ├── analytics.py     # Analytics
│   │   ├── internship.py    # Job matching
│   │   ├── certificates.py  # Cert tracking
│   │   ├── mentorship.py    # Mentorship
│   │   ├── opportunities.py # Career suggestions
│   │   ├── gap_analysis.py  # Skill gaps
│   │   └── profile.py       # User profiles
│   ├── main.py              # FastAPI app
│   ├── config.py            # Configuration
│   ├── gemini_client.py     # AI client
│   ├── requirements.txt     # Python deps
│   └── .env                 # Environment vars
│
├── 📂 src/
│   ├── 📂 components/       # React components
│   ├── 📂 pages/            # Page components
│   ├── 📂 services/
│   │   └── api.ts           # API client
│   ├── 📂 contexts/         # React contexts
│   ├── 📂 hooks/            # Custom hooks
│   └── App.tsx              # App entry
│
├── index.html
├── package.json
├── vite.config.ts
├── tailwind.config.ts
├── .env                     # Frontend env
└── README.md               # This file
```

---

## 🔧 Troubleshooting

### Common Issues

**1. "Could not extract sufficient text from resume"**
- For scanned PDFs, ensure Tesseract is installed
- Check that Poppler is installed and in PATH

**2. "OCR not available"**
- Install Tesseract: https://github.com/UB-Mannheim/tesseract/wiki
- Verify path in `backend/.env`

**3. Backend connection failed**
- Ensure backend is running on port 8000
- Check CORS settings in `main.py`
- Verify `VITE_API_BASE_URL` in frontend `.env`

**4. Gemini API errors**
- Verify API key in `backend/.env`
- Check API quota limits

---

## 👥 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 🙏 Acknowledgments

- **Google Gemini** for AI capabilities
- **Tesseract** for OCR functionality
- **shadcn/ui** for beautiful components
- All contributors and testers

---

**Built with ❤️ for Education Technology**
