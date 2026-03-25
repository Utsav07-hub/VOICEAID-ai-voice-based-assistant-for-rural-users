---

# 🎙️ VoiceAid AI – Voice-Based Rural Information Assistant

🔗 **GitHub Link:** * https://github.com/Utsav07-hub/VOICEAID-ai-voice-based-assistant-for-rural-users.git*

## 📌 Overview

VoiceAid AI is an end-to-end voice-based assistant designed to provide **reliable, accessible information to rural users** through natural speech interaction.
It focuses on **government schemes, weather updates, and agricultural queries**, ensuring **accurate and hallucination-free responses**.

---

## 🚀 Key Features

* 🎤 **Speech-to-Text (STT):**
  Utilized **OpenAI Whisper** for accurate voice input recognition, even with noisy or accented speech.

* 🧠 **Intent Understanding (NLU):**
  Implemented a **rule-based Natural Language Understanding system** for fast and reliable intent detection.

* 🔊 **Text-to-Speech (TTS):**
  Integrated **pyttsx3** for real-time voice responses, enabling a fully conversational experience.

* ⚡ **Backend Architecture:**
  Built using **FastAPI** for high performance and scalability.

* 🗄️ **Knowledge Base:**
  Used **PostgreSQL** to store structured, verified data ensuring **grounded and factual responses**.

* 🤖 **LLM Integration (Fallback Layer):**
  Integrated a locally hosted **Mistral LLM via Ollama** to:

  * Provide detailed explanations
  * Handle edge cases
  * Maintain safety and correctness

* 🌐 **Frontend Interface:**
  Developed a **React-based UI** with:

  * Voice input support
  * Intent-aware query handling
  * Audio playback for responses

---

## 🏗️ System Architecture

```
User Voice Input
      ↓
Whisper (STT)
      ↓
Rule-Based NLU (Intent Detection)
      ↓
───────────────
| If Intent Found |
→ Query PostgreSQL (KB)
→ Return Verified Response
───────────────
| Else (Fallback) |
→ Mistral LLM (Ollama)
→ Generate Safe Explanation
───────────────
      ↓
pyttsx3 (TTS)
      ↓
Audio Response to User
```

---

## 🛠️ Tech Stack

| Layer    | Technology           |
| -------- | -------------------- |
| Frontend | React                |
| Backend  | FastAPI              |
| Database | PostgreSQL           |
| STT      | Whisper              |
| TTS      | pyttsx3              |
| LLM      | Mistral (via Ollama) |

---

## 🎯 Problem Solved

* Limited access to **digital services in rural areas**
* Language and literacy barriers
* Risk of **LLM hallucinations in critical domains**

✅ VoiceAid AI solves this by combining:

* Voice-first interaction
* Verified database responses
* Controlled LLM fallback

---

## 💡 Key Highlights

* 🔒 **Hallucination-aware design** (DB-first, LLM fallback)
* 🌾 Built specifically for **rural accessibility**
* ⚡ Fully **local + offline-capable components** (LLM via Ollama)
* 🧩 Modular architecture for easy scaling

---

## 📈 Future Improvements

* Multilingual support (Hindi + regional languages)
* Mobile app version
* Integration with real-time government APIs
* Improved NLU using ML models

---

## 🧑‍💻 Author

**Utsav**

---


