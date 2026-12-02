# AI Usage & Verification Declaration
- **Tools Used:** Google Gemini (for literature structuring, LaTeX report drafting, code auditing, and documentation alignment).
- **Scope of Assistance:** Structuring the three-source literature matrix (LOL, ExDark, Gu et al. CVPR 2025), verifying compliance with Subject 22 experimental safeguards, and drafting repository documentation templates.
- **Verification Process:** `subject22_exdark_kaggle.ipynb` was inspected line-by-line, executed on GPU, and verified against deterministic split manifests (`val_ids.csv`, `test_ids.csv`) and raw output CSVs (`results.csv`, `ablation.csv`). All citations were cross-checked against official publications.
