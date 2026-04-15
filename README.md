# Problem Statement 21 - Ultimate Version

Included:
- premium government-style UI
- secure login page
- sidebar filters
- 6 analytics charts
- key insights
- applied filter summary
- peak delay alert
- MongoDB-ready support with CSV fallback
- 1200-row judicial dataset

Demo Login:
- username: admin
- password: admin123

Run:
python -m venv venv
venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

Open:
http://127.0.0.1:8000/login/
