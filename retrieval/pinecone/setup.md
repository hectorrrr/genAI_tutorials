This setup file applies to every tutorial notebook for pinecone based retrieval.
Follow these steps to get everything working.

> **Important:** Run all commands **from the folder that contains this `setup.md`** (i.e., `cd` into the tutorial folder first).

---

## 1) Prerequisites

- Python 3.9+ recommended
- A terminal (macOS/Linux) or PowerShell (Windows)
- A free Pinecone account and API key (If you don't have an account go to [pinecone](https://www.pinecone.io/) and sign up for one.)

---

## 2) Create & activate a virtual environment

### macOS / Linux
```bash
# From the folder that contains setup.md
python3 -m venv .venv
source .venv/bin/activate
```

Windows (PowerShell)
```bash
# From the folder that contains setup.md
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
```

3) Install dependencies

```bash
pip install -r requirements.txt
```