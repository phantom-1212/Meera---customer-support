# 🎙️ Customer Support Voice Agent

An **AI-powered voice agent** that automates customer support using **Deepgram (STT + TTS)**, **Twilio (telephony)**, **OpenAI (NLP + reasoning)**, and **SQLite (persistent storage)**.  
It can handle **complaint booking, tracking, escalation, reporting, sentiment analysis**, and supports **bilingual conversations (English + Hindi)**.

---

## 🚀 Features
- 📞 Voice-based customer support with real-time telephony  
- 📝 Complaint booking, tracking, escalation, and reporting  
- 🗂️ Persistent storage with **SQLite** (customers, complaints, interactions, metrics)  
- 😊 Sentiment analysis on customer messages  
- 🌐 Multi-language support (English & Hindi)  
- 📊 Export complaints to CSV reports   

---

## 🏗️ Architecture

1. **Incoming Call** → Managed via **Twilio**  
2. **STT (Speech-to-Text)** → Deepgram converts voice to text  
3. **NLP & Reasoning** → OpenAI model for intent recognition, entity extraction, and sentiment analysis  
4. **Function Calls** → Complaint operations mapped to SQLite backend  
5. **Database** → Stores customers, complaints, interactions, and metrics  
6. **TTS (Text-to-Speech)** → Deepgram converts text response to natural voice  
7. **Customer** → Hears automated response over call  

---

## 📊 Flowchart

```mermaid
flowchart TB
    A[Incoming Call via Twilio] --> B[Speech to Text - Deepgram]
    B --> C[NLP and Agent Logic - OpenAI]
    C --> D[Function Calls - Complaint Handling]
    D --> E[SQLite Database]
    E --> F[Text to Speech - Deepgram]
    F --> G[Customer Hears Response via Twilio]
```

## 🏗️ Project Structure

```mermaid
flowchart TD
    A[Voice-Agent] --> B[main.py]
    A --> C[complaints_db.py]
    A--> D[config.json]
    A --> F[reports/]
    F --> F1[CSV Reports]
    A --> H[.env]
```

---

## ⚙️ Tech Stack

- **Deepgram** → Speech-to-Text (STT) + Text-to-Speech (TTS)  
- **Twilio** → Telephony & WebSocket integration  
- **OpenAI (GPT-4o-mini)** → Natural language understanding + function calling  
- **SQLite** → Persistent storage of complaints, customers, interactions, metrics  
- **TextBlob** → Sentiment analysis    
- **Ngrok** → Expose local server to the internet for Twilio webhook  

---











