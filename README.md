# Student Management System

A Student Management System built with Flask, SQLAlchemy, and Flask-Migrate — supports full CRUD operations on a MySQL database.

## Features

- View all students
- Add a new student
- Update an existing student's details
- Delete a student
- Database schema managed with Flask-Migrate

## Tech Stack

- **Backend:** Python, Flask
- **ORM:** Flask-SQLAlchemy
- **Migrations:** Flask-Migrate
- **Database:** MySQL

## Running Locally

1. Clone the repository
   \`\`\`bash
   git clone https://github.com/Pr0XD/student-management-system.git
   cd student-management-system
   \`\`\`

2. Create and activate a virtual environment
   \`\`\`bash
   python -m venv venv
   venv\Scripts\activate   # Windows
   source venv/bin/activate  # Mac/Linux
   \`\`\`

3. Install dependencies
   \`\`\`bash
   pip install flask flask-sqlalchemy flask-migrate mysqlclient python-dotenv
   \`\`\`

4. Create a MySQL database
   \`\`\`sql
   CREATE DATABASE student_db;
   \`\`\`

5. Create a `.env` file in the project root
   \`\`\`
   DB_PASSWORD=your_mysql_root_password
   \`\`\`

6. Apply the database migrations
   \`\`\`bash
   flask db upgrade
   \`\`\`

7. Run the app
   \`\`\`bash
   python app.py
   \`\`\`

8. Open `http://127.0.0.1:5000` in your browser

## Author

Built by [Soorya](https://github.com/Pr0XD)