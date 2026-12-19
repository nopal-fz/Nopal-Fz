![](https://github.com/nopal-fz/Nopal-Fz/blob/main/Header-image.png)

<h3 align="center">Naufal Faiz Nugraha - AI Engineer & Data Scientist</h3>
<p align="center">Data Science student at UNESA · Sidoarjo, Indonesia · I build LLM/RAG systems and ML pipelines that run beyond the notebook.</p>

<div align="center">
  <a href="https://nopals-fz-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="https://linkedin.com/in/naufal-faiz-nugraha-867534292"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:naufalfaiznugraha2005@gmail.com"><img src="https://img.shields.io/badge/Gmail-333333?style=for-the-badge&logo=gmail&logoColor=red" /></a>
</div>

<hr/>

## 🔭 Focus

- **LLM applications:** RAG (hybrid retrieval, reranking, corrective RAG), LangGraph agents, MCP servers
- **Data science:** credit risk modeling (WoE scorecards, gradient boosting, profit-based cutoffs), A/B testing and causal inference
- **ML engineering:** model serving with FastAPI, Docker, CI/CD with quality gates, shadow deployment and drift detection
- **Data:** ETL/ELT pipelines with Airflow and dbt, PostgreSQL, BigQuery
- **Indonesian NLP:** fine-tuning Transformers (IndoBERT and others) for text classification

## ⭐ Featured Projects

### LLM & Agent
| Project | Summary | Stack |
|---|---|---|
| [CRAG-Policy-UNESA](https://github.com/nopal-fz/CRAG-Policy-UNESA) · [demo](https://crag-policy-unesa.streamlit.app/) | QA over UNESA's academic policy documents with Corrective RAG and a 73-question eval suite in CI: rank fusion and gate tuning lifted top-1 retrieval from 0.78 to 0.95 and correct answers from 55% to 86% | Qdrant, Groq, LangSmith, Streamlit, GitHub Actions |
| [AI-Research-Agent](https://github.com/nopal-fz/AI-Research-Agent) | Research agent: topic validation → question generation → web search → source reranking → critic loop → structured report | LangGraph, LangSmith, cross-encoder, pytest, GitHub Actions |
| [Finance-Assistant-Bot](https://github.com/nopal-fz/Finance-Assistant-Bot) | Telegram expense tracker that parses free-form chat ("makan 45rb"), with scheduled reports, a web dashboard, and an MCP server for AI agents | FastAPI, PostgreSQL, MCP, Groq, Railway |

### Data Science
| Project | Summary | Stack |
|---|---|---|
| [Food-Price-Early-Warning](https://github.com/nopal-fz/Food-Price-Early-Warning) · [demo](https://food-price-early-warning.streamlit.app/) | Flags which Indonesian provinces are likely to see an unusual food price jump within two weeks. 1.6M prices scraped from Bank Indonesia's PIHPS (2018–2026), Lebaran survey pauses and typos flagged, per-commodity spike thresholds, rolling-origin evaluation (LightGBM PR-AUC 0.150 vs 0.065 for a momentum baseline at a 2–4% base rate), refreshed every working day | httpx, Pandera, LightGBM, MLflow, Prefect, FastAPI, Streamlit, Docker |
| [Credit-Risk-Scoring](https://github.com/nopal-fz/Credit-Risk-Scoring) | Default prediction on 307k Home Credit applicants from 7 tables: SQL features, WoE scorecard vs LightGBM (test AUC 0.752 vs 0.784), cutoff chosen by profit (+7.1% vs approving everyone), SHAP reasons per applicant | DuckDB, LightGBM, scikit-learn, FastAPI, Docker, GitHub Actions |
| [AB-Test-Email-Campaign](https://github.com/nopal-fz/AB-Test-Email-Campaign) | Analysis of a real 64,000-customer email experiment: SRM and balance checks, Holm-corrected effects, CUPED, segment effects, and an uplift model evaluated by IPW that loses to a simple rule | DuckDB, SciPy, statsmodels, scikit-learn |

### ML Engineering & MLOps
| Project | Summary | Stack |
|---|---|---|
| [Sentiment-Shadow-Deployment](https://github.com/nopal-fz/Sentiment-Shadow-Deployment) | Sentiment analysis for Indonesian social media slang, using shadow deployment to detect slang drift before promoting a new model | Transformers, FastAPI, Docker |
| [Indonesian Hate Speech Classifier](https://github.com/nopal-fz/End-To-End-Indonesia-Hate-Speech-Classification) | End-to-end from dataset to web app: Transformer fine-tuning, F1 and calibration evaluation, inference API | PyTorch, Transformers, FastAPI, Docker |

### Data Engineering & Analytics
| Project | Summary | Stack |
|---|---|---|
| [Customer-Churn-Pipeline-Dbt](https://github.com/nopal-fz/Customer-Churn-Pipeline-Dbt) | Raw → staging → star schema pipeline in dbt, feeding a churn model served via API | dbt, PostgreSQL, FastAPI |
| [Job-LinkedIn-ETL-with-Airflow](https://github.com/nopal-fz/Job-LinkedIn-ETL-with-Airflow) | Airflow DAG that extracts, transforms, and loads job postings into PostgreSQL | Airflow, Docker, PostgreSQL |
| [Kimia-Farma-Analytics](https://github.com/nopal-fz/Kimia-Farma-Analytics) | Business performance analysis 2020–2023 (Rakamin × Kimia Farma) with SQL and a dashboard | BigQuery, Looker Studio |

## 🛠️ Tools

<div align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,fastapi,postgres,mysql,docker,gcp,githubactions,linux,git&perline=12" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" />
  <img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/LlamaIndex-6B46C1?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" />
  <img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white" />
</div>

## 🌱 Currently working on

- Improving casual-question retrieval and abstention in CRAG-Policy-UNESA

<hr/>
