# Data Quality Monitor

A small data-quality checker and Streamlit viewer. It runs six checks on a CSV, surfaces findings, and writes a business-readable report with recommended actions.

## Run

```bash
pip install -r requirements.txt
python3 data_quality_checks.py   # regenerates quality_report.md
streamlit run app.py             # optional interactive view
```

## What it checks

Six dimensions: completeness, uniqueness, validity, anomaly, lineage and timeliness. The bundled `sample_dataset.csv` contains synthetic defects so the report has real findings to classify.

## Files

- `data_quality_checks.py`: checker and report generator.
- `app.py`: optional Streamlit view.
- `sample_dataset.csv`: synthetic sample data.
- `quality_report.md`: generated report.

## Limits

Six simple rules are a starting point, not a governance program. The sample data is synthetic.

## License

MIT. See `LICENSE`.
