# Conversational Q&A Chatbot

A Streamlit-based conversational chatbot powered by LangChain and OpenAI.

## Setup Instructions

1. **Get an OpenAI API Key**
   - Visit https://platform.openai.com/api-keys
   - Create a new API key
   - Copy the key

2. **Configure the .env file**
   - Open `.env` file in this directory
   - Replace `your_openai_api_key_here` with your actual API key
   - Example:
     ```
     OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxxxxxxxxxx
     ```

3. **Install dependencies** (already done)
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the app**
   ```bash
   streamlit run app.py
   ```

5. **Access the chatbot**
   - Open your browser to: http://localhost:8501
   - Start chatting with the AI assistant!

## Features

- Conversational Q&A with memory
- Maintains chat history within a session
- AI responds as a comedian assistant
- Built with LangChain and OpenAI

## Files

- `app.py` - Main Streamlit application
- `requirements.txt` - Python dependencies
- `.env` - Your API configuration (keep this private!)
