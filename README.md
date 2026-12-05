# EduLoop

### Pass the Book, Not the Cost.

**EduLoop** is an AI-assisted academic book discovery and student-to-student exchange prototype. It explores how students can list used textbooks, discover relevant books, and get guidance when pricing books for resale.

> Built by **Ekanshi Goyal** as an EdTech project for **BharatAgentic 2026**.

---

## The problem

Academic textbooks can be expensive, while students often have books they no longer need. Finding a relevant second-hand copy, identifying a fair resale price, and reaching another student can take time.

## The approach

EduLoop combines a local book catalogue with AI-assisted discovery:

- Students can add academic book listings with details such as title, subject, course, college, edition, price, and condition.
- Listings are stored in a local **SQLite** database.
- A Gemini function-calling workflow can select a database search tool based on a student's natural-language request.
- Search results are ranked using book title, subject, course, and budget signals.
- The app includes resale price guidance based on book condition and expected demand.
- A separate FastAPI endpoint accepts a natural-language request and returns an AI-generated book recommendation.

## How the AI-assisted search works

```text
Student request
      |
      v
Gemini interprets the request
      |
      v
Search-books tool is selected
      |
      v
EduLoop searches the SQLite catalogue
      |
      v
Relevant listings are scored and ranked
      |
      v
The student receives matching results
```

## Technology

| Layer | Technology |
|:--|:--|
| Application UI | Streamlit |
| API | FastAPI |
| AI integration | Google Gemini API |
| Tool integration | Gemini function calling |
| Local persistence | SQLite |
| Language | Python |

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/ekanshigoyal2007/EduLoop.git
cd EduLoop
```

### 2. Create and activate a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure Gemini (optional)

Set your API key as an environment variable. Keep it private and do not commit it to the repository.

**Windows PowerShell**
```powershell
$env:GEMINI_API_KEY="YOUR_API_KEY"
```

**macOS / Linux**
```bash
export GEMINI_API_KEY="YOUR_API_KEY"
```

The catalogue interface can be explored without a configured key; AI-powered features require the key.

### 5. Start the Streamlit application

```bash
streamlit run app.py
```

### 6. Start the API (optional)

In a second terminal, from the project directory:

```bash
uvicorn api:app --reload
```

The API runs locally at `http://127.0.0.1:8000`. Its recommendation endpoint is:

```http
POST /find-book
Content-Type: application/json

{"request": "I need an affordable data structures textbook for my course"}
```

## Project structure

```text
EduLoop/
├── app.py           # Streamlit application and book workflows
├── api.py           # FastAPI recommendation endpoint
├── requirements.txt # Python dependencies
└── test_ai.py       # AI-related test script
```

The SQLite database file is created locally by the application when needed.

## Project status

EduLoop is a **local prototype**. The Streamlit application and FastAPI endpoint are designed to run locally; a public production deployment is not currently provided in this repository.

## Creator

<div align="center">

**Ekanshi Goyal**  
B.Tech · Computer Science and Business Systems

[GitHub](https://github.com/ekanshigoyal2007) · [LinkedIn](https://www.linkedin.com/in/ekanshi-goyal-3a4881426/)

</div>
