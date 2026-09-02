# 🤖 Diksha — AI-Powered Multilingual College Chatbot

> A multilingual AI-powered college chatbot designed to help students access GBPIET-related information through a simple conversational interface.

<div align="center">

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![AI Chatbot](https://img.shields.io/badge/AI-Multilingual%20Chatbot-purple?style=for-the-badge)

</div>

---

## 🚀 Live Demo

🌐 **Frontend:**  
https://diksha-chat-frontend-gray.vercel.app

🔧 **Backend Repository:**  
https://github.com/phartyaldiksha05-ux/college-chatbot-backend

---

# 📌 Overview

**Diksha** is an AI-powered multilingual college chatbot developed to help students quickly access information about **GB Pant Institute of Engineering and Technology (GBPIET), Pauri Garhwal**.

Students can interact with the chatbot using natural language and ask questions related to:

- Admissions
- Courses
- Hostels
- Placements
- Contact information
- College facilities
- Academic information
- Other GBPIET-related queries

The frontend provides the conversational interface and communicates with a separate backend API responsible for AI processing, knowledge retrieval, and response generation.

---

# 🎯 Problem Statement

Students often need to search through multiple sources to find important college-related information.

Information may be distributed across:

- College websites
- Notices
- PDFs
- Administrative departments
- Different web pages

Finding accurate information quickly can therefore become difficult.

**Diksha aims to provide a single conversational interface where students can ask questions naturally and receive relevant information quickly.**

---

# ✨ Features

### 💬 Conversational Chat Interface

Students can interact with the chatbot using a simple chat interface.

---

### 🌐 Multilingual Support

The frontend supports multiple languages:

- 🇬🇧 English
- 🇮🇳 Hindi
- 🏔️ Garhwali
- 🏔️ Kumauni

Users can select their preferred language while interacting with the chatbot.

---

### ⚡ Quick Access Buttons

The interface provides quick-access buttons for commonly requested information, including:

- Admissions
- Hostels
- Courses
- Placements
- Contact Information
- New Admissions

---

### 🎓 College Information Interface

The chatbot is designed to help students access information related to:

- Academic programs
- Admissions
- Hostel facilities
- Placements
- Contact information
- College-related FAQs

---

### 🏫 Interactive Course Information

The frontend includes interactive course information with expandable sections for:

- Undergraduate programs
- Postgraduate programs
- Course intake information
- Course duration

---

### 🛏️ Interactive Hostel Information

The frontend provides hostel-related information, including:

- Boys' hostels
- Girls' hostels
- Hostel capacity
- First-year hostel information

---

### 🔊 Text-to-Speech Support

The frontend supports voice output functionality through integration with the backend Text-to-Speech API.

Users can listen to chatbot responses where voice functionality is available.

---

### 🔗 Automatic Link Detection

URLs included in chatbot responses are automatically detected and displayed as clickable links.

---

### 📱 Responsive User Interface

The interface is designed to provide a usable experience across different screen sizes.

---

# 🏗️ System Architecture

The project follows a separate frontend and backend architecture.

```text
                    ┌───────────────────┐
                    │       User        │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │   React Frontend  │
                    │                   │
                    │  • Chat Interface │
                    │  • Language चयन  │
                    │  • Quick Actions  │
                    │  • Voice Controls │
                    └─────────┬─────────┘
                              │
                         API Request
                              │
                              ▼
                    ┌───────────────────┐
                    │   FastAPI Backend │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │  RAG / AI System  │
                    │                   │
                    │ • Knowledge Base  │
                    │ • Retrieval       │
                    │ • Vector Search   │
                    │ • LLM Processing  │
                    └─────────┬─────────┘
                              │
                         API Response
                              │
                              ▼
                    ┌───────────────────┐
                    │   React Frontend  │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │       User        │
                    └───────────────────┘
