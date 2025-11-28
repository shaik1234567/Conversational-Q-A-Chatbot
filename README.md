# 🤖 Conversational Q&A Chatbot

A sophisticated Streamlit-based conversational chatbot powered by **LangChain** and **OpenAI's GPT API**. This application maintains conversation history and provides intelligent, context-aware responses with a comedic personality.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## 📖 Overview

This chatbot application leverages modern AI technologies to create an engaging conversational experience. It uses OpenAI's language models through LangChain's framework to maintain context across multiple messages and provide coherent, entertaining responses.

**Tech Stack:**
- **Frontend:** Streamlit (Python web framework)
- **LLM Orchestration:** LangChain
- **AI Model:** OpenAI GPT API
- **Language:** Python 3.8+

---

## ✨ Features

- **Conversational Memory:** Maintains full conversation history within a session
- **Context Awareness:** Understands context from previous messages
- **Comedian Personality:** AI assistant responds with humor and wit
- **Real-time Responses:** Instant replies powered by OpenAI
- **Session Management:** Streamlit session state for persistent conversations
- **Message Threading:** Proper message formatting (Human, System, AI)
- **User-Friendly Interface:** Clean and intuitive UI

---

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8 or higher**
- **pip** (Python package manager)
- **Git** (for version control)

**Required Accounts:**
- OpenAI account with API access and valid billing method

---

## 🚀 Installation

### Step 1: Clone or Download the Repository

```bash
# Clone the repository
git clone https://github.com/shaik1234567/Conversational-Q-A-Chatbot.git
cd Conversational-Q-A-Chatbot
```

### Step 2: Create a Virtual Environment (Optional but Recommended)

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

This will install:
- `langchain` - LLM framework
- `langchain-core` - Core LangChain utilities
- `langchain-openai` - OpenAI integration
- `openai` - OpenAI Python client
- `streamlit` - Web framework
- `python-dotenv` - Environment variable management
- `huggingface_hub` - Hugging Face integration

---

## ⚙️ Configuration

### Step 1: Get OpenAI API Key

1. Visit [OpenAI API Keys](https://platform.openai.com/api-keys)
2. Sign in to your OpenAI account
3. Click **"Create new secret key"**
4. Copy the generated API key
5. **Keep this key secure** - never share it publicly

### Step 2: Setup Environment Variables

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Open `.env` file and add your API key:
   ```env
   OPENAI_API_KEY=sk-proj-your-actual-api-key-here
   ```

3. Save the file

⚠️ **Important:** The `.env` file is in `.gitignore` to prevent accidental commits of sensitive data.

---

## 💻 Usage

### Running the Application

```bash
streamlit run app.py
```

The application will start and display:
```
Local URL: http://localhost:8501
Network URL: http://172.x.x.x:8501
```

### Using the Chatbot

1. **Open your browser** to the local URL (usually `http://localhost:8501`)
2. **Type your question** or message in the input field
3. **Click "Ask the question"** button
4. **View the AI response** below

### Example Interactions

```
User: Tell me a joke about programming
AI: Why do programmers prefer dark mode? Because light attracts bugs! 🐛

User: What's the capital of France?
AI: Paris, of course! Home of the Eiffel Tower and amazing croissants - though I 
    wouldn't recommend debugging code there, the view is too distracting! 😄
```

---

## 📁 Project Structure

```
Conversational-Q-A-Chatbot/
│
├── app.py                 # Main Streamlit application
├── requirements.txt       # Python dependencies
├── .env.example          # Example environment configuration
├── .gitignore            # Git ignore rules (includes .env)
├── README.md             # This file
│
└── .git/                 # Git repository data
```

### File Descriptions

| File | Purpose |
|------|---------|
| `app.py` | Main application with Streamlit UI and LangChain integration |
| `requirements.txt` | List of all Python package dependencies |
| `.env.example` | Template for environment variables |
| `.gitignore` | Prevents sensitive files from being committed |
| `README.md` | Comprehensive documentation |

---

## 🔧 How It Works

### Architecture

```
┌─────────────────┐
│   Streamlit UI  │  (Text input, buttons, display)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   app.py        │  (Application logic)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   LangChain     │  (Message formatting, chain management)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   OpenAI API    │  (GPT model processing)
└─────────────────┘
```

### Message Flow

1. **User Input:** User types a message and clicks the button
2. **Message Creation:** Message is wrapped as `HumanMessage`
3. **Session History:** Message is added to conversation history
4. **AI Processing:** LangChain sends all messages to OpenAI
5. **Response Generation:** OpenAI returns an AI response
6. **Message Storage:** AI response is stored as `AIMessage`
7. **Display:** Response is shown to the user

### Key Components

- **SystemMessage:** Sets AI personality ("You are a comedian AI assistant")
- **HumanMessage:** Stores user questions
- **AIMessage:** Stores AI responses
- **ChatOpenAI:** LLM model with configurable temperature (0.5 = balanced)

---

## 🐛 Troubleshooting

### Issue: `ModuleNotFoundError: No module named 'langchain_openai'`

**Solution:**
```bash
pip install langchain-openai --upgrade
```

### Issue: `OpenAIError: The api_key client option must be set`

**Solution:**
1. Ensure `.env` file exists in project root
2. Check that `OPENAI_API_KEY` is properly set
3. Verify the API key is valid and active

### Issue: `RateLimitError: insufficient_quota`

**Solution:**
1. Visit https://platform.openai.com/account/billing/overview
2. Check your API usage and credit balance
3. Add a payment method if needed
4. Wait a few minutes for billing to activate

### Issue: Port `8501` is already in use

**Solution:**
```bash
# Run on a different port
streamlit run app.py --server.port 8502
```

### Issue: .env file is not being loaded

**Solution:**
1. Ensure the file is named `.env` (not `.env.txt`)
2. Restart the Streamlit application
3. Check file is in the project root directory

---

## 📊 Configuration Options

### Adjust AI Behavior

Edit `app.py` to modify:

```python
# Temperature: 0.0 (deterministic) to 1.0 (creative)
chat = ChatOpenAI(temperature=0.5)

# System message: Define AI personality
SystemMessage(content="You are a comedian AI assistant")
```

### Customize UI

Modify in `app.py`:
```python
st.set_page_config(page_title="Your Custom Title")
st.header("Your Custom Header")
```

---

## 🔒 Security Best Practices

- **Never commit `.env` file** - It's in `.gitignore` for a reason
- **Don't share your API key** - It has full API access
- **Rotate keys regularly** - Delete old keys from OpenAI dashboard
- **Monitor API usage** - Check billing page for unusual activity
- **Use environment variables** - Never hardcode secrets in code

---

## 📝 License

This project is open source. Feel free to modify and distribute as needed.

---

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements!

---

## 📞 Support

For issues or questions:
1. Check the **Troubleshooting** section above
2. Visit [OpenAI API Documentation](https://platform.openai.com/docs)
3. Check [LangChain Documentation](https://python.langchain.com/)
4. Review [Streamlit Documentation](https://docs.streamlit.io/)

---

**Last Updated:** November 28, 2025  
**Repository:** https://github.com/shaik1234567/Conversational-Q-A-Chatbot
