

# 🚀 LangChain Server with FastAPI & LangServe

This project demonstrates how to build a simple **AI API server** using **FastAPI**, **LangChain**, and **LangServe**.  
It exposes OpenAI-powered endpoints to generate essays and poems dynamically.

---

## 📌 Features

- FastAPI backend  
- LangChain integration  
- LangServe API routes  
- OpenAI LLM support  
- Essay generator API  
- Poem generator API  
- Auto Swagger docs  

---

## 🧰 Tech Stack

- Python  
- FastAPI  
- LangChain  
- LangServe  
- OpenAI  
- Uvicorn  

---

## ▶ Run the Server

```bash
python app.py
```


## 🌐 API Documentation

Open Swagger UI:

```
http://localhost:8000/docs
```

---

## 🔗 Available Endpoints

### ✅ Base OpenAI Route
```
POST /openai/invoke
```

---

### ✅ Essay Generator
```
POST /essay/invoke
```

Request Body:
```json
{
  "input": {
    "topic": "Artificial Intelligence"
  }
}
```

---

### ✅ Poem Generator
```
POST /poem/invoke
```

Request Body:
```json
{
  "input": {
    "topic": "Nature"
  }
}
```

---

## 🧠 How It Works

1. FastAPI creates the backend.  
2. LangChain builds prompt pipelines.  
3. LangServe exposes them as APIs.  
4. User sends a topic.  
5. OpenAI generates content.  
6. API returns response.  

---

## 🚀 Use Cases

- AI Content Generator  
- Essay Writing Tool  
- Poem Generator  
- LangChain API Backend  
- Learning LangServe  

---

**Md Atik Hasan**  
AI & Software Developer  
