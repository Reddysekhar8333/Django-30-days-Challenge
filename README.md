# 30-Day Django Mastery Syllabus

A structured 30-day learning roadmap to go from Django beginner to building and deploying real-world web applications.

## 🔰 Week 1 — Django Fundamentals (Core Foundation)

### 📌 Day 1 — Introduction & Setup
- What is Django?
- MVT Architecture (Model-View-Template)
- Installing Django
- Creating your first project

**Reference:** Django Introduction & Installation

### 📌 Day 2 — Project Structure & Apps
- Django project structure
- Apps concept (modular design)
- Deep understanding of `settings.py`

**Reference:** Django Project Layout

### 📌 Day 3 — Models & ORM (🔥 Core Concept)
- What is ORM?
- Model creation
- Field types
- Relationships (`OneToOneField`, `ForeignKey`, `ManyToManyField`)

**Reference:** Django Models Documentation

### 📌 Day 4 — Migrations & Admin Panel
- `makemigrations` & `migrate`
- Django Admin panel usage
- Admin customization

**Reference:** Django Admin

### 📌 Day 5 — Views & URL Routing
- Function-Based Views (FBV)
- URL patterns and configuration
- Clean URL design

**Reference:** URL Dispatcher

### 📌 Day 6 — Templates & Rendering
- Django Template Language (DTL)
- Dynamic rendering
- Template inheritance

**Reference:** Templates

### 📌 Day 7 — Forms & CRUD
- Django Forms
- Create, Read, Update, Delete operations
- **Start Project 1: Task Manager**

---

## ⚙️ Week 2 — Real-World Django Development

### 📌 Day 8 — Static & Media Files
- Static files (CSS, JS, images)
- Media files (user uploads)

### 📌 Day 9 — Authentication System (🔥 Must Know)
- Custom User model
- Login, Logout, Register
- Password hashing

**Reference:** Django Authentication System

### 📌 Day 10 — Permissions & Security
- `@login_required` decorator
- Role-based access (introduction)
- Security best practices

### 📌 Day 11 — Class-Based Views (CBV)
- Why use Class-Based Views in production?
- `ListView`, `CreateView`, `UpdateView`, `DeleteView`

**Reference:** Generic Class-Based Views

### 📌 Day 12 — Query Optimization (🔥 Interview Topic)
- `filter()`, `get()`, `exclude()`
- `select_related` vs `prefetch_related`
- Avoiding N+1 query problem

### 📌 Day 13 — Signals & Middleware
- Django Signals (`post_save`, `pre_save`, etc.)
- Middleware basics

### 📌 Day 14 — Project 1 Completion ✅

**🟢 Project 1: Task Manager App**
- User authentication
- Full CRUD operations
- Clean and responsive UI
- Production-ready project structure

---

## 🔥 Week 3 — Django REST Framework (API Development)

### 📌 Day 15 — Introduction to APIs
- What is REST?
- HTTP methods
- JSON structure

### 📌 Day 16 — DRF Setup
- Install Django REST Framework
- First API endpoint

**Reference:** DRF Quickstart

### 📌 Day 17 — Serializers (🔥 Core DRF)
- `ModelSerializer`
- Validation
- Data transformation

### 📌 Day 18 — API Views
- `APIView`
- Function-based vs Class-based API views

### 📌 Day 19 — ViewSets & Routers (🔥 Important)
- `ModelViewSet`
- Routers (automatic URL routing)

### 📌 Day 20 — Authentication in APIs
- Token Authentication
- JWT Authentication (industry standard)

### 📌 Day 21 — Permissions & Throttling
- `IsAuthenticated`
- Custom permissions
- Rate limiting APIs

---

## 🚀 Week 4 — Advanced Concepts + Real Project

### 📌 Day 22 — Project 2 Planning
- System design
- App structure planning

### 📌 Day 23 — File Upload APIs
- Resume (PDF) upload
- Media file handling

### 📌 Day 24 — Resume Parsing (AI Intro)
- Extract text from PDF
- NLP basics

### 📌 Day 25 — Matching Algorithm
- Resume vs Job Description matching
- Scoring logic

### 📌 Day 26 — Advanced API Features
- Filtering
- Pagination
- Search functionality

### 📌 Day 27 — JWT Authentication & Dashboard
- Secure APIs with JWT
- User dashboard

### 📌 Day 28 — Performance Optimization
- Caching with Redis (introduction)
- API performance tuning

### 📌 Day 29 — Deployment (🔥 Must for Jobs)
- Gunicorn + Nginx
- Deploy on AWS / Render
- Environment variables & best practices

### 📌 Day 30 — Final Project Completion 🎯

**🔵 Project 2: Resume Analyzer & Job Matcher**
- Resume upload (PDF)
- Text extraction using AI/NLP
- Job matching algorithm
- RESTful APIs
- Authentication system
- User dashboard
- Fully deployment-ready

---

**Congratulations!** 🎉  
By the end of Day 30, you will have built two complete production-grade Django projects and gained the skills required for Django backend developer roles.