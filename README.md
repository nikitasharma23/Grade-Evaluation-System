# 🎓 Grade Evaluation System

![Python](https://img.shields.io/badge/Python-3.x-blue)
![GUI](https://img.shields.io/badge/Tkinter-green)
![Charts](https://img.shields.io/badge/Matplotlib-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Completed-success)

A desktop-based **Grade Evaluation System** built using **Python** and **Tkinter**. This application simplifies student record management by automating grade calculation, CGPA computation, performance tracking, and data visualization through interactive charts.

---

# 📖 Table of Contents

- Overview
- Features
- Technologies Used
- Project Structure
- Installation
- Usage
- Screenshots
- Future Improvements
- Author
- License

---

# 📌 Overview

The Grade Evaluation System is designed to reduce manual work involved in managing student records. It automatically calculates percentages, grades, CGPA, and awards while securely storing student information using JSON. The application also provides graphical analytics to help visualize student performance.

---

# ✨ Features

### Student Management

- Add Student
- Update Student
- Delete Student
- View Student Details
- Search Student

### Automatic Evaluation

- Automatic Percentage Calculation
- Automatic Grade Assignment
- CGPA Calculation
- Pass/Fail Detection
- Merit Award Assignment

### Analytics

- Student Performance Graphs
- Grade Distribution Charts
- Performance Comparison
- Progress Tracking

### Data Management

- Secure Login Authentication
- Password Hashing
- JSON Data Storage
- Backup & Restore Functionality

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| Python 3 | Core Programming Language |
| Tkinter | Desktop GUI |
| Matplotlib | Charts & Graphs |
| JSON | Data Storage |
| Hashlib | Password Security |

---

# 📂 Project Structure

```
Grade-Evaluation-System/
│
├── models/
│   └── grade_system.py
│
├── data/
│   ├── students_data.json
│   └── users.json
│
├── backups/
│
├── screenshots/
│   ├── login.png
│   ├── dashboard.png
│   ├── add_student.png
│   └── analytics.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# ⚙ Installation

## Clone the Repository

```bash
git clone https://github.com/nikitasharma23/Grade-Evaluation-System.git
```

Move into the project directory

```bash
cd Grade-Evaluation-System
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python models/grade_system.py
```

---

# 🚀 Usage

1. Launch the application.
2. Login using your credentials.
3. Add student details and marks.
4. View calculated grades, CGPA, and percentage.
5. Generate performance graphs.
6. Update or delete student records.
7. Backup or restore student data whenever required.

---

# 📊 Features Overview

## Student Module

- Student Registration
- Record Management
- Search Student
- Delete Student

## Grade Evaluation

- Percentage Calculation
- Grade Calculation
- CGPA Calculation
- Award Assignment
- Pass/Fail Status

## Reports & Analytics

- Grade Distribution
- Performance Analysis
- Student Progress Graphs

## Security

- Password Hashing
- Secure Login
- JSON Data Storage

---

# 📷 Screenshots

Add screenshots of your application here.

Example:

```
screenshots/
    login.png
    dashboard.png
    add_student.png
    analytics.png
```

Example in README:

```markdown
## Login Screen

![Login](screenshots/login.png)

## Dashboard

![Dashboard](screenshots/dashboard.png)

## Analytics

![Analytics](screenshots/analytics.png)
```

---

# 🔮 Future Improvements

- Export Report Cards as PDF
- Email Notifications
- Attendance Management
- Cloud Backup
- MySQL Database Integration
- Web-based Version
- Multi-user Support
- Role-based Authentication

---

# 📋 Requirements

Create a file named **requirements.txt**

```
matplotlib
```

*(Tkinter, JSON, Hashlib, Datetime, and OS are built into Python and do not require installation.)*

---

# 👩‍💻 Author

**Nikita Sharma**

GitHub:
https://github.com/nikitasharma23

---

# 📄 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and distribute this project for educational and learning purposes.

---

# ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.