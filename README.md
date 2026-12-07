
# 🧠 Smart Exam Stress Monitoring System

### Monitor Stress. Improve Well-being. Perform Better.

A database-driven web application designed to monitor and analyze examination-related stress among students. The system evaluates stress levels through a structured questionnaire, provides personalized recommendations, and maintains student stress records using MySQL.

---

## 📌 Project Overview

Examination stress is a common challenge among students that can affect their academic performance, concentration, sleep patterns, and overall well-being.

The Smart Exam Stress Monitoring System provides a simple and interactive platform where students can assess their exam-related stress levels and receive suggestions based on their responses.

This project demonstrates the practical implementation of Database Management System (DBMS) concepts through a real-world full-stack web application.

---

## ✨ Features

- User-friendly student registration interface
- Interactive stress assessment questionnaire
- Automatic stress score calculation
- Rule-based stress level classification
- Stress management recommendations
- Student and examination record management
- MySQL database integration
- Structured data storage and retrieval
- Clean and professional web interface

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

| Component | Technology |
|-----------|------------|
| Frontend | HTML5, CSS3 |
| Backend | Python, Flask |
| Database | MySQL |
| Database Connectivity | MySQL Connector for Python |
| Development Environment | Windows, PowerShell |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Student User] --> B[Frontend - HTML and CSS]
    B --> C[Backend - Python Flask]
    C --> D[Stress Score Calculation]
    D --> E[Stress Level Classification]
    E --> F[(MySQL Database)]
    E --> G[Results and Recommendations]
    G --> A
```

---

## ⚙️ How It Works

1. The student registers by entering basic academic details.
2. The student completes a stress assessment questionnaire.
3. The Flask backend processes the submitted responses.
4. A total stress score is calculated using predefined rules.
5. The system determines the corresponding stress level.
6. Stress management suggestions are displayed.
7. The assessment record is stored in the MySQL database.

---

## 📊 Stress Assessment Parameters

The system evaluates five major factors:

- Sleep disturbance
- Fear of examination
- Lack of preparation
- Time management pressure
- Anxiety level

Each parameter is evaluated on a scale of 1 to 5.

| Rating | Description |
|--------|-------------|
| 1 | Very Low |
| 2 | Low |
| 3 | Moderate |
| 4 | High |
| 5 | Very High |

The total stress score is calculated by adding all five responses.

---

## 🗄️ Database Design

The database consists of three main entities.

### Student Table

| Attribute | Data Type | Constraint |
|-----------|-----------|------------|
| student_id | INT | Primary Key |
| name | VARCHAR(50) | |
| email | VARCHAR(50) | |
| branch | VARCHAR(30) | |
| semester | INT | |

### Exam Table

| Attribute | Data Type | Constraint |
|-----------|-----------|------------|
| exam_id | INT | Primary Key |
| subject | VARCHAR(50) | |
| exam_date | DATE | |

### Stress Record Table

| Attribute | Data Type | Constraint |
|-----------|-----------|------------|
| record_id | INT | Primary Key |
| student_id | INT | Foreign Key |
| exam_id | INT | Foreign Key |
| stress_score | INT | |
| stress_level | VARCHAR(10) | |

---

## 🔗 Entity Relationship Diagram

```mermaid
erDiagram
    STUDENT ||--o{ STRESS_RECORD : submits
    EXAM ||--o{ STRESS_RECORD : contains

    STUDENT {
        int student_id PK
        varchar name
        varchar email
        varchar branch
        int semester
    }

    EXAM {
        int exam_id PK
        varchar subject
        date exam_date
    }

    STRESS_RECORD {
        int record_id PK
        int student_id FK
        int exam_id FK
        int stress_score
        varchar stress_level
    }
```

---

## 📚 DBMS Concepts Implemented

- Relational Database Management System
- Entity Relationship Modeling
- Database Schema Design
- Primary and Foreign Keys
- Referential Integrity
- SQL Queries
- Data Insertion and Retrieval
- SQL JOIN Operations
- Database Connectivity
- Client-Server Architecture

---

## 📂 Project Structure

```text
exam-stress-tracker/
│
├── app.py
│
├── templates/
│   ├── index.html
│   └── stress.html
│
├── static/
│   └── style.css
│
└── README.md
```

---

## 🚀 Installation and Setup

### 1. Prerequisites

Make sure the following software is installed:

- Python
- MySQL Server
- Git (optional)

### 2. Install Required Libraries

```bash
pip install flask mysql-connector-python
```

### 3. Create the Database

Open the MySQL terminal:

```bash
mysql -u root -p
```

Execute the following SQL commands:

```sql
CREATE DATABASE exam_stress_tracker;

USE exam_stress_tracker;

CREATE TABLE student (
    student_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    email VARCHAR(50),
    branch VARCHAR(30),
    semester INT
);

CREATE TABLE exam (
    exam_id INT AUTO_INCREMENT PRIMARY KEY,
    subject VARCHAR(50),
    exam_date DATE
);

CREATE TABLE stress_record (
    record_id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT,
    exam_id INT,
    stress_score INT,
    stress_level VARCHAR(10),
    FOREIGN KEY (student_id)
        REFERENCES student(student_id),
    FOREIGN KEY (exam_id)
        REFERENCES exam(exam_id)
);

INSERT INTO exam (subject, exam_date)
VALUES ('DBMS', '2026-03-15');
```

### 4. Configure Database Connection

Configure the MySQL connection in `app.py` using your local database credentials.

Do not upload your actual MySQL password to GitHub.

### 5. Run the Application

```bash
python app.py
```

### 6. Open in Browser

```text
http://127.0.0.1:5000/
```

---

## 📸 Project Screenshots

### Student Registration Page

<!-- Add registration page screenshot here -->

### Stress Assessment Page

<!-- Add stress questionnaire screenshot here -->

### Stress Analysis Result

<!-- Add stress result screenshot here -->

### MySQL Database Output

<!-- Add database output screenshot here -->

---

## 🎯 Applications

- Student well-being monitoring
- Educational institutions
- Academic stress awareness
- Examination preparation support
- Student counselling support
- Academic data management

---

## ⚠️ Limitations

- Stress assessment depends on self-reported responses.
- The scoring mechanism is rule-based.
- The questionnaire is not a clinically validated diagnostic tool.
- The application is designed as an academic prototype.

---

## 🔮 Future Enhancements

- Machine learning-based stress prediction
- Student login and authentication
- Interactive stress analytics dashboard
- Historical stress tracking
- Faculty and administrator dashboard
- Personalized stress management recommendations
- Mobile application integration
- Cloud-based database deployment
- Enhanced data privacy and security

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Full-stack web development
- Relational database design
- Python and Flask programming
- SQL query implementation
- Frontend and backend integration
- Database connectivity
- Software testing and debugging
- Technical documentation
- Real-world problem-solving

---

## 📖 References

- [Flask Documentation](https://flask.palletsprojects.com/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [Python Documentation](https://docs.python.org/3/)
- [Database System Concepts](https://www.db-book.com/)

---

## 👩‍💻 Author

**Roushani**

B.Tech — Computer Science and Engineering (Artificial Intelligence)

Developed as part of an academic Database Management System project.

---

## 📢 Disclaimer

This project is developed for educational purposes only. It is intended to promote academic stress awareness and is not a substitute for professional mental health assessment or medical advice.

---

⭐ If you find this project useful, consider giving this repository a star!
