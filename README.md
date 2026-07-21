# 🤖 Groq AI Chatbot

A simple AI chatbot built with **Streamlit** and **Groq API**. It provides a clean ChatGPT-like interface and maintains conversation history during the session.

## 🚀 Features

- 💬 ChatGPT-style interface
- ⚡ Fast AI responses using Groq
- 🧠 Conversation history
- 🔒 Secure API key using `.env`
- 🎨 Simple and responsive UI

---

## 📂 Project Structure

```
groq-chatbot/
│── app.py
│── .env
│── requirements.txt
│── README.md
```

---

## 🛠️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/groq-chatbot.git
cd groq-chatbot
```

### 2. Create a virtual environment (Optional)

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file in the project folder.

```env
GROQ_API_KEY=your_groq_api_key
```

You can get your API key from:

https://console.groq.com/

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will open automatically in your browser.

---

## 📦 Requirements

- Python 3.10+
- Streamlit
- Groq
- python-dotenv

---

## 📸 Preview

```
🤖 Groq AI Chatbot

You: Hello!

Bot:
Hi! How can I help you today?
```

---

## 📜 License

This project is licensed under the MIT License.

---

## ❤️ Built With

- Python
- Streamlit
- Groq API
- python-dotenv
