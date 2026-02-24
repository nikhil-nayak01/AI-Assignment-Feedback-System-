# GradeNexus — AI-Powered Assignment Analytics Platform

GradeNexus is a web-based educational platform that uses Google Gemini AI to automatically analyze student assignment submissions, cluster responses by understanding level, identify misconceptions, and generate targeted feedback for teachers.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [How It Works](#how-it-works)
- [Future Scope](#future-scope)

---

## Overview

Teachers spend hours reading identical wrong answers. GradeNexus solves this by reading every student submission, scoring each answer out of 10, grouping similar responses into clusters, and generating specific feedback per group — all in seconds.

---

## Features

- **Role-based Authentication** — Separate Teacher and Student portals with JWT security
- **Assignment Management** — Teachers create assignments with unique access codes
- **Access Code System** — Students join assignments using a shared code
- **AI Answer Clustering** — Google Gemini AI groups student answers by understanding level
- **Score out of 10** — Each cluster is scored based on answer quality
- **Misconception Detection** — AI identifies exactly what each group misunderstood
- **Expected Keywords** — AI extracts key terms that should appear in correct answers
- **Follow-up Question Generator** — AI suggests what question to ask weak students next class
- **Class Summary** — AI generates an overall performance summary per question
- **Analytics Dashboard** — Pie charts, bar charts, cluster breakdowns, and stats

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, React Router, Tailwind CSS, Recharts |
| Backend | Spring Boot, Spring Security, JWT |
| AI | Google Gemini API (gemini-2.0-flash) |
| Database | H2 (in-memory) |
| Build Tool | Maven (backend), Vite (frontend) |

---

## Project Structure

```
GradeNexus/
├── backend/
│   └── src/main/java/com/terminator/GradeNexus/
│       ├── controller/
│       │   ├── AuthController.java
│       │   ├── TeacherController.java
│       │   └── StudentController.java
│       ├── service/
│       │   └── AiAnalyticsService.java
│       ├── model/
│       │   ├── User.java
│       │   ├── Assignment.java
│       │   ├── Question.java
│       │   ├── Answer.java
│       │   └── Submission.java
│       ├── dto/
│       │   ├── AnalyticsResponse.java
│       │   ├── CreateAssignmentRequest.java
│       │   └── SubmitAssignmentRequest.java
│       ├── config/
│       │   ├── SecurityConfig.java
│       │   ├── JwtUtil.java
│       │   └── JwtFilter.java
│       └── repository/
│           ├── UserRepository.java
│           ├── AssignmentRepository.java
│           ├── QuestionRepository.java
│           ├── AnswerRepository.java
│           └── SubmissionRepository.java
└── frontend/
    └── src/
        ├── pages/
        │   ├── Login.jsx
        │   ├── Register.jsx
        │   ├── TeacherDashboard.jsx
        │   ├── StudentDashboard.jsx
        │   ├── StudentSubmission.jsx
        │   ├── CreateAssignment.jsx
        │   └── AssignmentAnalytics.jsx
        ├── components/
        │   ├── ClusterCard.jsx
        │   ├── ConfidenceBadge.jsx
        │   ├── StatCard.jsx
        │   └── Charts/
        │       ├── QuestionBarChart.jsx
        │       └── ConfidencePieChart.jsx
        ├── api/
        │   └── axios.js
        └── auth/
            └── ProtectedRoute.jsx
```

---

## Getting Started

### Prerequisites

- Java 17+
- Node.js 18+
- Maven
- Google Gemini API Key ([Get one here](https://aistudio.google.com))

### Backend Setup

```bash
# Navigate to backend
cd backend

# Add your Gemini API key in application.properties
# gemini.api.key=YOUR_API_KEY_HERE

# Run the Spring Boot application
mvn spring-boot:run
```

Backend runs on: `http://localhost:8080`

### Frontend Setup

```bash
# Navigate to frontend
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

Frontend runs on: `http://localhost:5173`

---

## API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user (TEACHER or STUDENT) |
| POST | `/api/auth/login` | Login and receive JWT token |

### Teacher
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/teacher/assignment` | Create new assignment |
| POST | `/teacher/assignment/{id}/question` | Add question to assignment |
| GET | `/teacher/assignments` | Get all assignments |
| GET | `/teacher/assignment/{id}/analytics` | Get AI analytics for assignment |

### Student
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/student/assignments` | Get all assignments |
| POST | `/student/access-assignment` | Join assignment via access code |
| GET | `/student/assignment/{id}` | Get assignment questions |
| POST | `/student/assignment/{id}/submit` | Submit answers |

---

## How It Works

```
Teacher creates assignment
        ↓
Teacher shares access code with students
        ↓
Students submit answers
        ↓
Teacher clicks Analytics
        ↓
Gemini AI scores each answer (0-10)
        ↓
AI clusters answers by understanding level
        ↓
AI identifies misconceptions per cluster
        ↓
AI generates feedback + follow-up questions
        ↓
Teacher sees full dashboard with charts
```

---

## Future Scope

- Student performance tracking across multiple assignments
- Early warning system for struggling students
- PDF export of analytics reports
- Email feedback to individual students
- Multi-language support (Hindi, regional languages)
- Mobile application
- LMS integration (Google Classroom, Moodle)

---

## Contributors

Built for academic project evaluation.  
Powered by Google Gemini AI.

---

## License

This project is for educational purposes.
