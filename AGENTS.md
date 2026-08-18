# Bidfox

## Cursor Cloud specific instructions

This repository is a **Python document generator**, not a long-running service. There are no web servers, databases, ports, or background services to start.

- What it does: `scripts/generate_di_gendirector.py` builds two Russian HR/corporate `.docx` documents (job description of the General Director and the shareholders' meeting protocol) formatted per ГОСТ Р 7.0.97-2016, using the `python-docx` library.
- Only dependency: `python-docx` (declared in `requirements.txt`). It is installed by the update script into the user site-packages.
- Run (this is the "build"/end-to-end task):
  ```bash
  python3 scripts/generate_di_gendirector.py
  ```
  It writes both `.docx` files to `документы/кадровые/` and also copies them to the repository root. Paths and filenames are Cyrillic — always quote them in the shell.
- Assets in `scripts/assets/` (`bidfox-logo.png`, `bidfox-bar.png`) are used as letterhead; the script must be run from a checkout where these exist (paths are resolved relative to the script, so the working directory does not matter).
- There is **no test suite, linter, or build system**. To validate output, re-open the generated files with `python-docx` (`Document(path)`) and confirm paragraphs/tables are present.
