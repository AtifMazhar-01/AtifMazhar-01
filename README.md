<h1 align="center"><img src="https://media.giphy.com/media/hvRJCLFzcasrng815P/giphy.gif" width="30" alt="Waving hand"> Hi, I'm Atif Mazhar</h1>

<p align="center">
  <img width="180" height="120" alt="Welcome to my GitHub profile" src="https://github.com/user-attachments/assets/44ec313c-4fc7-4f43-920d-752a90b1a096">
</p>

<p align="center">
  <strong>Applied AI · Machine Learning · Data Science</strong><br>
  Final-year Computer Engineering student at SPPU · Pune, India
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/atif-mazhar-560283291/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="https://atifmazhar-portfolio.space-z.ai/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://policyguide-ai.streamlit.app/"><strong>Try PolicyGuide</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/AtifMazhar-01/AgentGuard-Z"><strong>AgentGuard source</strong></a>
</p>

I build AI tools that let people check the evidence behind a result. In **PolicyGuide**, readers can trace an answer to the original insurance clause. In **AgentGuard**, an administrator can inspect the process behind a CPU spike before approving a response.

I’ve completed a data science internship and am looking for **AI and machine learning internships in Pune**.

## Featured projects

### PolicyGuide · Insurance document search and comparison

[Live demo](https://policyguide-ai.streamlit.app/) · [Source code](https://github.com/AtifMazhar-01/PolicyGuide) · [Retrieval pipeline](https://github.com/AtifMazhar-01/PolicyGuide/blob/main/src/rag_pipeline.py)

Built a retrieval-augmented generation (RAG) app that searches **238 pages across five insurance documents**. Readers can compare two policies, search the full library or upload documents for their own session.

- Combined FAISS semantic search and BM25 keyword search using Reciprocal Rank Fusion. A cross-encoder reranks passages before Gemini generates a cited explanation.
- Recovered clauses split across page boundaries. In a 10-case development check, hybrid retrieval found the target page in the top five for **10 of 10 cases**, compared with **9 of 10** for semantic search alone.

> **Try it** — Select *Easy Health* and ask “What is the waiting period for pre-existing diseases?” The first result joins the exclusion on page 24 with the duration on page 25.

### AgentGuard · AI-assisted server monitoring

[Source code](https://github.com/AtifMazhar-01/AgentGuard-Z) · *In development · Python · AWS EC2 · Isolation Forest · Streamlit*

I’m building a monitoring tool that helps an administrator move from an unusual server metric to a specific process and a proposed response.

- I collect CPU, memory, disk, network and process data from EC2. I combine Isolation Forest scores with monitoring rules to flag unusual activity.
- The dashboard shows the incident, likely cause and suggested action. An administrator approves the response before the executor runs it.

> **Demo workflow** — Start a controlled CPU stress test, identify the process behind the spike, approve stopping it and check the next readings for recovery.

## More projects

| Project | What I built |
|---|---|
| [Sales Forecasting System](https://github.com/AtifMazhar-01/sales-forecasting-system) | Trained Prophet on 24,000+ historical records to forecast daily prices. Automated the workflow with GitHub Actions and displayed forecasts in Streamlit. |
| [Potato Disease Classification](https://github.com/AtifMazhar-01/potatoes-project) | Deployed a TensorFlow image classifier on AWS EC2 using TensorFlow Serving, Docker, FastAPI and a React frontend. |
| [Vehicle Insurance](https://github.com/AtifMazhar-01/Vehicle-Insurance-Project) | Built a predictive modeling pipeline covering data preparation, feature engineering and model evaluation. |
| [Credit Card Fraud Detection](https://github.com/AtifMazhar-01/credit-card-fraud-detection) | Explored fraud detection on more than 6.3 million transactions using Python and scikit-learn. |
| [E-Commerce Analytics](https://github.com/AtifMazhar-01/ecommerce-customer-behavior-analytics) | Analyzed customer purchasing behavior using SQL, Python and Power BI. |

<details>
<summary><strong>More machine learning and MLOps repositories</strong></summary>

- **Machine learning** · [Bike rental demand](https://github.com/AtifMazhar-01/BikePrediction-Project) · [Spam email detection](https://github.com/AtifMazhar-01/Spam-Mail-Detection) · [Titanic survival prediction](https://github.com/AtifMazhar-01/Titanic-ML-Project)
- **MLOps** · [DVC and AWS S3 pipeline](https://github.com/AtifMazhar-01/MLOPS-ML-Pipeline) · [Experiment tracking with MLflow](https://github.com/AtifMazhar-01/MLOPS-MLFlow) · [Continuous integration](https://github.com/AtifMazhar-01/MLOPS-CI) · [Docker](https://github.com/AtifMazhar-01/Mlops-Docker)

</details>

## Technical toolkit

| Area | Tools and techniques |
|---|---|
| Languages | Python, SQL, C++ |
| Generative AI and retrieval | Gemini, LangChain, LlamaIndex, FAISS, BM25, cross-encoder reranking |
| Machine learning | PyTorch, TensorFlow, scikit-learn, Prophet, ONNX Runtime |
| Data and analytics | pandas, NumPy, Matplotlib, Power BI, MySQL, MongoDB |
| Applications and deployment | FastAPI, Streamlit, React, Docker, AWS EC2 and S3 |
| ML workflows | Git, GitHub Actions, MLflow, DVC |

<details>
<summary><strong>Certifications and training</strong></summary>

| Program | Provider or focus |
|---|---|
| Deep Learning Specialization | DeepLearning.AI |
| Machine Learning Foundations | University of Washington |
| Data Science Foundations | IBM and University of London |
| SQL for Data Analysis | Udemy |
| Advanced Diploma in Computer Applications | Excel, Tally and office tools |

</details>

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AtifMazhar-01/AtifMazhar-01/output/github-snake-dark.svg">
  <img alt="Animated GitHub contribution history for Atif Mazhar" src="https://raw.githubusercontent.com/AtifMazhar-01/AtifMazhar-01/output/github-snake.svg">
</picture>

## GitHub Activity

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=AtifMazhar-01&amp;theme=radical&amp;hide_border=true" alt="Atif Mazhar's GitHub activity graph">
</p>
