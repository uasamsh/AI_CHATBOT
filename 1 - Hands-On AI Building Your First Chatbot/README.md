# AI_CHATBOT — Hands-On AI: Building Your First Chatbot

This repository contains my end-to-end work from building and deploying a conversational AI chatbot using **PyTorch**, **Hugging Face Transformers**, and **Gradio**. Throughout this project, I started with a pretrained **DialoGPT** model, built an interactive web interface, fine-tuned the model on conversational data, upgraded its response quality with memory and retrieval logic, and deployed the final application online on **Hugging Face Spaces**.

## What I Built & Learned

### 1. Conversational AI & Environment Setup
* Explored how conversational language models process prompts, tokenize text, and generate responses.
* Configured a Python environment with PyTorch, Hugging Face Transformers, Datasets, and Gradio, checking for GPU (`CUDA`) availability to speed up model inference and fine-tuning.

### 2. Baseline Chatbot & Gradio Interface
* Loaded the pretrained **`microsoft/DialoGPT-medium`** model and tokenizer to create a working baseline chatbot.
* Built a browser-based chat interface with **Gradio** and customized its appearance (buttons, hover effects, colors, and layout) using custom CSS.

### 3. Fine-Tuning for Better Conversations
* Prepared and tokenized multi-turn dialogue datasets using the Hugging Face `datasets` library.
* Configured training arguments and fine-tuned DialoGPT with the Hugging Face `Trainer` so the model responds more naturally in everyday conversations.

### 4. Upgrading Chatbot Responses
* **Controlled Text Generation:** Adjusted decoding parameters (`do_sample`, `temperature`, `top_p`, `top_k`, and `repetition_penalty`) to make replies sound natural and prevent repetitive loops.
* **Conversation Memory:** Added short-term context tracking (`conversation_history`) so the chatbot remembers recent turns in a conversation.
* **Fallback Mechanism:** Added a safety check for empty or overly short responses, prompting the user to rephrase when the input is unclear.
* **Basic Retrieval-Augmented Generation (RAG):** Connected a lightweight local knowledge base so the chatbot can look up key definitions and include them in its prompt before answering.

### 5. Deploying Online with Hugging Face Spaces
* Created a public Space on **Hugging Face Spaces** using the **Gradio SDK** on free CPU hardware.
* Converted my notebook code into a clean `app.py` script, listed the required libraries in `requirements.txt`, and launched the live cloud-hosted chatbot.

## Tools & Technologies Used
* **Language:** Python
* **Model & Libraries:** `microsoft/DialoGPT-medium`, PyTorch, Hugging Face `transformers`, `datasets`, Gradio
* **Platforms:** Google Colab, VS Code, Hugging Face Spaces

## Running Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/uasamsh/AI_CHATBOT.git
   cd AI_CHATBOT
   ```
2. Install the required packages:
   ```bash
   pip install transformers[torch] gradio datasets
   ```
3. Open the notebooks inside the project folder using Jupyter Notebook, VS Code, or Google Colab.

## Author
**Uzma Ejaz** ([@uasamsh](https://github.com/uasamsh))
