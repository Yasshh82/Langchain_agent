# AI Agent using LangChain + Gemini + OpenWeatherMap

An intelligent AI agent built using <img src="https://img.shields.io/badge/LangChain-Agent-blue" /> and <img src="https://img.shields.io/badge/Gemini-AI-orange" /> that can:

- Search the web
- Fetch live weather information
- Use tool calling with LangChain Agents
- Execute reasoning workflows dynamically

This project runs locally in VS Code using a Python virtual environment and Jupyter Notebook.

---

# Features

- Gemini-powered AI Agent
- Tool Calling using LangChain
- Live Weather API Integration
- Web Search using DDGS
- Modular Tool Architecture
- Environment Variable Support using `.env`
- Jupyter Notebook based workflow

---

# Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core Programming Language |
| LangChain | Agent Framework |
| Gemini API | LLM for reasoning & tool calling |
| OpenWeatherMap API | Live weather data |
| DDGS | Web search functionality |
| Jupyter Notebook | Development environment |
| VS Code | Local IDE |

---

# Project Structure

```plaintext
project/
│
├── ai_agent.ipynb
├── requirements.txt
├── .env
├── .gitignore
├── README.md
└── venv/
```

---

# APIs Used

## Gemini API

Used for:
- reasoning
- tool calling
- intelligent responses

Get API key from:

https://aistudio.google.com/app/apikey

---

## OpenWeatherMap API

Used for fetching live weather information.

Endpoint used:

```python
https://api.openweathermap.org/data/2.5/weather?q={city name}&appid={API key}
```

Get API key from:

https://openweathermap.org/api

---

# Installation Guide

## 1. Clone Repository

```bash
git clone <your-repository-url>
cd <project-folder>
```

---

## 2. Create Virtual Environment

### Windows

```bash
python -m venv venv
```

Activate virtual environment:

```bash
.\venv\Scripts\Activate.ps1
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Requirements.txt

```txt
langchain==0.2.16
langchain-core==0.2.38
langchain-community==0.2.16
langchain-google-genai==1.0.10
google-generativeai
ddgs
requests
python-dotenv
jupyter
ipykernel
```

---

# Environment Variables

Create a `.env` file in root directory.

```env
GOOGLE_API_KEY=your_gemini_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
```

---

# Running the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```plaintext
ai_agent.ipynb
```

Run all cells sequentially.

---

# Example Query

```python
response = agent_executor.invoke({
    "input": "Find the capital of Madhya Pradesh and tell me its weather"
})

print(response)
```

---

# Example Output

```plaintext
Entering new AgentExecutor chain...

Invoking: get_weather_data with {'city': 'Bhopal'}

{
  'city': 'Bhopal',
  'temperature_celsius': 33.13,
  'humidity': 15,
  'weather': 'overcast clouds',
  'wind_speed': 3.09
}
```

---

# Tools Implemented

## Web Search Tool

Uses DDGS search engine for fetching recent information from the web.

---

## Weather Tool

Fetches:
- Temperature
- Humidity
- Weather Conditions
- Wind Speed

using OpenWeatherMap API.

---

# Future Improvements

- Add memory support
- Multi-tool orchestration
- Streamlit UI
- Voice assistant integration
- RAG pipeline integration
- Multi-agent workflows
- Chat history persistence

---

# Important Notes

- Gemini 2.x / 3.x models may face tool-calling compatibility issues.
- Always use pinned dependency versions for stability.

---

# Author

### Yash Gupta
[Email](yash8740gupta@gmail.com) | [LinkedIn](https://www.linkedin.com/in/yash-gupta82/)
