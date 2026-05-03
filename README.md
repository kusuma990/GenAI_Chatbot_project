# GenAI_Chatbot_project
# 💼 AI Career Advisor Chatbot (Gemini + Streamlit)

## 🚀 Project Overview

This project is a **GenAI-powered Career Advisor Chatbot** built using **Google Gemini API** and **Streamlit**.

It helps users:

* Get career guidance
* Understand skill requirements
* Explore learning paths
* Receive structured, intelligent responses

The chatbot supports **real-time interaction** with a clean and modern UI.

---

## 🎯 Features

* 🤖 AI-powered responses using Gemini
* 💬 Chat-style interface (like ChatGPT)
* 🔄 Multi-turn conversation (chat history)
* ⚡ Fast and interactive UI with Streamlit
* 🔐 Secure API key handling using environment variables
* 🧩 Modular code structure (separation of concerns)

---

## 🛠️ Tech Stack

* **Frontend/UI**: Streamlit
* **Backend**: Python
* **LLM API**: Google Gemini
* **Environment Management**: python-dotenv

---

## 📁 Project Structure

```
GenAI_Chatbot_Project/
│
├── app.py                  # Streamlit UI
├── requirements.txt        # Dependencies
├── .env                    # API key (not pushed to GitHub)
│
└── backend/
    ├── __init__.py
    └── gemini_api.py       # Gemini API integration
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```
git clone https://github.com/kusuma990/GenAI_Chatbot_project.git
cd your-repo-name
```

---

### 2️⃣ Create Virtual Environment (Recommended)

```
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # Mac/Linux
```

---

### 3️⃣ Install Dependencies

```
pip install -r requirements.txt
```

---

### 4️⃣ Setup Environment Variables

Create a `.env` file in root folder:

```
GEMINI_API_KEY=your_api_key_here
```

👉 Get API key from: https://aistudio.google.com/

---

### 5️⃣ Run the Application

```
streamlit run app.py
```

---

## 🌐 Application Output

* Opens in browser at:
  `http://localhost:8501`

* You can:

  * Ask career-related questions
  * Get structured AI responses
  * Continue conversation

---

## 🧠 How It Works

1. User enters a query
2. Streamlit sends input to backend
3. Gemini API processes the request
4. AI generates response
5. Response is displayed in chat UI

---

## 🔒 Security Note

* `.env` file is **not uploaded to GitHub**
* API keys are stored securely using environment variables

---

## ❗ Common Issues & Fixes

### 🔹 ModuleNotFoundError

✔ Ensure folder structure is correct
✔ Add `__init__.py` inside backend

---

### 🔹 API Not Working

✔ Check API key
✔ Ensure `.env` file is loaded

---

### 🔹 App Not Loading

✔ Check logs
✔ Reinstall dependencies

---

## 🚀 Future Improvements

* Add memory with context awareness
* Integrate RAG (document-based chatbot)
* Deploy on AWS EC2
* Add user authentication
* Improve UI/UX

---

## 📌 Use Cases

* Career guidance chatbot
* Student learning assistant
* Skill recommendation system
* Interview preparation assistant

---

## 👩‍💻 Author

**Kusuma Kumari Bodduluri**

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share!

---
