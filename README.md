<h1 align="center">
  <a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com/?lines=Hi,+I'm+Dr.+Nicole+Dean;Data+Scientist+%7C+PhD+in+Computational+Data+Science;Tree-Based+ML+%E2%80%A2+Forecasting+%E2%80%A2+Generative+AI&center=true&size=28&width=760&height=50&color=0B5D4B" alt="Typing intro" /></a>
</h1>

<h3 align="center">Data Scientist with a PhD. I build predictive models, forecasting systems and GenAI applications, and I explain them so business teams can act on them.</h3>

<p align="center">
  <a href="https://linkedin.com/in/dr-nicole-dean"><img src="https://img.shields.io/badge/LinkedIn-dr--nicole--dean-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Location-Charlotte,_NC-0B5D4B?style=flat" alt="Charlotte, NC"/>
  <img src="https://img.shields.io/badge/Open_to-Data_Science_%26_AI_roles-FF6F59?style=flat" alt="Open to Data Science and AI roles"/>
</p>

---

## About Me

- **PhD, Computational Data Science & Engineering**, North Carolina A&T State University. My dissertation, *Subsampling Big Data for Tree-Based Learning Algorithms*, compared eight subsampling designs (simple random sampling plus seven alternatives, including leverage-based methods I adapted for tree models) for Random Forest and Gradient Boosting, measuring prediction error, consistency, variability and training time.
- **Data Scientist Associate at JPMorgan Chase** (Workforce Planning, Consumer & Community Banking). I produce quarterly call-center wait-time predictions for the forecasting team, building and evaluating the underlying models with Python, SQL and time-series data.
- **Many years teaching mathematics and statistics** at college level, including as an Associate Professor. I turn complex models into clear decisions for non-technical audiences.
- **Current focus:** applying ML and Generative AI to insurance and risk: actuarial frequency modeling, document intelligence (OCR + LLMs), LLM evaluation and prompt engineering.
- **Ask me about:** Random Forest and Gradient Boosting, subsampling big data, forecasting, model interpretability, teaching statistics.

---

## Featured Projects

### [claims-frequency-model](https://github.com/nicoleddean1-boop/claims-frequency-model) · [Live demo](https://claims-frequency-model.streamlit.app/)

Insurance claim-frequency modeling: an actuarial Poisson GLM vs gradient boosting, plus a big-data subsampling study from my PhD. Public data (678,013 French motor policies, 95% with no claim).

- On a 169,504-policy hold-out, Optuna-tuned LightGBM raised Gini from 0.279 to 0.349 over an exposure-weighted Poisson GLM, and deviance explained from 5.1% to 9.3% (paired-bootstrap 95% CI for the gain: [0.024, 0.028]).
- Predictions calibrated within 5.4% in every risk decile (top decile: 0.318 predicted vs 0.319 observed claims per year).
- Subsampling: inverse-probability-weighted balanced sampling reached Gini 0.336 on 25% of the data (full data: 0.343) in about a quarter of the training time; unweighted, it overpredicted claims 3.6×.
- SHAP interpretation, a fairness ablation (Gini 0.316 with no location features, above the full GLM), a model card, 34 tests with GitHub Actions CI, and a FastAPI service containerized with Docker.

`Python` `scikit-learn` `LightGBM` `Optuna` `SHAP` `FastAPI` `Docker` `Streamlit` `pytest`

### [uw-doc-assistant](https://github.com/nicoleddean1-boop/uw-doc-assistant) · [Live demo](https://uw-doc-assistant.streamlit.app/)

A GenAI assistant that turns synthetic medical reports, including scans, into structured underwriting facts (each with a quote and page number) and a five-bullet cited summary. Synthetic data only.

- Pipeline: OCR (Tesseract) → PII redaction (Presidio) → LLM extraction with a Pydantic schema at temperature 0 → rules layer for risk flags.
- Evaluation harness: field-level precision/recall/F1, a grounding check for hallucinations, a paired-bootstrap prompt A/B test, run-to-run consistency and a hand-checked LLM-as-judge.
- On 15 reports (171 facts): F1 0.994 with 0% hallucinated facts; the best prompt's +0.006 F1 margin was not significant (95% CI [0.000, 0.015]), and temperature 0 still changed 1 of 15 outputs.
- OCR preprocessing cut scan errors from 26.9% to 1.7%; redaction removed 99.5% of identifiers on 30 unseen documents and kept 100% of clinical text; containerized with Docker; 88 mocked-LLM tests in CI; total LLM cost about $0.44.

`Python` `LLM APIs` `Prompt Engineering` `Pydantic` `Tesseract OCR` `Presidio` `Streamlit` `Docker` `pytest`

### PhD Research: Subsampling Big Data for Tree-Based Learning

Compared Random Forest and Gradient Boosting trained on eight subsampling designs (simple random sampling plus seven alternatives) against full datasets, on 1M simulated observations and 5.6M real flight records, measuring the trade-off between prediction error, stability and training time.

---

## Skills & Tools

### Languages

