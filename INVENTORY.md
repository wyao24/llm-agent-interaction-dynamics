# Inventory

## Important Files Found

- Notebooks:
  - `LLM_Dynamics_Model.ipynb`
  - `LV_test_(23_3).ipynb`
  - `LV_test_3_(9_3).ipynb`
  - `LV_test_collision_(9_3).ipynb`
- Report:
  - `LLM_Dynamics.pdf`
- Presentation:
  - `Inspiration presentation.pptx`

## Files Moved

- `LLM_Dynamics_Model.ipynb` -> `notebooks/LLM_Dynamics_Model.ipynb`
- `LV_test_(23_3).ipynb` -> `notebooks/LV_test_(23_3).ipynb`
- `LV_test_3_(9_3).ipynb` -> `notebooks/LV_test_3_(9_3).ipynb`
- `LV_test_collision_(9_3).ipynb` -> `notebooks/LV_test_collision_(9_3).ipynb`
- `LLM_Dynamics.pdf` -> `reports/LLM_Dynamics.pdf`
- `Inspiration presentation.pptx` -> `docs/Inspiration presentation.pptx`

## Files Left Ambiguous

- The three `LV_test...` notebooks appear to be experimental variants or iteration snapshots.
- Their filenames are still rough and date-like, but they were kept in `notebooks/` rather than archived because they may represent active analysis work.

## Files That May Be Duplicates

- No obvious byte-for-byte duplicates were found in the initial scan.
- The `LV_test...` notebooks may contain overlapping or redundant experiment workflows, but that was not resolved in this first-pass organization.

## Recommended Next Cleanup Steps

- Review the `LV_test...` notebooks and decide which are canonical versus archival
- Add environment and dependency documentation for notebook execution
- Decide whether reusable model or analysis code should move from notebooks into a future `src/` directory
- Expand project documentation once scope, methods, and key results are stable
