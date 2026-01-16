# Agentic AI Projects

A collection of AI-powered web applications built with Flask, LangChain, and CrewAI. Each project demonstrates different use cases of agentic AI systems.

## 📁 Projects

### 1. **CustomerBot** 🤖
An intelligent customer care assistant for mobile applications. Provides empathetic, step-by-step guidance to help users resolve issues.

**Features:**
- Conversational memory with session management
- Polite and empathetic responses
- Step-by-step problem-solving guidance

### 2. **Decision Chatbot** 🎯
A decision-making assistant that helps users evaluate important decisions through structured questioning and analysis.

**Features:**
- Generates 6 targeted follow-up questions
- Real-time web search integration (Tavily)
- Comprehensive decision analysis with scoring
- Risk assessment and expert suggestions

### 3. **GymAI** 💪
A personalized fitness coach that creates custom workout, diet, and lifestyle plans based on user input.

**Features:**
- Multi-agent system (Intake, Workout, Diet, Lifestyle agents)
- Personalized fitness goal collection
- Comprehensive plan generation

### 4. **News Bot** 📰
An automated newsroom that researches and writes news articles on any given topic.

**Features:**
- Multi-agent workflow (Researcher, Writer, Editor)
- Fact-checking and research capabilities
- Professional journalism-style articles

## 🚀 Prerequisites

- **Python 3.8+** (recommended: Python 3.10+)
- **pip** (Python package manager)
- **Virtual environment** (recommended)

## 📦 Installation

### 1. Clone or navigate to the project directory

```bash
cd Agentic-AI-Projects
```

### 2. Create a virtual environment (recommended)

```bash
# Windows
python -m venv .venv
.venv\Scripts\Activate.ps1

# Linux/Mac
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies for each project

Each project has its own `requirements.txt`. Install dependencies for the project you want to run:

```bash
# CustomerBot
cd customerbot
pip install -r requirements.txt

# Decision Chatbot
cd decision_chatbot
pip install -r requirements.txt

# GymAI
cd gymai
pip install -r requirements.txt

# News Bot
cd news_bot
pip install -r requirements.txt
```

### 4. Install all dependencies at once (optional)

```bash
pip install flask python-dotenv langchain langchain-google-genai langchain-community langchain-tavily crewai
```

## 🔑 Environment Variables

Create a `.env` file in each project directory (or in the root `Agentic-AI-Projects` directory) with the following variables:

### Required for all projects:
```env
GOOGLE_API_KEY=your_google_api_key_here
```

### Required for Decision Chatbot:
```env
TAVILY_API_KEY=your_tavily_api_key_here
```

### Getting API Keys:

1. **Google API Key** (for Gemini):
   - Visit: https://makersuite.google.com/app/apikey
   - Create a new API key
   - Copy and add to `.env`

2. **Tavily API Key** (for Decision Chatbot):
   - Visit: https://tavily.com/
   - Sign up and get your API key
   - Copy and add to `.env`

## 🏃 Running the Projects

### CustomerBot

```bash
cd customerbot
python app.py
```

Access at: `http://localhost:5000`

### Decision Chatbot

```bash
cd decision_chatbot
python app.py
```

Access at: `http://localhost:5000`

### GymAI

```bash
cd gymai
python app.py
```

Access at: `http://localhost:5000`

### News Bot

```bash
cd news_bot
python app.py
```

Access at: `http://localhost:5000`

## 📋 Project Dependencies

### CustomerBot
- `flask` - Web framework
- `python-dotenv` - Environment variable management
- `langchain` - LLM framework
- `langchain-google-genai` - Google Gemini integration

### Decision Chatbot
- `flask` - Web framework
- `python-dotenv` - Environment variable management
- `langchain` - LLM framework
- `langchain-community` - Additional LangChain tools
- `langchain-google-genai` - Google Gemini integration
- `langchain-tavily` - Tavily search integration

### GymAI
- `flask` - Web framework
- `crewai` - Multi-agent framework
- `python-dotenv` - Environment variable management

### News Bot
- `flask` - Web framework
- `python-dotenv` - Environment variable management
- `crewai` - Multi-agent framework
- `langchain-google-genai` - Google Gemini integration

## 🛠️ Troubleshooting

### Import Errors

If you encounter import errors:
1. Ensure your virtual environment is activated
2. Verify all dependencies are installed: `pip list`
3. Reinstall dependencies: `pip install -r requirements.txt --force-reinstall`

### API Key Errors

If you get API key errors:
1. Check that your `.env` file exists in the project directory
2. Verify the variable names match exactly (case-sensitive)
3. Ensure there are no extra spaces or quotes around the API key
4. Restart the Flask server after adding/changing `.env`

### Port Already in Use

If port 5000 is already in use:
- Change the port in `app.py`: `app.run(debug=True, port=5001)`

### Windows File Locking Issues

If you encounter `WinError 32` during installation:
1. Close any running Python processes
2. Close Cursor/VS Code Python terminals
3. Run: `taskkill /F /IM python.exe`
4. Retry installation

## 📝 Notes

- All projects run in **debug mode** by default (not suitable for production)
- Each project uses Flask's development server
- For production, use a proper WSGI server like Gunicorn or uWSGI
- The Decision Chatbot may show warnings from `langchain_tavily` - these are harmless and can be suppressed

## 🤝 Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.

## 📄 License

This project is open source and available for educational purposes.

---

**Happy Coding! 🚀**

