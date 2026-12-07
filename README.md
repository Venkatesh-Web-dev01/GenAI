# 💬 Generative AI Chatbot

A conversational AI web application built with **Streamlit**, **LangChain**, and **Groq**, powered by the `openai/gpt-oss-120b` model.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=black)
![Groq](https://img.shields.io/badge/Groq-Fast%20Inference-orange)

A conversational AI web application built with **Streamlit**, **LangChain**, and **Groq**, powered by the `openai/gpt-oss-120b` model.


## Features

- **Interactive Chat UI:** Clean, centered web interface built with Streamlit (`st.chat_message` and `st.chat_input`).
- **Session-Based Memory:** Maintains conversation context across messages using `st.session_state`.
- **Fast Inference:** Uses `langchain-groq` with `openai/gpt-oss-120b` (`temperature=0.0`) for consistent, low-latency responses.

- 
## Project Structure

- `chatbot.py` – Main Streamlit application containing UI setup, session history management, and Groq LLM integration.
- `requirements.txt` – Python dependencies required to run the application.


## Prerequisites

- Python 3.8 or higher
- A [Groq API Key](https://console.groq.com/)


## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Venkatesh-Web-dev01/GenAI.git](https://github.com/Venkatesh-Web-dev01/GenAI.git)
   cd GenAI
   
   file list shown for GenAI,
   the actual code inside chatbot.py isn't displayed on this screen—only a high-level summary of what chatbot.py does.
the application handles these main functional areas (which correspond to UI setup, state management, and model calls in a Streamlit + LangChain + Groq app):

>Chat UI & Input Rendering: Setting up the centered chat interface using Streamlit features mentioned in the README (st.chat_message and st.chat_input).

>Session History / State Management: Maintaining conversation context across messages using st.session_state.

>Session History / State Management: Maintaining conversation context across messages using st.session_state.



   the GenAI repository, the project uses Python (version 3.8+).
How Python is used in the project:

>Web UI & Chat Interface: Built with Streamlit (st.chat_message and st.chat_input).

>Session State Management: Uses st.session_state to retain conversation context across turns.

>LLM & Inference Integration: Uses LangChain (langchain-groq) with the openai/gpt-oss-120b model (temperature=0.0) via Groq.

>Project Files: The README.md lists chatbot.py (main Streamlit app) and requirements.txt (Python dependencies).


ADVANTAGES:


Interactive Web Interface: Uses Streamlit (st.chat_message and st.chat_input) to provide a clean, centered chat UI without needing to build a custom frontend.

Conversation Context / Memory: Tracks chat history across turns using st.session_state so follow-up messages keep context.

Low-Latency, Consistent Responses: Integrates langchain-groq with openai/gpt-oss-120b at temperature=0.0 for fast inference and deterministic, consistent answers.

Lightweight & Easy to Set Up: Keeps the project structure simple (chatbot.py and requirements.txt), requires Python 3.8+, and only needs a Groq API Key to get started.
