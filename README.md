# Evidence-based-Network-Intrusion-Investigation
The objective of this work is to build an evidence based network intrusion detection system with investigation using an agent harness model: 
  A lightweight LLM agent (Qwen3-4B via Ollama, CPU) that investigates one network flow from the NetsLab-5GORAN-IDD dataset. It calls four tools (an XGBoost detector, traffic inspection against a benign reference, a TreeSHAP explanation, and BM25 retrieval over a cited security knowledge collection), then writes a structured assessment in which every claim cites evidence IDs. The harness records a JSON trace and validates it.

### Folder structure : 
  - data/
    - preprocessed/ # contains preprocessed dataset
    - raw/ # raw dataset from Kaggle (Higher-layer network flows)
    - security_knowledge/ # collection of research papers or authoritative security guidance.
  - out/
      - agent/
        - inputs # store inputs passed to the llm agent
      - agent_runs/ # stores agent run trace
      - emissions/ # trace RAM, CPU usage
      - model/ # store model artifacts
      - prediction/
        - explanations/ # store the TreeSHAP illustrations
        - figures/ # store model evaluated confusion matrix
  - src/
    - notebooks/ # contains notebooks required to build and run the tools and the agent

### Requirements

Install necessary python libraries : pandas, numpy, seaborn, matplotlib-pyplot, scikit-learn, xgboost, codecarbon, jupyter. Download Ollama for local hosted lightweight llm models.
```
ollama pull qwen3:4b          # Apache-2.0, ~2.5 GB, Q4_K_M
```

### Dataset Preparation

Download datatset and put `Network_Dataset.csv` in `data/raw/`

### Workflow

Run the notebooks in `src/notebooks/` in order:
```
python -m jupyter nbconvert --to notebook --execute --inplace src/notebooks/01_dataset_preprocessing.ipynb   # generates processed data for further processing   
python -m jupyter nbconvert --to notebook --execute --inplace src/notebooks/02_model_processing.ipynb # predicts class and class scores , stores model artifacts
python -m jupyter nbconvert --to notebook --execute --inplace src/notebooks/03_security_knowledge_base.ipynb # define collection of security guidance knowledge
python -m jupyter nbconvert --to notebook --execute --inplace src/notebooks/04_agent_development.ipynb # define agent tools and schemas for llm input
python -m jupyter nbconvert --to notebook --execute --inplace src/notebooks/05_agent_harness.ipynb # define agent harness and investigate network flows # FIX : Invalid response from llm model
```
