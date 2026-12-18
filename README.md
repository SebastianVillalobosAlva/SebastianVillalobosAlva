LLM Evaluation, AI Safety & Interpretability | M.S. Data Science & Analytics, Georgetown University (May 2027) | Ex-Scale AI & Welo Data

I study whether behavior installed in a model's weights works the same way as behavior installed in its activations, and I build evaluations that score fine-tuned models on the actions they take. Before Georgetown I spent over four years at Scale AI and Welo Data building LLM evaluation frameworks, quality-linting systems, and production ML pipelines. Based in Washington, DC, originally from Mexico City.

### Areas of Interest

- Interpreting neural networks and LLMs: steering, circuits, sparse autoencoders (PyTorch, Hugging Face)
- Whether safety behavior is represented in a model's internals or only trained into its outputs
- LLM evaluation, RLHF alignment, and rigorous, pre-registered experiment design

### Featured Projects

| Project | What it does | Tech |
|---|---|---|
| [TuneCheck](https://github.com/SebastianVillalobosAlva/TuneCheck) | Fine-tunes a Qwen3 model and compares it with its base on the actions each takes in a sandboxed tool-using workflow. I built the sandbox and the code-only scorer. Two human labelers agreed with the scorer on all 18 task-completion calls. Over three runs, the audit flagged one deliberately harmful test adapter 3/3 times and a benign one 0/3. Tested on one model and one workflow, so this is not a detection rate. | QLoRA, MCP, Qwen3, Python |
| [Stoic-Steering](https://github.com/SebastianVillalobosAlva/Stoic-Steering) | Compares activation steering (CAA) with LoRA on Llama-3.2-3B. Under matched decoding, steering didn't change decisions, and in a pre-registered test on 100 dilemmas LoRA's shifts tracked Seneca's phrasing in the answer options, not the dilemma. An earlier positive CAA result turned out to be a decoding artifact, which I caught and documented. | PyTorch, Transformers, LoRA |
| [ModelLens](https://github.com/SebastianVillalobosAlva/ModelLens) | Architecture-agnostic interpretability toolkit for transformers, CNNs, LSTMs and MLPs (activation patching, circuit discovery, logit lens, SAEs, probes), with an MCP server that exposes it to agent workflows. | PyTorch, MCP |
| [repo-radar](https://github.com/SebastianVillalobosAlva/repo-radar) | Puts everything in a GitHub repo that needs a person on one page every morning, with an optional map of what a team has built and what is missing. Built with teammates for a class team project. | Python, Claude Code plugin |
| [Smart AI Gateway](https://github.com/SebastianVillalobosAlva/Smart-AI-Gateway) | LLM gateway for banking support. Routes each message to Qwen3-1.7B or Qwen3-4B on vLLM, monitors answer quality, and disables, reroutes or rolls back failing models. Georgetown DSAN 6700 team project (my fork of the team repo). | FastAPI, vLLM, Prometheus, Grafana, Postgres |

## Experience

- **Research Assistant**, Georgetown McDonough, Future of Work Initiative (Aug 2026 - Present): Researching LLM uncertainty quantification with Prof. Babak Zafari.
- **Data Science Intern**, Welo Data (Jun 2026 - Aug 2026): Built the evaluation pipeline and ran the analysis for a NeurIPS 2026 workshop paper. Prompts handled safely in English produced unsafe completions in 22-44% of their low-resource translations (10 models, 78 languages).
- **Data Science & Analytics Engineer**, Welo Data (Nov 2024 - Aug 2025): Built an explainable XGBoost task-allocation model (120k+ records), raising annotation accuracy from 70% to 80%, and a GMM recommender that matched new raters to best-fit projects, raising annotation accuracy from 55% to 65-70%. Automated pre-invoice billing reconciliation in Redshift, cutting the check from about a week to under a day.
- **Data Operations Engineer**, Scale AI (Oct 2022 - Nov 2024): Built GPT-4-as-a-judge pipelines for NVIDIA Nemotron RLHF, scoring responses on HelpSteer2's five attributes and comparing judge scores with human reviewer labels to select reward-model training data. Built reusable LLM and JSONata linters adopted across the GenAI org, ending engineer reviews of per-project linter PRs and cutting the Ops team's manual flag checks by 40%.
- **Operations Data Analyst & Specialist**, Scale AI (Feb 2021 - Oct 2022): Ran data annotation operations, tracking throughput and payroll with SQL and Python.

## Publications

- *Global Security Blind Spots: Translation as a Safety Bypass in Low-Resource Languages*, co-author, NeurIPS 2026 Workshop on Foundations of Language Model Security (FLMSec)
- *Protein Science Meets Artificial Intelligence: A Systematic Review and a Biochemical Meta-Analysis of an Inter-Field*, Frontiers in Bioengineering and Biotechnology (2022)

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Amazon Redshift](https://img.shields.io/badge/Redshift-8C4FFF?style=flat&logo=amazonredshift&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**LLM & ML:** vLLM, LoRA/QLoRA, activation steering, XGBoost, scikit-learn, Pandas, NumPy, Matplotlib/Seaborn · **Serving & monitoring:** FastAPI, Prometheus, Grafana, MCP, Claude Code · **Other languages & data:** TypeScript, R, MATLAB, C, MongoDB, JSONata, bash/Linux

## Education

- **Georgetown University:** M.S., Data Science & Analytics (expected May 2027), GPA 4.0/4.0, merit scholarship. TA for seven courses including Database Systems & SQL, Machine Learning Foundations, Advanced Machine Learning & AI, and AI Modeling in Practice. Co-designed Applied AI Lab, a non-technical AI course for MBA students.
- **Universidad Iberoamericana:** B.S., Mechatronics & Production Engineering. Tuition scholarship for academic merit.

## Connect

[LinkedIn](https://www.linkedin.com/in/sebastian-villalobos-alva/) | [Email](mailto:s.villalobos.alva@gmail.com) | [Portfolio](https://sebastianvillalobosalva.github.io/)
