# Hands-On AI: Building Your First Chatbot

This folder contains my completed hands-on exercise notebooks and step-by-step study notes from the **Hands-On AI: Building Your First Chatbot** course on LinkedIn Learning.

## Topics Covered in These Exercises

1. **Conversational AI & Environment Setup**
   - Learned how conversational language models process prompts, tokenize text, and generate replies.
   - Set up a Python environment with PyTorch, Hugging Face Transformers, Datasets, and Gradio, checking for GPU (`CUDA`) availability.

2. **Baseline Chatbot & Gradio Interface**
   - Loaded the pretrained `microsoft/DialoGPT-medium` model and tokenizer to run a baseline chatbot.
   - Built an interactive web interface using Gradio and customized its buttons, colors, and layout with custom CSS.

3. **Fine-Tuning for Better Conversations**
   - Prepared and tokenized multi-turn dialogue datasets using the Hugging Face `datasets` library.
   - Configured training parameters and fine-tuned DialoGPT using the Hugging Face `Trainer`.

4. **Upgrading Chatbot Responses**
   - **Controlled Text Generation:** Practiced adjusting decoding parameters (`do_sample`, `temperature`, `top_p`, `top_k`, and `repetition_penalty`) to improve reply quality and avoid repetition.
   - **Conversation Memory:** Implemented short-term context tracking (`conversation_history`) to maintain multi-turn context.
   - **Fallback Handling:** Added input validation for empty or overly short messages.
   - **Basic Retrieval-Augmented Generation (RAG):** Connected a lightweight local knowledge base to provide relevant definitions in prompts.

5. **Deploying Online with Hugging Face Spaces**
   - Configured a Hugging Face Space using the Gradio SDK, formatted `requirements.txt`, converted notebook code into `app.py`, and documented the cloud deployment workflow.

## Tools & Libraries Practiced

- **Language:** Python
- **Model & Libraries:** `microsoft/DialoGPT-medium`, PyTorch, Hugging Face `transformers`, `datasets`, Gradio
- **Platforms:** Google Colab, VS Code, Hugging Face Spaces

## Author

Uzma Ejaz ([@uasamsh](https://github.com/uasamsh))
