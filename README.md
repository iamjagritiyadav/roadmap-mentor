# Roadmap Mentor

AI mentor that converts learning goals into structured daily coding sprints.

Roadmap Mentor helps students and cohorts transform high-level learning goals (AI engineer, backend developer, etc.) into actionable daily coding tasks with automatic grading, progress tracking, and mentor dashboards.

---

## Problem

Most learners know *what* to learn but struggle with **what to do daily**.

Current platforms provide:
- Roadmaps (roadmap.sh)
- Practice (Leetcode)
- Courses (Coursera)

But none provide **daily execution + automated feedback + mentor tracking**.

---

## Solution

Roadmap Mentor generates:

Goal → Roadmap → Daily Coding Sprints → Code Evaluation → Progress Analytics

Students receive daily structured tasks including:

- Concept learning
- Coding problems
- Implementation tasks
- Mini projects

Mentors can monitor cohort performance in real time.

---

## Features

### AI Roadmap Generator
Generate personalized learning roadmaps from user goals.

Example input:
Goal: AI Engineer  
Duration: 4 months  
Daily hours: 3  

Output:
Week 1 → Python fundamentals  
Week 2 → Data structures  
Week 3 → Numpy + ML basics

---

### Daily Coding Sprints
Each day contains:

- Concept learning
- DSA problems
- Implementation challenge
- Reflection quiz

---

### AI Code Evaluation

Automatically analyze submitted code for:

- Correctness
- Time complexity
- Code quality
- Test coverage

---

### AI Mentor Chat

Students can ask:

- Why is my code wrong?
- Explain recursion
- Optimize my algorithm

---

### Cohort Dashboard

Mentors can view:

- Student progress
- Completion rates
- Weak topics
- Leaderboards

---

## Tech Stack

Frontend
- Next.js
- Tailwind
- Monaco Editor

Backend
- FastAPI / Node.js
- PostgreSQL
- Redis

AI Layer
- OpenAI API
- RAG
- Vector DB

Code Execution
- Judge0
- Docker sandbox

---

## Architecture

User Goal  
↓  
AI Roadmap Generator  
↓  
Daily Sprint Planner  
↓  
Code Submission  
↓  
Evaluation Engine  
↓  
Progress Analytics

---

## Future Work

- Adaptive learning
- Skill graph
- Interview preparation mode
- Bootcamp integrations

---

## Use Cases

- Coding bootcamps
- College cohorts
- Samsung Innovation Campus programs
- Self-paced learners