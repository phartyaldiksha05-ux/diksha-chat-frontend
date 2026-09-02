🤖 Diksha — AI-Powered Multilingual College Chatbot

A multilingual AI-powered college chatbot designed to help students access GBPIET-related information through a simple conversational interface.

<div align="center">






</div>

🚀 Live Demo

🌐 Frontend:
https://diksha-chat-frontend-gray.vercel.app

🔧 Backend Repository:
https://github.com/phartyaldiksha05-ux/college-chatbot-backend

📌 Overview

Diksha is an AI-powered multilingual college chatbot developed to help students quickly access information about GB Pant Institute of Engineering and Technology (GBPIET), Pauri Garhwal.

Students can interact with the chatbot using natural language and ask questions related to:

Admissions

Courses

Hostels

Placements

Contact information

College facilities

Academic information

Other GBPIET-related queries

The frontend provides the conversational interface and communicates with a separate backend API responsible for AI processing, knowledge retrieval, and response generation.

🎯 Problem Statement

Students often need to search through multiple sources to find important college-related information.

Information may be distributed across:

College websites

Notices

PDFs

Administrative departments

Different web pages

Finding accurate information quickly can therefore become difficult.

Diksha aims to provide a single conversational interface where students can ask questions naturally and receive relevant information quickly.

✨ Features

💬 Conversational Chat Interface

Students can interact with the chatbot using a simple chat interface.

🌐 Multilingual Support

The frontend supports multiple languages:

🇬🇧 English

🇮🇳 Hindi

🏔️ Garhwali

🏔️ Kumauni

Users can select their preferred language while interacting with the chatbot.

⚡ Quick Access Buttons

The interface provides quick-access buttons for commonly requested information, including:

Admissions

Hostels

Courses

Placements

Contact Information

New Admissions

🎓 Interactive Course Information

The frontend includes interactive course information with expandable sections for:

Undergraduate programs

Postgraduate programs

Course intake information

Course duration

🛏️ Interactive Hostel Information

The frontend provides hostel-related information, including:

Boys' hostels

Girls' hostels

Hostel capacity

First-year hostel information

🔊 Text-to-Speech Support

The frontend supports voice output functionality through integration with the backend Text-to-Speech API.

Users can listen to chatbot responses where voice functionality is available.

🔗 Automatic Link Detection

URLs included in chatbot responses are automatically detected and displayed as clickable links.

📱 Responsive User Interface

The interface is designed to provide a usable experience across different screen sizes.

🏗️ System Architecture

The project follows a separate frontend and backend architecture.

                    ┌───────────────────┐
                    │       User        │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │   React Frontend  │
                    │                   │
                    │  • Chat Interface │
                    │  • Language       │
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

🔄 How the Frontend Works

User Opens Chatbot
        │
        ▼
Selects Language
        │
        ▼
Types a Question
        │
        ▼
React Updates UI State
        │
        ▼
POST Request Sent to Backend
        │
        ▼
Backend Processes Question
        │
        ▼
AI / RAG Response Returned
        │
        ▼
React Displays Response
        │
        ├── Clickable Links
        │
        └── Optional Voice Output

🧩 Frontend Responsibilities

The frontend is responsible for:

Displaying the chatbot interface

Managing user input

Managing chat messages

Language selection

Sending API requests to the backend

Displaying chatbot responses

Showing quick-action buttons

Displaying course information

Displaying hostel information

Handling Text-to-Speech interactions

Rendering URLs as clickable links

Managing loading states

Providing a user-friendly experience

AI processing and knowledge retrieval are handled by the separate backend service.

📁 Project Structure

diksha-chat-frontend/
│
├── public/
│   ├── favicon.ico
│   ├── index.html
│   └── other public assets
│
├── src/
│   │
│   ├── assets/
│   │   ├── logo.png
│   │   └── image.png
│   │
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
│
├── .gitignore
├── package.json
├── package-lock.json
└── README.md

Note: The current frontend implementation keeps the main chatbot UI and several UI components inside App.js. Further modularization into separate reusable components is planned.

🛠️ Tech Stack

Layer

Technology

Frontend Framework

React

Language

JavaScript

Styling

CSS

API Communication

Fetch API

UI State

React Hooks

Voice Support

Backend Text-to-Speech API

Backend Integration

FastAPI REST API

Deployment

Vercel

⚛️ React Features Used

The application uses React features including:

useState

useEffect

useRef

These are used for:

Managing chatbot messages

User input

Language selection

Loading states

Audio playback

Chat scrolling

UI interactions

🌐 Backend Integration

The frontend communicates with the deployed chatbot backend through REST APIs.

The current backend API URL is:

https://phartyaldiksha-college-multilingual-chatbot.hf.space

The backend handles:

AI response generation

Knowledge retrieval

RAG processing

Conversation processing

Language handling

Text-to-Speech generation

📡 API Communication

💬 Chat Request

The frontend sends user questions to the backend.

Example request:

{
  "question": "What is the admission process?",
  "language": "en"
}

Example response:

{
  "answer": "The admission process is...",
  "language": "en",
  "session_id": "session-id"
}