<div align="center">
  <a href="https://www.python.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" title="Python" alt="Python" width="55" height="55"/></a>
  <a href="https://www.r-project.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/r/r-original.svg" title="R" alt="R" width="55" height="55"/></a>
  <a href="https://www.postgresql.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azuresqldatabase/azuresqldatabase-original.svg" title="SQL" alt="SQL" width="55" height="55"/></a>
</div>

### Data Science & ML

<div align="center">
  <a href="https://pandas.pydata.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" title="pandas" alt="pandas" width="55" height="55"/></a>
  <a href="https://numpy.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" title="NumPy" alt="NumPy" width="55" height="55"/></a>
  <a href="https://scikit-learn.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/scikitlearn/scikitlearn-original.svg" title="scikit-learn" alt="scikit-learn" width="55" height="55"/></a>
  <a href="https://matplotlib.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/matplotlib/matplotlib-original.svg" title="Matplotlib" alt="Matplotlib" width="55" height="55"/></a>
  <a href="https://jupyter.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original.svg" title="Jupyter" alt="Jupyter" width="55" height="55"/></a>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Random_Forest-0B5D4B?style=flat" alt="Random Forest"/>
  <img src="https://img.shields.io/badge/Gradient_Boosting-0B5D4B?style=flat" alt="Gradient Boosting"/>
  <img src="https://img.shields.io/badge/LightGBM-0B5D4B?style=flat" alt="LightGBM"/>
  <img src="https://img.shields.io/badge/SVM-0B5D4B?style=flat" alt="SVM"/>
  <img src="https://img.shields.io/badge/GLMs-0B5D4B?style=flat" alt="GLMs"/>
  <img src="https://img.shields.io/badge/Time--Series_Forecasting-0B5D4B?style=flat" alt="Time-series forecasting"/>
  <img src="https://img.shields.io/badge/SHAP-0B5D4B?style=flat" alt="SHAP"/>
  <img src="https://img.shields.io/badge/Seaborn-0B5D4B?style=flat" alt="Seaborn"/>
</p>

### Generative AI

<p align="center">
  <img src="https://img.shields.io/badge/LLM_APIs-FF6F59?style=flat" alt="LLM APIs"/>
  <img src="https://img.shields.io/badge/Prompt_Engineering-FF6F59?style=flat" alt="Prompt Engineering"/>
  <img src="https://img.shields.io/badge/RAG-FF6F59?style=flat" alt="RAG"/>
  <img src="https://img.shields.io/badge/Structured_Outputs-FF6F59?style=flat" alt="Structured Outputs"/>
  <img src="https://img.shields.io/badge/LLM_Evaluation-FF6F59?style=flat" alt="LLM Evaluation"/>
  <img src="https://img.shields.io/badge/OCR-FF6F59?style=flat" alt="OCR"/>
  <img src="https://img.shields.io/badge/GitHub_Copilot-FF6F59?style=flat" alt="GitHub Copilot"/>
</p>

### Engineering & Tools

<div align="center">
  <a href="https://git-scm.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" title="Git" alt="Git" width="55" height="55"/></a>
  <a href="https://github.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/github/github-original.svg" title="GitHub" alt="GitHub" width="55" height="55"/></a>
  <a href="https://www.docker.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" title="Docker" alt="Docker" width="55" height="55"/></a>
  <a href="https://fastapi.tiangolo.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" title="FastAPI" alt="FastAPI" width="55" height="55"/></a>
  <a href="https://code.visualstudio.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vscode/vscode-original.svg" title="VS Code" alt="VS Code" width="55" height="55"/></a>
  <a href="https://www.microsoft.com/power-platform/products/power-bi" target="_blank" rel="noreferrer"><img src="https://img.icons8.com/color/96/power-bi.png" title="Power BI" alt="Power BI" width="55" height="55"/></a>
</div>

---

## Experience at a Glance

| Role | Organization | Years |
|---|---|---|
| Data Scientist Associate, Workforce Planning | JPMorgan Chase | 2022 – present |
| Associate Professor of Mathematics | Livingstone College | 2014 – 2022 |
| Mathematics / Statistics Instructor (Adjunct) | Central Piedmont CC, Wingate University, Rowan-Cabarrus CC | 2012 – 2021 |
| Data Science Intern | US Army Engineer Research & Development Center | 2016 – 2017 |

---

## Connect with Me

<p align="center">
  <a href="https://linkedin.com/in/dr-nicole-dean" target="_blank"><img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="LinkedIn" style="height: 3rem; width: 3rem;"></a>&nbsp;
  <a href="mailto:nicoled.dean1@gmail.com"><img src="https://img.icons8.com/?size=100&id=37246&format=png&color=000000" alt="Email" style="height: 3rem; width: 3rem;"></a>
</p>

<p align="center">nicoled.dean1@gmail.com</p>

---

## GitHub Stats

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=nicoleddean1-boop&theme=tokyonight&hide_border=true" width="49%" alt="GitHub streak"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=nicoleddean1-boop&layout=compact&theme=tokyonight&hide_border=true" width="40%" alt="Top languages"/>
</p>

## Contribution Graph

<img src="https://github-readme-activity-graph.vercel.app/graph?username=nicoleddean1-boop&theme=tokyo-night&hide_border=true" width="100%" alt="Contribution graph"/>
