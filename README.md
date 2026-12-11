# My Portfolio — Oluwamayowa Sunmonu

My personal portfolio website. A simple index page linking to my case studies, projects, and resume.

**Live Site:** https://bigmayor001.github.io/My-Portfolio/ 
*(If you deploy to Vercel, replace with your Vercel link)*

## What’s Inside

- **About Me** — Who I am, what I do
- **My Skills** — HTML, CSS, JavaScript, Node.js, Express, MongoDB
- **Featured Projects** — With GitHub + Case Study links
- **Resume / CV** — Downloadable PDF
- **Contact** — Let’s work together

## Featured Projects

### 1. Project-Notes-API
A REST API for creating and managing notes — with JWT auth, pin, favourite, archive, search, filter & pagination.

- **Tech:** Node.js, Express, MongoDB, JWT
- **GitHub:** https://github.com/veronicachiemeka25-dev/Project-Notes-API
- **Case Study:** https://github.com/veronicachiemeka25-dev/Project-Notes-API#challenges--solutions
- **Note:** Team class project, tutor is aware.

**Challenges I solved on this project:**
- Fixed 401 Auth bug (JWT `userId` → `id`)
- Fixed `isFavourite` / `isPinned` not showing — controller `.map()` was cutting off fields
- Added Pagination (`page`, `limit`, `totalPages`)
- Added Search & Filters (`search`, `category`, `tag`, `pinned`, `favourite`, `archived`, `sort`)

### 2. Week9-Blog-API
Blog API built with Node.js + Express + MongoDB.

### 3. Employee-Onboarding-API
API for employee onboarding flow.

## Tech Stack
- HTML, CSS, JavaScript
- Node.js, Express.js
- MongoDB + Mongoose
- Git & GitHub

## How to Run Locally
```bash
git clone https://github.com/BigMayor001/My-Portfolio.git
cd My-Portfolio

My-Portfolio/
├── index.html
├── Mayowa-CV.pdf
└── README.md

Contact
GitHub: https://github.com/BigMayor001/My-Portfolio.git