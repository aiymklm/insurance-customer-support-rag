# AI-Powered Insurance Customer Support Chatbot Using RAG

## Project Overview

This project presents an AI-powered insurance customer support 
chatbot based on Retrieval-Augmented Generation (RAG).

The chatbot answers customer questions using information 
retrieved from insurance documents.

## Objectives

- Provide accurate answers based on insurance documents.
- Reduce hallucinations in generated responses.
- Identify and reject unsupported questions.
- Compare different retrieval and generation approaches.

## Technologies Used

- Python
- Kaggle
- Natural Language Processing (NLP)
- TF-IDF
- Sentence-BERT
- FAISS
- Hugging Face Transformers
- FLAN-T5
- Qwen2.5-1.5B-Instruct
- Pandas, NumPy and Matplotlib
- HTML and CSS

## Dataset

The knowledge base contains three publicly available 
insurance documents covering:

- Auto Insurance
- Health Insurance
- Travel Insurance

The documents contain 19 pages and approximately 8,736 words.

The system was evaluated using an initial set of 18 questions 
and an extended dataset of 60 questions.

## System Architecture

1. PDF document extraction
2. Text preprocessing and chunking
3. Text embedding and indexing
4. Relevant information retrieval
5. Context construction
6. Answer generation
7. Response evaluation

## Experimental Results

| Metric | FLAN-T5-base RAG | Optimized Qwen RAG |
|---|---:|---:|
| ROUGE-1 | 0.3202 | 0.4282 |
| ROUGE-2 | 0.1751 | 0.2419 |
| ROUGE-L | 0.3013 | 0.3642 |
| Detected rejection rate | 46.67% | 86.67% |
| Average response time (answerable questions) | 0.46 s | 2.64 s |

The optimized Qwen RAG model achieved higher ROUGE scores 
and better rejection of unsupported questions, although 
it required more generation time.

## Chatbot Interface

The project includes a chatbot interface for demonstrating 
insurance question answering and retrieved sources.

## How to Run

1. Open the project notebook in Kaggle.
2. Enable GPU acceleration and Internet access.
3. Run the notebook cells in order.
4. Test the chatbot using insurance-related questions.

## Limitations

- Limited number of source documents.
- Generated answers may contain inaccuracies.
- AI-assisted correctness assessments require human verification.
- The chatbot is an academic prototype.

## Declaration of AI Tool Usage

OpenAI ChatGPT was used as an assistance tool during 
project development, code preparation, evaluation dataset 
preparation, preliminary correctness assessment and 
interpretation of experimental results.

## Author

**Aiym Kalmaganbet**

NLP Final Project
