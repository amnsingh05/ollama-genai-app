# 🦙 LangChain Demo with Llama 3 & Streamlit

A simple Generative AI web application built using **LangChain**, **Ollama**, and **Streamlit**. This project enables users to ask questions in natural language and receive AI-generated responses powered by a locally running **Llama 3** model.

---

## 🚀 Features

- 🤖 Local Llama 3 inference using Ollama
- 🔗 Prompt engineering with LangChain
- 💬 Interactive Streamlit user interface
- 📄 Structured prompts using `ChatPromptTemplate`
- 🔄 Response parsing with `StrOutputParser`
- 📊 LangSmith tracing for debugging and monitoring

---

## 📸 Application Preview

### 🏠 Home Screen

<p align="center">
  <img src="Screenshots/main.png" alt="Home Screen" width="900">
</p>

### 🤖 AI Response

<p align="center">
  <img src="Screenshots/main2.png" alt="AI Response" width="900">
</p>

---

## 🛠️ Tech Stack

- Python
- LangChain
- Ollama
- Llama 3
- Streamlit
- LangSmith
- Python-dotenv

---

## 📁 Project Structure

```text
OLLAMA-GENAI-APP/
│
├── Screenshots/
│   ├── main.png
│   └── main2.png
│
├── app.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/amnsingh05/Ollama-genai-app.git
cd Ollama-genai-app
```

### 2. Create a virtual environment (Optional)

```bash
python -m venv venv
```

### Activate the environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🦙 Install Ollama

Download and install Ollama from:

https://ollama.com

Pull the required model:

```bash
ollama pull llama3
```

You can also use other supported models such as:

- llama3.2
- gemma2
- mistral
- qwen2.5

Just update the model name inside `app.py`.

---

## 🔐 Environment Variables

Create a `.env` file in the project root.

```env
LANGCHAIN_API_KEY=YOUR_LANGSMITH_API_KEY
LANGCHAIN_PROJECT=YOUR_PROJECT_NAME
```

---

## ▶️ Run the Application

Start the Ollama server:

```bash
ollama serve
```

Launch the Streamlit application:

```bash
streamlit run app.py
```

Open your browser:

```
http://localhost:8501
```

---

## 💡 How It Works

1. User enters a question in the Streamlit interface.
2. LangChain formats the prompt using `ChatPromptTemplate`.
3. The prompt is sent to the locally running Llama 3 model through Ollama.
4. The AI-generated response is parsed and displayed in the Streamlit application.

---

## ⚠️ Note

This application runs **locally** because it relies on **Ollama**.

It cannot be deployed directly to **Streamlit Community Cloud** unless the local Ollama model is replaced with a cloud-hosted LLM (such as OpenAI, Google Gemini, or Groq).

---

## 📚 Learning Objectives

This project demonstrates:

- LangChain Prompt Templates
- LLM Integration
- Prompt Chaining
- Output Parsing
- Streamlit Application Development
- Local LLM Inference using Ollama
- LangSmith Integration

---

## 👨‍💻 Author

**Aman Singh**

- GitHub: https://github.com/amnsingh05
- LinkedIn: https://www.linkedin.com/in/amnsingh0

---

## ⭐ Support

If you found this project helpful, consider giving it a **⭐ Star** on GitHub.