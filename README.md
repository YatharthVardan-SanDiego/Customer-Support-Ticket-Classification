# Customer-Support-Ticket-Classification
Here is the raw Markdown block containing your unified `README.md` file. You can copy and paste this directly into your GitHub repository.

```markdown
# Intelligent Support Ticket Routing & Resolution Engine

An end-to-end, enterprise-grade automated support pipeline that replaces manual triage with machine learning classification and fast vector-search retrieval. Built with a **Zero-Data-Exfiltration architecture**, this system operates entirely on-premises to guarantee data privacy compliance (GDPR/HIPAA) while dropping triage latency to milliseconds.

---

## 🚀 Key Performance & Business Impact

*   **83.3% Global Priority Accuracy:** Engineered a hybrid feature matrix yielding an **11.9% absolute performance uplift** over traditional keyword/logistic regression baselines.
*   **91% Critical Recall Rate:** Fine-tuned class-weight distribution maps to capture and escalate critical-priority tickets immediately, bypassing standard backlogs.
*   **90% Precision Queue Routing:** Seamlessly categorizes incoming requests into technical, billing, or account queues.
*   **< 2ms Contextual Retrieval:** Utilizes dense vector text embeddings mapped to a flat FAISS index to instantly surface the top 3 historical resolution templates for agents.
*   **Financial ROI:** Reclaims ~750 operational capacity hours per 10,000 monthly tickets, translating to **£12,500/month in direct savings** (£150,000 annualized) by eliminating manual sorting friction.

---

## 🏗️ System Architecture


```

[ Incoming Support Ticket ]
│
▼
┌───────────────────────────────────────┐
│     Phase 1: Preprocessing & PII      │ ──► RegEx scrubbing, Tokenization,
│             Cleaning Layer            │     & Stopword Removal
└───────────────────────────────────────┘
│
▼
┌───────────────────────────────────────┐
│  Phase 2: Hybrid Feature Matrix      │ ──► Horizontal Stacking (SciPy hstack) of
│     (TF-IDF Text + Metadata)          │     Bi-Gram Tokens & Encoded Meta Features
└───────────────────────────────────────┘
│
┌─────┴──────────────────────────┐
▼ (Classification)               ▼ (Resolution Search Engine)
┌───────────────────────────┐    ┌───────────────────────────┐
│     Phase 3: LightGBM /   │    │  Phase 4: Sentence-BERT   │
│    XGBoost Classifier     │    │   Vectorization Embedding │
└───────────────────────────┐    └───────────────────────────┘
│                                │
├─► Routing Queue (90%)          ▼
└─► Urgency Priority (83.3%) ┌───────────────────────────┐
│  FAISS L2 Search Index    │ ──► Top 3 Similar
│    (< 2ms Response)       │     Historical Fixes
└───────────────────────────┘

```

---

## 📦 Project Structure

```text
├── data/
│   └── customer_tickets.csv      # Masked historical support tickets
├── models/
│   ├── model_results.csv         # Consolidated baseline vs production metrics
│   └── ticket_classifier.pkl     # Serialized XGBoost/LightGBM production pipeline
├── notebooks/
│   └── intelligent_triage.ipynb  # Comprehensive data engineering & modeling notebook
├── src/
│   ├── preprocessing.py          # PII scrubbing, text normalization pipelines
│   └── search_engine.py          # FAISS vector database integration
├── README.md                     # Project documentation
└── requirements.txt              # Dependency definitions

```

---

## 🛠️ Installation & Setup

### Prerequisites

* Python 3.10+
* Local instance of Ollama (for on-premises inference and text embedding hosting)

### 1. Clone & Environment Setup

```bash
git clone [https://github.com/your-username/smart-ticket-system.git](https://github.com/your-username/smart-ticket-system.git)
cd smart-ticket-system

# Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

```

### 2. Run the Pipeline Jupyter Notebook

To see the step-by-step pipeline execution, feature engineering matrix, hyperparameter tuning steps (`GridSearchCV`), and performance diagnostics, launch the core notebook:

```bash
jupyter notebook notebooks/intelligent_triage.ipynb

```

---

## 📊 Evaluation & Diagnostics

Production classification matrices are stored inside `models/model_results.csv` and exposed via **Section 6.1** of the notebook pipeline.

### Consolidated Performance Table

To pull and inspect the metrics within the notebook environment, look for the following automated script execution in **Section 6.1**:

```python
# Print statements used to output results table
print(final_results_df[['model','target','weighted_f1', 'macro_f1','accuracy']].to_string(index=False))

```

| Model Architecture | Target Profile | Target Accuracy | Weighted F1-Score |
| --- | --- | --- | --- |
| **XGBoost Optimized (Proxy)** | **Priority (Urgency)** | **83.3%** | **0.834** |
| Logistic Regression Baseline | Priority (Urgency) | 71.4% | 0.711 |
| **XGBoost Optimized (Proxy)** | **Queue (Routing)** | **90.2%** | **0.901** |

### Critical Safeguard Metric

By shifting loss focus to highly granular class weights during training, the production model scores an isolated **91% Recall on Critical-Tier escalations**, guaranteeing that major infrastructure blockages or priority SLA accounts bypass standard queues automatically.

---

## 🔒 Security & Compliance Strategy

* **Zero Data Exfiltration:** Unlike pipeline solutions that delegate routing steps to external cloud APIs, this system utilizes open-weights models running completely local via containerized infrastructure.
* **PII Anonymization:** Ingestion text passes through a specialized regex translation pipeline, wiping raw phone variants, account numbers, and email signatures prior to feature matrix tokenization.

---

## 👥 Contributors

* **Yatharth Vardan**
* **Paul Ittoopunny**
* **Chandresh Kaushik** 


