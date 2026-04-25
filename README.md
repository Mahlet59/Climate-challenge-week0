## Completed Setup Tasks

### 1. Repository & Environment

- **Repository Name:** `climate-challenge-week0`
- **Local Setup:** Initialized a Python virtual environment for dependency isolation.
- **Dependency Management:** Created `requirements.txt` to track project packages.
- **Version Control:** Configured `.gitignore` to exclude `data/` folders, `.csv` files, and `.ipynb_checkpoints/`.

### 2. Branching & Commit History

The project setup was conducted on a dedicated branch using standardized messaging:

- **Branch Name:** `setup-task`
- commited files multiple times.

### 3. Continuous Integration

Integrated a GitHub Actions workflow located at `.github/workflows/ci.yml`. This pipeline automates the following on every push to the `main` branch:

- Python environment setup.
- Installation of dependencies via `pip install -r requirements.txt`.
