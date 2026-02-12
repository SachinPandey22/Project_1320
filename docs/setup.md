🛠 Backend Setup Documentation

What Has Been Completed
	•	Monorepo structure created
	•	Django backend initialized
	•	Python installed via Homebrew
	•	Virtual environment configured
	•	GitHub repository connected
	•	main branch configured (renamed from master)
	•	PR workflow initialized
	•	Basic Django server tested and running locally

⸻

🖥 System Requirements
	•	macOS
	•	Python 3.x (installed via Homebrew)
	•	Git
	•	Node (for frontend later)

⸻

📁 Project Structure

Project_1320/
├── backend/
├── frontend/
├── docs/


⸻

🔧 Backend Local Setup (For Teammates)

1️⃣ Clone Repo

git clone https://github.com/<YOUR-USERNAME>/Project_1320.git
cd Project_1320/backend


⸻

2️⃣ Create Virtual Environment

python3 -m venv .venv
source .venv/bin/activate


⸻

3️⃣ Install Dependencies

pip install -r requirements.txt


⸻

4️⃣ Run Server

python manage.py runserver

Expected output:

Starting development server at http://127.0.0.1:8000/


⸻

🧪 Verification

Open browser:

http://127.0.0.1:8000

Server should load successfully.


