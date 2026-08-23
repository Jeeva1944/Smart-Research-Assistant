# Smart Research Assistant

A smart NLP-based application designed to help users understand lengthy technical articles through **text summarization and question answering**.

## About the Project

The Smart Research Assistant uses Transformer-based language models to process technical articles and provide concise summaries and relevant answers to user questions.

The project explores and compares **FLAN-T5 Large** and **TinyLlama** for summarization and question-answering tasks.

## Key Features

* Summarizes lengthy technical articles into concise content.
* Answers questions based on the provided article.
* Uses Transformer-based language models for text generation.
* Compares the performance of FLAN-T5 Large and TinyLlama.
* Provides a Streamlit-based application for interaction.

## Models Used

* **FLAN-T5 Large** – Used for text summarization and instruction-based generation.
* **TinyLlama 1.1B** – Used for summarization and question-answering tasks.

## Technologies Used

* Python
* Pandas
* PyTorch
* Hugging Face Transformers
* FLAN-T5
* TinyLlama
* Streamlit
* Hugging Face Spaces
* Docker

## Workflow

```text
Technical Article
       ↓
Data Processing
       ↓
Transformer Model
       ↓
Summarization / Question Answering
       ↓
Generated Response
       ↓
Streamlit Application
```

## Results

The project demonstrates the use of Transformer-based language models for understanding and generating information from technical articles. FLAN-T5 showed limitations with longer inputs, while TinyLlama provided useful results for the tested summarization and question-answering tasks.

## Future Improvements

* Implement Retrieval-Augmented Generation (RAG).
* Improve handling of long documents.
* Enhance answer accuracy through better prompting.
* Support larger document collections.

## Conclusion

This project demonstrates how **NLP and Large Language Models** can be used to build a practical research assistant that simplifies lengthy technical content and provides useful information through summarization and question answering.
