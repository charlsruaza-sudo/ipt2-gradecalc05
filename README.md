# ipt2-gradecalc

![CI](https://github.com/charlsruaza-sudo/ipt2-gradecalc05/actions/workflows/ci.yml/badge.svg)

A small grade calculator for IT 316 – Integrative Programming and Technologies 2.
It computes a final grade (30% prelim, 30% midterm, 40% finals) and a PASSED/FAILED remark.


## Team

Team description: Team description: Built by Charls and Jessa for IT 316.

| Role      | Name             | GitHub username        |
|-----------|------------------|------------------------|
| Partner A | Charls Ruaza     | charlsruaza-sudo       |
| Partner B | Jessa Ceniza     | valerosojessa06-stack  |

## How to run the tests

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate      macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -v --cov=grades --cov-report=term-missing
```
