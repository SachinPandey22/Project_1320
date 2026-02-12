📘 Project_1320 – Campus Hub (Texas State)

🚀 Overview

Project_1320 is a full-stack Campus Hub platform designed for Texas State students.

It provides:
	•	Personalized dashboards
	•	Student groups
	•	Campus social feed
	•	Feedback system
	•	Real-time updates

The goal is to learn and implement industry-level practices while building a scalable web platform.

⸻

🏗 Tech Stack

Frontend
	•	React
	•	(Planned: Tailwind CSS or Material UI)

Backend
	•	Django
	•	Django REST Framework

Database
	•	PostgreSQL (Neon Cloud)

Cloud (Planned)
	•	Neon (Database)
	•	AWS (Future deployment)

Collaboration & Workflow
	•	GitHub (Monorepo)
	•	Jira (Scrum board)
	•	Slack (Communication)
	•	Pull Request Reviews

⸻

📁 Project Structure (Monorepo)

Project_1320/
│
├── frontend/        # React application
├── backend/         # Django backend
├── .github/         # PR templates & workflows
├── README.md


⸻

⚙️ Local Setup Guide

1️⃣ Clone Repository

git clone https://github.com/<YOUR-USERNAME>/Project_1320.git
cd Project_1320


⸻

2️⃣ Backend Setup (Django)

cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py runserver

Server runs at:

http://127.0.0.1:8000


⸻

3️⃣ Frontend Setup (React)

cd frontend
npm install
npm run dev

Runs at:

http://localhost:5173

(or 3000 depending on setup)

⸻

🔐 Environment Variables

Create a .env file inside /backend:

DEBUG=True
SECRET_KEY=your_secret_key
DATABASE_URL=your_neon_database_url

Never commit .env files.

⸻

🌿 Git Workflow

We follow a simplified industry workflow:
	•	main → production-ready code
	•	Feature branches → feat/JIRA-XX-description
	•	Pull Requests required before merging
	•	Minimum 1 approval before merge

⸻

🧠 Development Philosophy

This project focuses on:
	•	Clean architecture
	•	Proper API design
	•	Code reviews
	•	Scrum methodology
	•	Cloud-ready infrastructure
	•	Scalable backend patterns

