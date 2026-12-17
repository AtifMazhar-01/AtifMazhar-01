<img align="right" width="165" height="110" alt="Welcome to my GitHub profile" src="https://github.com/user-attachments/assets/44ec313c-4fc7-4f43-920d-752a90b1a096">

# Hi, I’m Atif Mazhar <img src="https://media.giphy.com/media/hvRJCLFzcasrng815P/giphy.gif" width="30" alt="Waving hand">

**AI Engineering &nbsp; / &nbsp; Machine Learning &nbsp; / &nbsp; Data Science**

Final-year Computer Engineering student at SPPU, Pune. I’ve completed a data science internship and am now looking for **AI and ML internships in Pune**.

<a href="https://www.linkedin.com/in/atif-mazhar-560283291/"><img alt="Connect on LinkedIn" src="https://img.shields.io/badge/LinkedIn-1D4ED8?style=for-the-badge"></a>
<a href="https://atifmazhar-portfolio.space-z.ai/"><img alt="View my portfolio" src="https://img.shields.io/badge/Portfolio-334155?style=for-the-badge"></a>
<a href="https://policyguide-ai.streamlit.app/"><img alt="Try PolicyGuide" src="https://img.shields.io/badge/Try_PolicyGuide-0F766E?style=for-the-badge&amp;logo=streamlit&amp;logoColor=white"></a>

<br clear="right">

## Featured work

<table>
<tr>
<td width="50%" valign="top">
<img alt="Live demo available" src="https://img.shields.io/badge/LIVE_DEMO-0F766E?style=flat-square">
<h3>🔎 <a href="https://github.com/AtifMazhar-01/PolicyGuide">PolicyGuide</a></h3>
<p><strong>Insurance search with page-level citations</strong></p>
<p>Compare policies and trace an answer back to the original clause across <strong>238 pages</strong> of insurance documents.</p>
<p>I combined semantic and keyword search, joined clauses across page breaks and reranked the resulting passages.</p>
<p><code>Gemini</code> <code>FAISS</code> <code>BM25</code> <code>MiniLM</code></p>
</td>
<td width="50%" valign="top">
<img alt="In development" src="https://img.shields.io/badge/IN_DEVELOPMENT-475569?style=flat-square">
<h3>🛡️ <a href="https://github.com/AtifMazhar-01/AgentGuard-Z">AgentGuard</a></h3>
<p><strong>AI-assisted server monitoring</strong></p>
<p>Trace a CPU spike to a running process, review the proposed response and decide whether to approve it.</p>
<p>I combine anomaly scores with monitoring rules on AWS EC2. The executor waits for <strong>administrator approval</strong> before acting.</p>
<p><code>Python</code> <code>Isolation Forest</code> <code>EC2</code> <code>Streamlit</code></p>
</td>
</tr>
<tr>
<td><a href="https://policyguide-ai.streamlit.app/"><strong>Open live app ↗</strong></a> &nbsp; · &nbsp; <a href="https://github.com/AtifMazhar-01/PolicyGuide">Source code</a></td>
<td><a href="https://github.com/AtifMazhar-01/AgentGuard-Z"><strong>Explore the repository ↗</strong></a></td>
</tr>
</table>

<details>
<summary><strong>Inside PolicyGuide</strong> · How I recovered a clause split across two pages</summary>

In [the live app](https://policyguide-ai.streamlit.app/), select **Easy Health** and ask *“What is the waiting period for pre-existing diseases?”*

Semantic search found the duration on page 25 but missed the start of the exclusion on page 24 in its top five results. Hybrid search recovered both pages. The [retrieval pipeline](https://github.com/AtifMazhar-01/PolicyGuide/blob/main/src/rag_pipeline.py) joined the passages and ranked the complete clause first.

On a small development set, the target page appeared in the top five for **10 of 10 cases** with hybrid search and **9 of 10** with semantic search alone. This check measures page retrieval only.

</details>

<details>
<summary><strong>Inside AgentGuard</strong> · How I test a CPU incident on EC2</summary>

1. Start a controlled CPU workload and watch the server and process metrics.
2. Review the incident flagged by the monitoring rules and Isolation Forest.
3. Check the process behind the spike and approve stopping the test workload.
4. Inspect the next readings to verify that CPU usage returns toward baseline.

</details>

## 🛠️ Technical toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,pytorch,tensorflow,sklearn,fastapi,react,docker,aws,git&amp;perline=10" alt="Python, C++, PyTorch, TensorFlow, scikit-learn, FastAPI, React, Docker, AWS and Git" width="480">
</p>

| Area | Tools and techniques |
|---|---|
| **Generative AI** | Gemini, LangChain, LlamaIndex, FAISS, BM25, cross-encoder reranking |
| **Machine learning** | Python, PyTorch, TensorFlow, scikit-learn, Prophet, ONNX Runtime |
| **Data and analytics** | SQL, pandas, NumPy, Matplotlib, Power BI, MySQL, MongoDB |
| **Applications** | C++, FastAPI, Streamlit, React |
| **Infrastructure and MLOps** | AWS EC2 and S3, Docker, Git, GitHub Actions, MLflow, DVC |

## Selected projects

| Project | Engineering focus |
|---|---|
| [Sales Forecasting](https://github.com/AtifMazhar-01/sales-forecasting-system) | Forecast daily prices from **24,000+ records** with Prophet and automate updates with GitHub Actions. |
| [Potato Disease Classification](https://github.com/AtifMazhar-01/potatoes-project) | Serve a TensorFlow classifier on AWS EC2 through Docker, FastAPI and a React interface. |
| [Credit Card Fraud Detection](https://github.com/AtifMazhar-01/credit-card-fraud-detection) | Explore fraud detection across **6.3 million transactions** with scikit-learn. |
| [Vehicle Insurance](https://github.com/AtifMazhar-01/Vehicle-Insurance-Project) | Prepare insurance data, engineer features and evaluate predictive models. |
| [E-Commerce Analytics](https://github.com/AtifMazhar-01/ecommerce-customer-behavior-analytics) | Analyze customer purchasing patterns with SQL, Python and Power BI. |

<details>
<summary><strong>More machine learning and MLOps repositories</strong></summary>

- **Machine learning** · [Bike rental demand](https://github.com/AtifMazhar-01/BikePrediction-Project) · [Spam email detection](https://github.com/AtifMazhar-01/Spam-Mail-Detection) · [Titanic survival prediction](https://github.com/AtifMazhar-01/Titanic-ML-Project)
- **MLOps** · [DVC and AWS S3 pipeline](https://github.com/AtifMazhar-01/MLOPS-ML-Pipeline) · [Experiment tracking with MLflow](https://github.com/AtifMazhar-01/MLOPS-MLFlow) · [Continuous integration](https://github.com/AtifMazhar-01/MLOPS-CI) · [Docker](https://github.com/AtifMazhar-01/Mlops-Docker)

</details>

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

## GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AtifMazhar-01/AtifMazhar-01/output/github-snake-dark.svg">
  <img alt="Animated GitHub contribution history for Atif Mazhar" src="https://raw.githubusercontent.com/AtifMazhar-01/AtifMazhar-01/output/github-snake.svg">
</picture>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=AtifMazhar-01&amp;theme=radical&amp;hide_border=true" alt="Atif Mazhar's GitHub activity graph">
</p>

---

<p align="center">
  <strong>Interested in my work?</strong> &nbsp; <a href="https://www.linkedin.com/in/atif-mazhar-560283291/">Connect on LinkedIn</a> &nbsp; · &nbsp; <a href="https://atifmazhar-portfolio.space-z.ai/">View portfolio</a>
</p>
