# FlyRank ML Internship — Wajeeh Hasan

My assignment workspace for the FlyRank machine learning internship, focused on content review prioritization and the information available when a model makes a decision.

The repository was created from the FlyRank internship starter template. The shared example pipeline and starter metrics are supplied learning material. My assignment work is under `work/notebooks/`.

## Assignment work

| Notebook | Work visible in the repository |
| --- | --- |
| [Research question](work/notebooks/w01_research_question.ipynb) | Content refresh question and provisional evaluation plan |
| [ML task framing](work/notebooks/w02_ml_task_framing.ipynb) | Ranking task, target proxies, and data exploration |
| [Data contract](work/notebooks/w03_data_contract.ipynb) | Draft record grain, observation window, and future-label separation |
| [Baseline scoring](work/notebooks/w04_baseline_score.ipynb) | Saved code and outputs for signals, reason codes, and a ranked review queue |

The remaining assignment notebooks include starter sections. Their presence does not establish completed experiments. Execution counts and stored outputs also do not prove a notebook will run in a fresh environment.

## What to review

Start with the baseline scoring notebook to see the rule definition and review workflow. Read the data contract for the proposed distinction between historical features and future outcomes. Earlier assignment notes include example results from the starter pipeline. They should not be read as my independently validated model results.

The separate [SEO Data Leakage Analysis project](https://github.com/Wa-codefrop/-Machine-Learning-Data-Leakage-Analysis-Category) contains a standalone comparison, regression tests, and a dashboard. It uses separate datasets.

## Run the supplied examples

From the repository root, install the dependencies and run the reference pipeline.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/run_all.py
```

Assignment notebooks can also be opened through their Colab links. Warehouse-dependent cells require the dataset access described in [SETUP.md](SETUP.md). The full assignment set was not rerun during this documentation update.

## Starter material and data terms

- [Original starter README](STARTER_GUIDE.md)
- [Setup](SETUP.md) and [repository guide](GUIDE.md)
- [Data dictionary](docs/data-dictionary.md)
- [Data-use terms](DATA_USE.md) and [code license](LICENSE)

The bundled anonymized sample is distinct from the gated warehouse. Follow the data-use terms for any additional data. Starter examples and track instructions remain credited to the FlyRank internship team.
