# 🗣️ BhashaAI – Multilingual RAG Over Code-Mixed Indian Queries

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Generative_AI-8A2BE2?style=for-the-badge](https://img.shields.io/badge/Generative_AI-8A2BE2?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/NLP-FF6F00?style=for-the-badge](https://img.shields.io/badge/NLP-FF6F00?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/RAG-0A9396?style=for-the-badge](https://img.shields.io/badge/RAG-0A9396?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge\&logo=qdrant\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)" /> \</p>

---

## 1. Problem Statement

India has a diverse linguistic environment where people frequently communicate using regional languages, English and a mixture of both.

Traditional search and information retrieval systems often struggle to understand:

- Code-mixed queries combining multiple languages.
- Regional languages written using English characters (transliteration).
- Inconsistent spelling and informal expressions.
- Different Roman spellings of the same regional-language word.

For example, users may ask the same question in different ways:

| Language / Style  | Example                                        |
| ----------------- | ---------------------------------------------- |
| English           | What is the minimum attendance required?       |
| Hindi             | न्यूनतम उपस्थिति कितनी होनी चाहिए?             |
| Hinglish          | Minimum attendance kitni honi chahiye?         |
| Marathi           | किमान उपस्थिती किती असावी?                     |
| Romanised Marathi | Minimum attendance kiti pahije?                |
| Code-Mixed        | Attendance minimum kiti percent required aahe? |

Existing retrieval systems may fail to identify these queries as having the same meaning, resulting in irrelevant search results or incorrect answers.

**The objective is to develop a multilingual retrieval system that understands real-world Indian-language queries, including code-mixed and transliterated text, and retrieves relevant information accurately.**

---

## 2. Solution

BhashaAI is a multilingual Retrieval-Augmented Generation (RAG) application that enables users to ask questions in English, Hindi, Marathi and Hinglish while retrieving information from English or Hindi knowledge bases.

The system combines multilingual NLP, query normalisation, semantic search, vector databases and Large Language Models to generate context-aware responses.

### Core Workflow

1. **Document Ingestion:** Upload PDFs and other supported documents to create a knowledge base.
2. **Text Processing:** Extract document content and divide it into meaningful chunks.
3. **Language Detection:** Identify the language and script of incoming queries.
4. **Query Normalisation:** Handle spelling variations and transliterated expressions.
5. **Multilingual Retrieval:** Retrieve relevant documents using multilingual retrieval techniques.
6. **Context Processing:** Pass relevant document passages to the LLM.
7. **Answer Generation:** Generate responses based on retrieved information.
8. **Source Attribution:** Display references to the original documents and relevant passages.

### Three Retrieval Strategies

The project will implement and compare three approaches:

**A. Translation-Based Retrieval**

- Translate regional-language queries into the document corpus language.
- Use IndicTrans2 or a suitable translation model.
- Retrieve relevant documents using the translated query.

**B. Multilingual Embedding-Based Retrieval**

- Convert queries into multilingual semantic embeddings.
- Perform similarity search using Qdrant.
- Retrieve relevant information without mandatory query translation.

**C. Multilingual Corpus Indexing**

- Translate the document corpus into selected Indian languages.
- Generate multilingual document embeddings.
- Index and retrieve relevant translated document representations.

---

## 3. Dataset

The project will use publicly available multilingual datasets along with a custom code-mixed query dataset.

| Dataset                   | Purpose                                        |
| ------------------------- | ---------------------------------------------- |
| IndicCorp v2              | Indian-language text resources                 |
| IndicQA                   | Indian-language question-answering evaluation  |
| FLORES-200                | Multilingual translation evaluation            |
| Custom Code-Mixed Dataset | Real Marathi-English and Hindi-English queries |

### Custom Dataset Development

A custom dataset will be collected from consenting participants to capture real-world language usage.

It will include:

- Marathi-English code-mixed queries.
- Hindi-English code-mixed queries.
- Romanised Marathi and Hindi.
- Different transliteration and spelling variations.
- English queries for baseline comparison.

Each query will be associated with its intended meaning and relevant document passages.

The dataset will be manually reviewed and annotated to support reliable retrieval evaluation.

---

## 4. Technology Stack

| Category             | Technologies              |
| -------------------- | ------------------------- |
| Programming Language | Python                    |
| NLP Processing       | IndicNLP                  |
| Translation          | IndicTrans2               |
| Embedding Models     | LaBSE, multilingual-e5    |
| Vector Database      | Qdrant                    |
| RAG Framework        | LangChain / LlamaIndex    |
| LLM                  | Hosted or open-weight LLM |
| Backend              | FastAPI                   |
| Frontend             | React / Streamlit         |
| Document Processing  | PyMuPDF                   |
| Data Processing      | Pandas, NumPy             |
| Evaluation           | RAGAS, scikit-learn       |
| Visualisation        | Matplotlib, Plotly        |
| Version Control      | Git, GitHub               |
| Deployment           | Docker                    |

---

**Project ID:** MP-03.5
**Department:** Artificial Intelligence and Data Science
**Institution:** Sanjivani University
**Academic Year:** 2026–27
