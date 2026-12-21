<div align="center">

# Arin Patel

**B.Tech CSE (AI & ML) student building full-stack and AI-powered applications**

Parul University, Vadodara &nbsp;·&nbsp; Class of 2029

<a href="#about-me">About</a> &nbsp;·&nbsp;
<a href="#technical-skills">Skills</a> &nbsp;·&nbsp;
<a href="#featured-projects">Projects</a> &nbsp;·&nbsp;
<a href="#coding-profiles-and-dsa-progress">DSA</a> &nbsp;·&nbsp;
<a href="#github-statistics">Stats</a> &nbsp;·&nbsp;
<a href="#contact-and-social-links">Contact</a>

</div>

---

## About Me

I'm a Computer Science Engineering (AI & ML) undergraduate at Parul University. I build web applications end to end: a JavaScript or React frontend, a Node.js and Express backend, and a database or an AI API behind it. I also practise data structures and algorithms in Java to keep my fundamentals sharp.

My recent projects include an app that uses the Gemini API to evaluate project ideas, a MongoDB-backed notes application, and a real-time WebSocket chat. I'm early in my career and still learning machine learning and generative AI, with the goal of growing into a software engineer who can ship practical AI-powered products.

---

## Technical Skills

| Category | Hands-on experience | Currently learning |
| :--- | :--- | :--- |
| **Programming Languages** | `Java` `JavaScript (ES6+)` `Python` `HTML5` `CSS3` | Advanced Java, Python for AI/ML |
| **Frontend Development** | `React` `React Router` `Tailwind CSS` `DaisyUI` `Vite` `Axios` | – |
| **Backend Development** | `Node.js` `Express.js` `REST APIs` `WebSockets (ws)` | – |
| **AI & Machine Learning** | `Gemini API` (server-side integration, structured JSON output) | Machine learning fundamentals, generative AI and LLM applications |
| **Databases** | `MongoDB` `Mongoose` `Upstash Redis` (rate limiting) | – |
| **Developer Tools** | `Git` `GitHub` `VS Code` `Vitest` `Supertest` | – |

---

## Featured Projects

### 1. Project Mentor AI

*AI-powered project feasibility and mentoring platform*

<a href="https://github.com/Aarin18/ProjectMentorAI"><img src="https://img.shields.io/badge/GitHub-View%20repository-6d5bd0?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="Project Mentor AI repository"/></a>

**The problem.** Choosing a final-year project that is realistic for your skills, team size, budget and timeline is hard, and weak ideas are often discovered too late. Project Mentor AI takes a student's profile and returns structured guidance before they commit.

**What it does.** A student submits their skills, interests, experience, career goal, team size, budget and timeline. The app produces project ideas with feasibility scoring, a detailed analysis (risks, recommended tech stack, improvements, mentor advice), a step-by-step roadmap, and an in-app mentor chat for follow-up questions.

**Technical highlights**

- Gemini is called only from the Express backend through the official `@google/genai` SDK, so the API key never reaches the browser.
- AI responses are constrained to a JSON schema and validated on the server before they are returned to the UI.
- Separate REST endpoints for project analysis, roadmap generation and mentor chat.
- Dedicated validation modules for user input and AI output, plus a deterministic client-side scoring module.
- Automated test suite covering the API routes, validation, security and UI behaviour.

**Stack:** `JavaScript` `HTML` `CSS` `Node.js` `Express.js` `Gemini API` `Vitest` `Supertest`

---

### 2. NoteTakingApp

*Full-stack note-taking application*

<a href="https://github.com/Aarin18/NoteTakingApp"><img src="https://img.shields.io/badge/GitHub-View%20repository-6d5bd0?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="NoteTakingApp repository"/></a>
<img src="https://img.shields.io/badge/Status-In%20development-3b82f6?style=flat-square&labelColor=0d1117" alt="Status: in development"/>

**What it does.** Users can create, view, edit and delete notes, with the newest notes listed first. The core CRUD flow is implemented and the project is currently being prepared for deployment.

**Architecture**

```text
React (Vite, React Router, Tailwind CSS + DaisyUI)
        │  Axios
        ▼
Express REST API  ──  /api/notes  (GET, GET by id, POST, PUT, DELETE)
        │  Mongoose
        ▼
MongoDB
```

**Technical highlights**

- RESTful API with proper status codes (200, 201, 400, 404, 500) and a Mongoose schema with automatic timestamps.
- Request rate limiting with Upstash Redis (sliding window); the frontend handles HTTP 429 with a dedicated rate-limited view and toast messages.
- Separate development and production configuration: CORS restricted to the Vite dev server locally, and Express serving the built React app in production.

**What I'm learning from it:** designing REST APIs, modelling data with Mongoose, connecting a React frontend to an Express backend, handling asynchronous requests and API errors, and structuring a full-stack codebase.

**Stack:** `React` `Vite` `React Router` `Tailwind CSS` `DaisyUI` `Axios` `Node.js` `Express.js` `MongoDB` `Mongoose` `Upstash Redis`

---

### 3. ChatApp