🔊 Text-to-Speech Request

The frontend can send chatbot text to the backend for audio generation.

Example request:

{
  "text": "Welcome to GBPIET",
  "lang": "en"
}

The returned audio can then be played in the browser.

⚙️ Local Setup

1. Clone the Repository

git clone https://github.com/phartyaldiksha05-ux/diksha-chat-frontend.git

2. Navigate to the Project Directory

cd diksha-chat-frontend

3. Install Dependencies

npm install

▶️ Running the Application

Start the development server:

npm start

The application will typically run at:

http://localhost:3000

Open the URL in your browser.

🏗️ Production Build

To create a production build:

npm run build

This creates an optimized production build inside the:

build/

directory.

🧪 Available Scripts

Start Development Server

npm start

Run Tests

npm test

Create Production Build

npm run build

🌍 Deployment

The frontend is deployed separately from the backend.

Frontend

The React application is deployed on Vercel.

🌐 Live Application:

https://diksha-chat-frontend-gray.vercel.app

Backend

The backend is maintained and deployed separately.

Backend Repository:

https://github.com/phartyaldiksha05-ux/college-chatbot-backend

The frontend communicates with the backend through REST APIs.

🔐 Environment Configuration

The current application uses a configured backend URL.

For improved deployment flexibility, a future improvement is to move the backend URL into an environment variable.

Example:

REACT_APP_API_URL=https://your-backend-url

Then the application can use:

const BACKEND_URL = process.env.REACT_APP_API_URL;

This allows different backend URLs for:

Local development

Testing

Production

🧠 User Experience Features

The frontend focuses on making the chatbot easy to use.

Key UX features include:

Friendly chatbot greeting

Time-based welcome messages

Multilingual interface

Quick-access questions

Interactive course information

Interactive hostel information

Loading states

Scroll management

Clickable links

Voice interaction

Responsive interface

🎓 Project Context

Diksha was developed as an academic project focused on improving access to college-related information.

The project was designed around real student use cases where users may need information related to:

Admissions

Courses

Hostels

Placements

Fees

Contact information

College facilities

The chatbot provides a conversational alternative to manually searching through multiple college information sources.

👥 Team Project

This project was developed collaboratively.

Team Members

Diksha Phartyal

Anjali Gusain

Suraj Singh Bisht

Priyanshu Dhyani

Project Supervisor

Mr. Kunwar Deep Narayan

👩‍💻 My Contributions

I contributed across the frontend and backend development of the project.

My contributions included:

Frontend chatbot interface development

Frontend-backend API integration

Chatbot UI implementation

Multilingual interaction support

Knowledge base preparation and management

Backend API development

Retrieval pipeline implementation

AI and LLM integration

Embeddings and vector search integration

Testing chatbot responses

Identifying response failures

Improving response quality

Deployment and system integration

This was a collaborative team project, and multiple team members contributed to its development.

📈 Current Development Status

🟢 Functional and Deployed

The project is actively being improved.

Current areas of focus include:

Improving chatbot response quality

Improving retrieval accuracy

Understanding real user queries

Identifying gaps in the knowledge base

Improving multilingual interaction

Improving error handling

Improving user experience

Refactoring and modularizing the frontend

Improving testing and evaluation

🔧 Current Technical Improvements

🧩 Component Modularization

The current frontend implementation contains a significant amount of UI logic in App.js.

Future refactoring will focus on separating components such as:

components/
├── DikshaAvatar.js
├── CourseDropdown.js
├── HostelDropdown.js
├── ChatMessage.js
├── QuickButtons.js
└── LanguageSelector.js

This will improve:

Code readability

Reusability

Maintainability

Testing

🌐 Environment-Based Configuration

The backend URL can be moved to environment variables.

This will make it easier to manage:

Development environments

Production environments

Backend URL changes

♿ Accessibility Improvements

Future work may include:

Improved keyboard navigation

Better ARIA labels

Improved screen reader support

Better color contrast testing

🗺️ Future Improvements

Planned improvements include:

More modular React components

Improved error handling

Environment-based API configuration

Better loading and error states

Improved accessibility

Additional frontend tests

User feedback collection

Chat usage analytics

Improved mobile experience

Streaming chatbot responses

Improved conversation management

🔐 Security

The frontend should never contain:

API keys

Database credentials

Private tokens

Backend secrets

Sensitive values should be stored securely on the backend or in environment variables.

Files containing secrets should not be committed to GitHub.

Example:

.env
.env.local

These files should remain excluded through .gitignore.

🔗 Related Repositories

Backend Repository

🤖 College Chatbot Backend

https://github.com/phartyaldiksha05-ux/college-chatbot-backend

The backend repository contains the backend implementation and deployment configuration for the chatbot system.

📬 Contact

Diksha Phartyal

GitHub:
https://github.com/phartyaldiksha05-ux

LinkedIn:
https://www.linkedin.com/in/diksha-phartyal-818357354/

⭐ Project Status

🟢 Active Development

The project is functional and deployed, with ongoing improvements focused on response quality, multilingual support, frontend architecture, and user experience.
