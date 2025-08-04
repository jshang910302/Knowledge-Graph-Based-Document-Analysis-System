# Chinese Document Processing & Knowledge Graph Modeling Pipeline

This repository contains a four-step Jupyter notebook pipeline for ingesting, translating, extracting knowledge, and modeling Chinese historical documents.

---

## 🚀 Project Overview

We build an end-to-end system that:

1. **Scrapes** Chinese articles from target sources and **classifies** them by topic/era.
2. **Translates** text into English and **extracts** (subject, predicate, object) triples via OpenAI.
3. **Trains** an NLP model (e.g. BiLSTM+CRF) on the extracted triples for entity/relation tasks.
4. **Constructs** and **embeds** a Knowledge Graph for downstream retrieval or link prediction.

---

## 📂 Repository Structure

```
/notebooks/
  ├── Code1_文章爬取及文章分類.ipynb       # Web‐scraping & basic text classification
  ├── Code2_文章翻譯及三元組提取.ipynb   # Translation & triple extraction with OpenAI
  ├── Code3_Model1.ipynb                # Model 1: NER / relation classification
  └── Code4_Model2.ipynb                # Model 2: KG embedding & retrieval
/requirements.txt                       # Python dependencies
README.md                               # This file
```

---

## 🔧 Pipeline Deliverables

### 1. Data Collection & Classification

* **HTTP scraping** using `requests` & `BeautifulSoup`
* **Chinese tokenization** and stop-word removal with `jieba`
* **Feature extraction** and **topic/era classification** via `scikit-learn`

### 2. Translation & Triple Extraction

* **OpenAI Python SDK** calls for high-quality English translation
* **Prompt engineering** to extract (subject, predicate, object) triples
* **Pandas** pipelines to clean and store structured triples

### 3. Model 1: NLP on Triples

* **Embedding** generation with `spaCy` or `TensorFlow/Keras`
* **BiLSTM + CRF** architecture for named-entity and relation labeling
* **Evaluation** using precision, recall, and F1 metrics

### 4. Model 2: Knowledge Graph Modeling

* **Graph construction** with `NetworkX`
* **KG embeddings** or **link prediction** using `PyTorch` or `DGL`
* **Visualization** of entity clusters and relationship patterns

---

## ⚙️ Setup & Usage

1. **Clone the repo**

   ```bash
   git clone https://github.com/your-username/chinese-doc-pipeline.git
   cd chinese-doc-pipeline
   ```
2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```
3. **Launch JupyterLab**

   ```bash
   jupyter lab
   ```
4. **Run notebooks in order**

   * `Code1_文章爬取及文章分類.ipynb`
   * `Code2_文章翻譯及三元組提取.ipynb`
   * `Code3_Model1.ipynb`
   * `Code4_Model2.ipynb`

---

## 🤝 Contributing

1. Fork this repository
2. Create a branch (`git checkout -b feature/xyz`)
3. Commit your changes (`git commit -m 'Add xyz'`)
4. Push to branch (`git push origin feature/xyz`)
5. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