*Real-time, room-based chat application*

<a href="https://github.com/Aarin18/chatApp"><img src="https://img.shields.io/badge/GitHub-View%20repository-6d5bd0?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="ChatApp repository"/></a>

**What it does.** Users pick a username, then either generate a random room code to share or join an existing room with a code. Messages are delivered instantly and only to people in the same room, with join and leave notices.

**Technical highlights**

- Node.js WebSocket server (`ws`) that tracks rooms and their connected clients in memory and broadcasts messages per room.
- A small JSON message protocol (`join`, `chat`, `system`) between client and server.
- Vanilla JavaScript client with a live connection-status indicator, input disabled while offline, automatic reconnection, and HTML-escaped message rendering.
- Mobile-first interface styled with Tailwind CSS. The static frontend and the WebSocket server are hosted separately.

**What I learned:** stateful connections, designing a message protocol, room management and cleanup on disconnect, reconnection handling, and safely rendering user-generated content.

**Stack:** `JavaScript` `HTML` `CSS` `Tailwind CSS` `Node.js` `WebSockets (ws)`

---

### More work

| Project | Description |
| :--- | :--- |
| [**My-Portfolio-**](https://github.com/Aarin18/My-Portfolio-) | Personal portfolio website built with HTML, Tailwind CSS, and GSAP and Lenis for scroll animations. |
| [**WebClone**](https://github.com/Aarin18/WebClone) | Multi-page static e-commerce storefront built for practice with HTML, CSS and vanilla JavaScript: category and product pages, cart counter, slide-in menu and a login modal backed by browser storage. |

---

## Coding Profiles and DSA Progress

I practise on LeetCode in Java and keep my accepted solutions in [DSA-problems](https://github.com/Aarin18/DSA-problems), synced automatically with LeetHub. The card below is generated live from my LeetCode profile.

<p align="center">
  <a href="https://leetcode.com/u/Aarin1/">
    <img src="https://leetcard.jacoblin.cool/Aarin1?theme=dark&border=0&radius=8" alt="LeetCode statistics for Aarin1" />
  </a>
</p>

**Topics I've been practising:** arrays and matrices, strings, binary search (including search-on-answer problems), two pointers and sliding window, stacks, and backtracking. I'm now expanding into linked lists and trees.

| Platform | Profile |
| :--- | :--- |
| LeetCode | [leetcode.com/u/Aarin1](https://leetcode.com/u/Aarin1/) |
| GitHub | [github.com/Aarin18](https://github.com/Aarin18) |

---

## GitHub Statistics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Aarin18&show_icons=true&hide_border=true&include_all_commits=true&bg_color=0d1117&title_color=a78bfa&icon_color=60a5fa&text_color=c9d1d9" alt="GitHub stats for Aarin18" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Aarin18&layout=compact&langs_count=6&hide_border=true&bg_color=0d1117&title_color=a78bfa&text_color=c9d1d9" alt="Most used languages for Aarin18" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Aarin18&hide_border=true&background=0D1117&ring=A78BFA&fire=60A5FA&currStreakLabel=C9D1D9&sideLabels=C9D1D9&currStreakNum=C9D1D9&sideNums=C9D1D9&dates=8B949E" alt="GitHub contribution streak for Aarin18" />
</p>

---

## Certifications

| Certification | Issuer | Details |
| :--- | :--- | :--- |
| [**Claude 101**](https://anthropic.skilljar.com/) | Anthropic | Completed the introductory course on working with Anthropic's Claude AI models. |

---

## Experience and Leadership

**Social Media Chair, Rotaract Club** &nbsp;·&nbsp; 2+ years

Managed social media and digital communication for the club's initiatives, creating and publishing content for its events and campaigns.

`Communication` `Content creation` `Teamwork` `Leadership`

---

## Current Learning and Goals

| Learning | Building | Improving |
| :--- | :--- | :--- |
| Machine learning fundamentals<br>Generative AI and LLM applications<br>Advanced Java<br>Python for AI/ML | Project Mentor AI<br>NoteTakingApp<br>More full-stack and AI-powered projects | Data structures and algorithms<br>Problem solving<br>UI/UX |

**Goal:** build strong software engineering fundamentals, ship real projects, and grow into an AI/ML-focused software developer.

---

## Contact and Social Links

<p>
  <a href="https://github.com/Aarin18"><img src="https://img.shields.io/badge/GitHub-Aarin18-6d5bd0?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="GitHub: Aarin18"/></a>
  <a href="https://www.linkedin.com/in/arin-patel-640468398/"><img src="https://img.shields.io/badge/LinkedIn-Arin%20Patel-3b82f6?style=flat-square&logo=linkedin&logoColor=white&labelColor=0d1117" alt="LinkedIn: Arin Patel"/></a>
  <a href="https://leetcode.com/u/Aarin1/"><img src="https://img.shields.io/badge/LeetCode-Aarin1-6d5bd0?style=flat-square&logo=leetcode&logoColor=white&labelColor=0d1117" alt="LeetCode: Aarin1"/></a>
</p>
