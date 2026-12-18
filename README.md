# ipt2-gradecalc

A small grade calculator for IT 316 – Integrative Programming and Technologies 2.
It computes a final grade (30% prelim, 30% midterm, 40% finals) and a PASSED/FAILED remark.

<!-- Activity 3: paste your CI status badge on the next line -->
## Teams

Team description: Team GradeCalc builds reliable Python grading tools for IT 316.

| Role      | Name              | GitHub username            |
|-----------|-------------------|----------------------------|
| Partner A | Charls Ruaza      | charlsruaza-sudo           |
| Partner B | Jessa Ceniza      | valerosojessa06-stack      |

## How to run the tests

```bash
python -m venv .venv
# PowerShell: .\.venv\Scripts\Activate.ps1
# Command Prompt: .venv\Scripts\activate.bat
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -v --cov=grades --cov-report=term-missing --cov-fail-under=90
```
