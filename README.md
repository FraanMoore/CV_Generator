# CV Generator

This project makes the job application process easier by generating CVs tailored to specific job offers, with or without AI assistance. It also helps you track applications and edit your base CV.

The project includes a Python command-line generator and API, plus a React/Vite frontend for generating documents and managing applications.

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10 or newer
- Node.js 20.19 or newer, or 22.12 or newer, and npm
- An Anthropic API key when using AI-assisted generation

### Installation

From the repository root, create and activate a Python virtual environment, then install the backend dependencies:

```bash
cd cv_reader
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

In another terminal, install the frontend dependencies:

```bash
cd cv_reader/frontend
npm ci
```

AI-assisted generation requires an Anthropic API key. Set it in the terminal where you run the CLI or backend, or add it to `cv_reader/.env`:

```bash
export ANTHROPIC_API_KEY="your-api-key"
```

### Run the application

Start the backend API from `cv_reader`:

```bash
cd cv_reader
source .venv/bin/activate
uvicorn src.api:app --reload --port 8000
```

In a second terminal, start the frontend:

```bash
cd cv_reader/frontend
npm run dev
```

Open the URL printed by Vite, usually `http://localhost:5173`. The frontend uses `http://localhost:8000` for the API by default. To use a different API URL, set it when starting Vite:

```bash
VITE_API_BASE_URL="http://localhost:8000" npm run dev
```

The frontend lets you generate applications, review generated files, update application details and status, and edit the base CV.

## Generate documents from the command line

Run these commands from `cv_reader` with the virtual environment activated. The job description is a plain-text file; replace the example file and company and role values with your own.

With AI assistance:

```bash
python jobtailor.py job_offer.txt \
  --job-url "https://example.com/job" \
  --company "Example Company" \
  --role "Frontend Developer" \
  --lang both \
  --out output \
  --ai
```

To generate documents without AI (the CLI default), omit `--ai`:

```bash
python jobtailor.py job_offer.txt \
  --company "Example Company" \
  --role "Software Developer" \
  --lang both \
  --out output
```

Use `--lang es`, `--lang en`, or `--lang both` to choose the output language. Generated files are saved in a timestamped subdirectory of `cv_reader/output/`. Depending on the selected language, this includes CV and cover-letter DOCX files and a text summary. Application history is recorded in `output/index.csv` and `output/index.jsonl`.

The base CV used for generation is `cv_reader/data/cv_master.json`; update it with your own information before generating documents.

## Useful frontend commands

Run these from `cv_reader/frontend`:

```bash
npm run lint
npm run test:run
npm run build
```

## Project structure

```text
cv_reader/
├── data/cv_master.json     # Base CV data
├── frontend/               # React/Vite application
├── output/                 # Generated documents and application history
├── src/                    # Python API and generation modules
├── templates/              # DOCX template
├── jobtailor.py            # Command-line generator
└── requirements.txt        # Python dependencies
```
