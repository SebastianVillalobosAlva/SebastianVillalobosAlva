AI Safety & Interpretability | M.S. Data Science & Analytics, Georgetown University (May 2027) | Ex-Scale AI & Welo Data

I study whether behavior installed in a model's weights works the same way as behavior installed in its activations, and whether you can tell from the inside. Before Georgetown I spent about four years at Scale AI and Welo Data building LLM evaluation frameworks, quality-linting systems, and production ML pipelines. Georgetown TA for seven courses in SQL, ML, and applied AI. Based in Washington, DC, originally from Mexico City.

### Areas of Interest

- Interpreting neural networks and LLMs: steering, circuits, sparse autoencoders (PyTorch, Hugging Face)
- Whether safety behavior is represented in a model's internals or only trained into its outputs
- LLM evaluation, RLHF alignment, and rigorous, pre-registered experiment design

### Featured Projects

| Project | What it does | Tech |
|---|---|---|
| [TuneCheck](https://github.com/SebastianVillalobosAlva/TuneCheck) | Fine-tunes a Qwen3 model and compares it with its base on the actions each takes in a sandboxed tool-using workflow. Code scores each action and flags a candidate that loses 2 or more cases. Validated on one model and one workflow, with one harmful adapter, so there is no detection rate yet. | QLoRA, MCP, Qwen3, Python |
| [Stoic-Steering](https://github.com/SebastianVillalobosAlva/Stoic-Steering) | Compares activation steering (CAA) with LoRA on Llama-3.2-3B. Under matched decoding, only LoRA moved decisions at the tested strength. An earlier positive CAA result turned out to be a decoding artifact, which I caught and documented. | PyTorch, Transformers, LoRA |
| [ModelLens](https://github.com/SebastianVillalobosAlva/ModelLens) | Architecture-agnostic interpretability toolkit for transformers, CNNs, RNNs, and SAEs, with an MCP server that exposes it to agent workflows. | PyTorch, MCP |
| [repo-radar](https://github.com/SebastianVillalobosAlva/repo-radar) | Puts everything in a GitHub repo that needs a person on one page every morning, with an optional map of what a team has built and what is missing. Built with teammates for a class team project. | Python, Claude Code plugin |
| [Smart AI Gateway](https://github.com/SebastianVillalobosAlva/Smart-AI-Gateway) | Self-healing LLM gateway for banking support. Routes each message to Qwen3-1.7B or Qwen3-4B on vLLM, monitors answer quality, and disables, reroutes or rolls back failing models. Georgetown DSAN 6700 team project (my fork of the team repo). | FastAPI, vLLM, Prometheus, Grafana, Postgres |

## Experience

- **Research Assistant**, Georgetown McDonough, Future of Work Initiative (Aug 2026 - Present): Researching LLM uncertainty quantification with Prof. Babak Zafari.
- **Data Science & Analytics Engineer**, Welo Data (Nov 2024 - Aug 2025): Built an XGBoost model predicting task difficulty across 120k+ records (+10% annotation accuracy) and a GMM-based rater-project recommender (+15% and +10% annotation quality on two projects). Automated a Redshift financial ETL pipeline at a 0.001% error rate, cutting reconciliation time by 70%.
- **Data Operations Engineer**, Scale AI (Oct 2022 - Nov 2024): Built automated evaluation frameworks for NVIDIA Nemotron's RLHF alignment using GPT-4 as a judge and the HelpSteer2 methodology, and an LLM quality-linting system that improved approval rates by 20%.
- **Operations Data Specialist**, Scale AI (Feb 2021 - Nov 2021): Ran data annotation operations, tracking throughput and payroll with SQL and Python.

## Publications

- *Global Security Blind Spots: Translation as a Safety Bypass in Low-Resource Languages*, co-author, NeurIPS 2026 Workshop on Foundations of Language Model Security (FLMSec)
- *Protein Science Meets Artificial Intelligence: A Systematic Review*, Frontiers in Bioengineering and Biotechnology (2022)

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)
![Amazon Redshift](https://img.shields.io/badge/Redshift-8C4FFF?style=flat&logo=amazonredshift&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Also:** LoRA, activation steering, XGBoost, MCP

## Education

- **Georgetown University:** M.S., Data Science & Analytics (expected May 2027), GPA 4.0/4.0, merit scholarship. TA for seven courses including Database Systems & SQL, Machine Learning Foundations, Advanced Machine Learning & AI, and AI Modeling in Practice. Co-designed Applied AI Lab, a non-technical AI course for MBA students.
- **Universidad Iberoamericana:** B.S., Mechatronics & Production Engineering. Tuition scholarship for academic merit.

## Connect

[LinkedIn](https://www.linkedin.com/in/sebastian-villalobos-alva/) | [Email](mailto:s.villalobos.alva@gmail.com) | [Portfolio](https://sebastianvillalobosalva.github.io/)
