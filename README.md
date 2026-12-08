# NalamConnect – Online Hospital Appointment System

**A Web-Based Platform for Simplifying Hospital Appointment Booking**

## Overview

NalamConnect is a web-based hospital appointment management system developed using Python and Flask. It provides a simple platform for patients to view available doctors, book appointments, and access their appointment details.

The application uses SQLite for database management and Python-based in-memory caching to reduce repeated database queries for doctor information. It also includes REST API endpoints, Docker containerization, and a GitHub Actions CI workflow.

## Live Demo

🔗 **[Explore NalamConnect](https://nalamconnect-5uf3.onrender.com/)**

## Key Features

- **Doctor Listing:** Displays available doctors and their specializations.
- **Appointment Booking:** Allows patients to select a doctor, date, and time.
- **Appointment Viewing:** Displays booked appointment details.
- **Duplicate Booking Prevention:** Prevents booking the same doctor at the same date and time.
- **REST API:** Provides JSON-based endpoints for doctors and appointments.
- **In-Memory Caching:** Stores doctor information in memory to reduce repeated database access.
- **SQLite Database:** Stores doctor and appointment information.
- **Docker Support:** Provides containerization for deployment.
- **GitHub Actions:** Includes a continuous integration workflow.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite |
| Caching | Python In-Memory Cache |
| API | REST API, JSON |
| Containerization | Docker |
| CI | GitHub Actions |
| Deployment | Render |

## System Architecture

```text
             Patient
                |
                v
          Web Interface
           HTML / CSS
                |
                v
          Flask Backend
                |
       +--------+---------+
       |        |         |
       v        v         v
    SQLite   In-Memory   REST API
   Database    Cache      Endpoints
       |        |
       +--------+
                |
                v
       Appointment Details
```

## Project Structure

```text
NalamConnect/
│
├── app.py
├── database.py
├── cache.py
├── requirements.txt
├── Dockerfile
│
├── templates/
│   ├── index.html
│   ├── doctors.html
│   ├── book.html
│   └── appointments.html
│
├── static/
│   └── style.css
│
└── .github/
    └── workflows/
        └── CI workflow file
```

## Installation and Execution

### Prerequisites

- Python 3.12
- pip
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/tharsinik9943-svg/NalamConnect.git
```

### Step 2: Open the Project Directory

```bash
cd NalamConnect
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
python app.py
```

### Step 5: Open in Browser

```text
http://127.0.0.1:5000/
```

The SQLite database is initialized automatically when the Flask application starts.

## REST API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/doctors` | Retrieve doctor information |
| GET | `/api/appointments` | Retrieve appointment information |
| POST | `/api/appointments` | Create a new appointment |

### Sample API Request

**POST** `/api/appointments`

```json
{
  "patient_name": "Arun",
  "doctor_id": 1,
  "date": "2026-12-15",
  "time": "10:30"
}
```

### Successful Response

```json
{
  "message": "Appointment booked successfully!"
}
```

## Docker Deployment

Build the Docker image:

```bash
docker build -t nalamconnect .
```

Run the container:

```bash
docker run -p 5000:5000 nalamconnect
```

Access the application at:

`http://127.0.0.1:5000/`

## Continuous Integration and Deployment

- GitHub Actions is configured for the project's CI workflow.
- The application is deployed using Render.

**Live URL:** https://nalamconnect-5uf3.onrender.com/

## Screenshots

Add actual screenshots of your application below:

1. Home Page
2. Doctors Listing Page
3. Appointment Booking Page
4. My Appointments Page

## Learning Outcomes

- Developed a web application using Python and Flask.
- Integrated SQLite database operations.
- Implemented in-memory caching.
- Created REST API endpoints using Flask.
- Used Docker for containerization.
- Configured a GitHub Actions workflow.
- Deployed a web application using Render.

## Future Enhancements

- Patient registration and authentication.
- Appointment cancellation and rescheduling.
- Doctor availability management.
- Email or SMS appointment notifications.
- Improved input validation and error handling.

## Developer

**Tharsini K**

B.Tech – Artificial Intelligence and Data Science  
Ramco Institute of Technology

GitHub: [tharsinik9943-svg](https://github.com/tharsinik9943-svg)

---

*Developed as a practical project to explore web development, backend integration, database management, caching, APIs, and deployment.*
