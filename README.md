# LangChain Document Loader – Text File Processing

## 📌 Project Overview

This project demonstrates how to load and extract text from text files using **LangChain Document Loaders**.

LangChain provides document loaders to read data from different file formats and convert it into documents that can be used in LLM applications.

## 🎯 Objectives

- Understand LangChain Document Loaders.
- Load text files using `TextLoader`.
- Extract text content from documents.
- Understand document objects and metadata.

## 🛠️ Technologies Used

- Python
- LangChain
- LangChain Community
- Google Colab

## 📦 Installation

Install the required package:

```bash
pip install langchain-community
```

## 💻 Implementation

### Step 1: Import TextLoader

```python
from langchain_community.document_loaders import TextLoader
```

### Step 2: Load the Text File

```python
loader = TextLoader(
    "/content/langchain.txt",
    encoding="utf-8"
)

documents = loader.load()
```

### Step 3: Display Document Content

```python
print(documents[0].page_content)
```

### Step 4: Display Metadata

```python
print(documents[0].metadata)
```

## ⚙️ How It Works

1. Import the TextLoader from LangChain Community.
2. Provide the text file path.
3. Load the file using `loader.load()`.
4. Extract the text using `page_content`.
5. Access file information using `metadata`.

## 📂 Project Structure

```text
LangChain-Document-Loader/
│
├── LangChain_Document_Loader.ipynb
├── langchain.txt
└── README.md
```

## 🚀 Applications

- Document processing
- AI chatbots
- Retrieval-Augmented Generation (RAG)
- Question Answering Systems
- Knowledge Base Applications

## 📚 Learning Outcomes

- Understanding LangChain Document Loaders.
- Loading text documents.
- Extracting document content.
- Understanding page content and metadata.

GitHub: [nidigallusandeep-arch](https://github.com/nidigallusandeep-arch)

⭐ If you find this project useful, consider giving it a star!
