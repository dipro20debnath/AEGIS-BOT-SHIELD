# Study results (real data)

First analysis of the real study data, run on 2026-12-02 on the study server just before it was deleted
(THESIS_NOTES §2.21). Reading and caveats: THESIS_NOTES §8.

- `REPORT.md`: tables for the thesis
- `results.json`: all numbers
- `roc_pr.png`, `roc_pr.pdf`: ROC and precision-recall figure

Run with Python 3.12, scikit-learn 1.9.1, XGBoost 3.4.1, NumPy 2.5.5. Reproduce from the decrypted archive:

```bash
cd packages/ml-engine
python scripts/study_analysis.py --export <export-final> --out ../../docs/thesis/results/study
```

The method is in `packages/ml-engine/aegis_ml/evaluation/study.py`; see THESIS_NOTES §2.18.

Do not commit the dataset itself: it stays in the encrypted archive (7z, AES-256) on the researcher's laptop
and in a private Google Drive folder (protocol §7). Only the aggregate results belong in this folder.
