# Intelligent Profiling Engine

**What:** A Python profiling application combining clustering, anomaly detection, NLP signals and human review. **Why:** Make profiling decisions inspectable instead of treating a model output as a final decision.

## Screenshot

> **Screenshot pending:** Add a screenshot captured from the current Streamlit interface, with synthetic records only.

## Problem and intended users

Analysts working with changing records need ways to identify patterns, unusual observations and text signals while retaining a human review step. This project is an experimental profiling workbench. It is not a beneficiary eligibility tool, a clinical system or an automated decision-maker.

## Current capabilities

- K-Means clustering for grouping profiles.
- Isolation Forest anomaly detection.
- NLP components documented in the codebase: spaCy named-entity recognition, TextBlob sentiment and SentenceTransformer embeddings.
- Human review actions, including validations and overrides stored with profiles.
- Streamlit web interface, Tkinter desktop interface and interactive CLI.
- Configurable synthetic-data generation for multiple demonstration domains.
- Pytest suite, GitHub Actions workflow, Docker files and developer commands in the Makefile.

## Stack

- Python
- pandas and NumPy
- scikit-learn
- spaCy, TextBlob and sentence-transformers
- Streamlit and Tkinter
- pytest, Docker and GitHub Actions

## 60-second quickstart

```bash
git clone https://github.com/collins-muchiri/intelligent-profiling-engine.git
cd intelligent-profiling-engine
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows PowerShell
.venv\\Scripts\\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install and launch:

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
streamlit run app.py
```

Open the local URL printed by Streamlit. For tests and developer tools:

```bash
pip install -r requirements-dev.txt
make test
make lint
make type
make security
```

## Architecture

```text
Synthetic generator or user-provided test records
                 |
                 v
        Profile representation
                 |
       +---------+----------+
       |                    |
       v                    v
  Clustering          Anomaly detection
       |                    |
       +---------+----------+
                 |
                 v
       NLP text signals (when enabled)
                 |
                 v
       Human validation / override
                 |
                 v
   Streamlit UI | Tkinter UI | CLI
                 |
                 v
          Local persistence
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the repository's design notes.

## Results

**What can be inspected:** application entry points, profiling and NLP modules, synthetic-data generator, tests, CI workflow, audit notes and changelog are committed in this repository.

**No performance result is claimed here.** Do not infer predictive accuracy, fairness, operational suitability or processing scale from the existence of the algorithms. Re-run the tests and publish a task-specific evaluation before making those claims.

## Data sources

- The repository includes a configurable synthetic-data generator. Use generated records for demonstrations and tests.
- For a local experiment, an operator may supply records in the formats supported by the application. Review their provenance and permissions first.
- No real beneficiary dataset or UN/NGO client dataset is claimed as part of this public portfolio project.

## Limitations and responsible use

- Synthetic examples do not establish performance on real programme data.
- Clustering and anomaly scores are signals for review, not evidence of fraud, risk or eligibility.
- Human review is required before acting on a profile.
- The open issue tracker records outstanding work on UTC timestamp normalisation, dependency-manifest consistency and enforcement of the documented permitted-use policy. Treat those as known engineering tasks, not completed controls.
- Do not load sensitive personal or beneficiary records until the permitted-use gate, privacy controls, access controls, retention and audit requirements have been implemented and reviewed.

## Roadmap

1. Resolve timestamp normalisation at ingestion and remove the narrow exception workaround.
2. Make `pyproject.toml` the dependency source of truth and verify generated dependency files in CI.
3. Implement and test the permitted-use policy gate before profile creation and export.
4. Publish evaluation datasets and task-specific quality measures, including false-positive review.
5. Add tests for data minimisation, access, retention and audit behaviour.
6. Review every dependency update against CI and the supported Python versions.

## Licence

MIT. See [LICENSE](LICENSE).
