#  VibeCode AI

VibeCode AI is a modern AI-powered web application that explains code in different styles (vibes) like a Teacher, Senior Developer, or Funny Buddy.

Paste your code and get instant explanations tailored to your preferred personality.

---

##  Features

-  **AI Code Explanation**
  - Uses Groq API (LLaMA 3.1 model)
  - Explains any code snippet instantly

-  **Personality Modes**
  -  Teacher → Beginner-friendly step-by-step explanation
  -  Senior Dev → Advanced, optimized, real-world explanation
  -  Funny Buddy → Fun, meme-style explanation

-  **Chat Interface**
  - Chat-style UI (user + AI messages)
  - Scrollable chat window
  - Real-time responses

-  **Modern UI**
  - Built with Tailwind CSS
  - Dark theme interface
  - Responsive design

-  **Loading Indicator**
  - Shows “AI is thinking...” animation

---

##  Tech Stack

-  React (Vite)
-  Tailwind CSS
-  Groq API (LLaMA 3.1)
-  JavaScript (ES6)

---

##  Project Structure

src/
│
├── App.jsx
├── main.jsx
└── index.css   


---

##  How It Works

1. User pastes code in textarea
2. Selects a personality (Teacher / Senior Dev / Funny Buddy)
3. Clicks "Send"
4. App sends request to Groq API
5. AI explains code based on selected personality
6. Response appears in chat UI

---

##  Environment Setup

Create a `.env` file in the root folder:
VITE_API_KEY=your_groq_api_key


---

## Run Locally

```bash
npm install
npm run dev