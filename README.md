# Diksha — AI-Powered Multilingual College Chatbot

An AI-powered multilingual college chatbot designed to help students access institute-related information through a conversational interface.

The chatbot helps students find information related to admissions, fees, hostels, courses, placements, contact details, and other frequently asked questions.

---

## 📌 Problem Statement

Students often need to search through multiple sources to find important college-related information. Information may be scattered across websites, notices, documents, and administrative departments.

This can make it difficult for students to quickly find accurate answers to common questions.

Diksha aims to provide a single conversational interface where students can ask questions naturally and receive relevant information quickly.

---

## 🎯 Project Goal

The goal of the project is to improve access to college information by providing an AI-powered chatbot that can:

- Answer common college-related questions
- Support multilingual interaction
- Provide quick access to frequently requested information
- Reduce the effort required to search across multiple information sources
- Offer an accessible conversational interface for students

---

## ✨ Features

- 💬 Conversational chatbot interface
- 🌐 Multilingual interaction support
- 🎓 College-related information assistance
- 🏫 Admissions information
- 💰 Fees-related queries
- 🛏️ Hostel information
- 📚 Courses and academic information
- 💼 Placement-related information
- 📞 Contact information
- ⚡ Quick-access category buttons
- 🤖 AI-powered response generation
- 🔊 Voice interaction support where available
- 📱 Responsive user interface

---

## 🛠️ Tech Stack

### Frontend

- React
- JavaScript
- HTML
- CSS

### Backend

The frontend communicates with a separate backend API responsible for chatbot processing and AI-based responses.

Backend Repository:

👉 [College Chatbot Backend](https://github.com/phartyaldiksha05-ux/college-chatbot-backend)

---

## 🏗️ Project Architecture

The project follows a separate frontend and backend architecture.

```text
User
  │
  ▼
React Frontend
  │
  │ API Request
  ▼
Backend API
  │
  ▼
Knowledge Retrieval / AI Processing
  │
  ▼
Chatbot Response
  │
  ▼
React Frontend
  │
  ▼
User

The frontend is responsible for:
User interaction
Displaying chat messages
Managing the chatbot interface
Handling user input
Sending requests to the backend
Displaying chatbot responses

diksha-chat-frontend/
│
├── public/
│
├── src/
│   ├── components/
│   ├── assets/
│   ├── App.js
│   ├── App.css
│   └── index.js
│
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
Getting Started
Prerequisites

Make sure you have the following installed:

Node.js
npm

Check your installation:

node -v
npm -v
Installation

**Clone the repository:
**
git clone https://github.com/phartyaldiksha05-ux/diksha-chat-frontend.git

Navigate to the project directory:

cd diksha-chat-frontend

Install dependencies:

npm install
▶️ Running the Application

Start the development server:

npm start

The application will typically run at:

http://localhost:3000
🔗 Backend Configuration

This frontend communicates with a separate backend API.

For local development, configure the backend API URL using environment variables where applicable.

Example:

REACT_APP_API_URL=http://localhost:8000

Then access it in the application using:

process.env.REACT_APP_API_URL

The backend implementation and deployment configuration are maintained in a separate repository.

## 🤝 Team Project

Diksha was developed as a collaborative academic project.

The project was built by a team, and I took a leading role in the overall development and implementation.

### My Role

I contributed to both the frontend and the complete backend development of the chatbot, along with leading and coordinating the project implementation.

My contributions included:

- Leading the overall project development and implementation
- Frontend development and user interface integration
- Complete backend development
- Designing and implementing the chatbot API
- AI and LLM integration
- Knowledge base preparation and management
- Implementing the retrieval pipeline
- Working with embeddings and vector search
- Integrating chatbot response generation
- API integration between frontend and backend
- Testing chatbot responses and identifying failures
- Improving response quality and retrieval
- Deployment and integration support
- Coordinating the project development process

> This was a collaborative team project. While multiple team members contributed to the project, my role included leading the implementation and working across both the frontend and the complete backend of the system.

👥 Team
Diksha Phartyal
Anjali Gusain
Suraj Singh Bisht
Priyanshu Dhyani
🎓 Project Context

The chatbot was developed for the institute to provide students with easier access to college-related information.

The project is designed around real student use cases, where users can interact with the chatbot to find relevant information through natural language queries.

🔄 **Current Development and Improvement**

The project is continuously being evaluated and improved.

Current areas of focus include:

Improving response quality
Understanding real user queries and usage patterns
Identifying gaps in the knowledge base
Improving retrieval and response accuracy
Improving multilingual interaction
Improving the user experience
Refactoring and modularizing the frontend code
Improving documentation and project transparency
🧠 **Lessons and Development Process**

Building the chatbot highlighted the importance of:

Understanding user requirements before implementation
Testing AI responses instead of assuming they are correct
Validating chatbot answers against the intended knowledge source
Designing for real users rather than only demonstrations
Continuously improving the system based on actual usage

The project is being further documented to make the development process, technical decisions, challenges, and improvements more transparent.

🗺️ **Future Improvements**

Planned improvements include:

Better analysis of real user queries
Improved knowledge retrieval
Better handling of ambiguous questions
Improved multilingual support
User feedback collection
Analytics for understanding chatbot usage
Improved response evaluation
Modular frontend architecture
Better error handling
Improved accessibility and user experience
📌 **Development Philosophy**

This project is not treated as a finished academic submission.

The goal is to continue improving it based on:

Real user needs
Actual chatbot usage
Observed failures
User feedback
Continuous testing and iteration

Future development will focus on understanding the problem and requirements before introducing new features.

🔐 **Security**

Sensitive credentials and API keys should not be committed to the repository.

Environment variables should be stored locally using files such as:

.env

The .env file should remain excluded from version control through .gitignore.

📚 **Related Repository**
Backend Repository

🔗 https://github.com/phartyaldiksha05-ux/college-chatbot-backend

The backend repository contains the chatbot API and AI-related processing logic.

📬 **Contact**

Diksha Phartyal

GitHub:
https://github.com/phartyaldiksha05-ux

LinkedIn:
https://www.linkedin.com/in/diksha-phartyal-818357354/

⭐** Project Status**

🟢 Active Development

The chatbot is being continuously improved based on development learnings and real-world usage.



