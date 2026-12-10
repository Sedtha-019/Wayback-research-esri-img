# Setup (once per computer)

1. Install **Python 3.11 or 3.12**, **Git** and **VS Code** (with the Python and Jupyter extensions).
2. Get the project and open a terminal in it:
   ```
   git clone <repo-url>
   cd wayback-research
   ```
3. Create and activate a virtual environment called `.venv`:
   ```
   python -m venv .venv
   .venv\Scripts\activate          (Windows)
   source .venv/bin/activate       (Mac / Linux)
   ```
4. Install the packages and the notebook-output cleaner:
   ```
   pip install -r env/requirements.txt
   nbstripout --install
   ```
5. Edit `.env` (your personal settings: your name, and the data folder if not the default).
   If you cloned the repo from GitHub there is no `.env` (git never shares it), so create it first:
   ```
   copy .env.example .env          (Windows)
   cp .env.example .env            (Mac / Linux)
   ```

Then open `notebooks/00_start_here.ipynb` in VS Code, choose the `.venv` kernel
(top right, "Select Kernel"), and press **Run All**. Every check should say OK.
