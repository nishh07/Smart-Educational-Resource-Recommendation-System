# Smart Educational Resource Recommendation and Learning Management Platform

## 📌 Project Overview

The **Smart Educational Resource Recommendation and Learning Management Platform** is a web-based educational platform that uses **Machine Learning and Natural Language Processing (NLP)** to provide personalized learning resources to students.

Traditional e-learning platforms often follow a **one-size-fits-all approach** and provide limited information about why a particular resource is recommended. Our system addresses these limitations by analyzing learner performance, progress, engagement, and behavior to provide **personalized and explainable educational resource recommendations**.

The platform also provides Learning Management System (LMS) functionality for course management, enrollment, content delivery, assessments, and progress tracking.

---

## 🎯 Objectives

- Provide personalized educational resource recommendations.
- Analyze learner performance, progress, and engagement.
- Provide explainable recommendations instead of black-box suggestions.
- Support students, teachers, and administrators through role-based dashboards.
- Manage the complete course lifecycle.
- Track student progress and learning activities.
- Improve resource discovery using semantic similarity.
- Provide adaptive learning support for individual learners.

---

## 🏗️ System Architecture

The system follows a **five-layer architecture**:

### 1. User Presentation Layer

Provides interfaces through which users interact with the platform.

- Web Dashboard
- React
- Tailwind CSS
- Mobile Application
- React Native
- Expo

### 2. API & Security Layer

Responsible for communication between the frontend and backend and for securing application access.

- FastAPI REST Gateway
- JWT Authentication
- Role-Based Access Control (RBAC)
- Student / Teacher / Administrator roles

### 3. Service & Business Logic Layer

Handles the core functionality of the platform.

- LMS & Course Service
- Recommendation Service
- Analytics & Progress Logger

### 4. AI & Recommendation Engine Layer

Responsible for generating personalized recommendations.

- Recommendation Orchestrator
- Collaborative Filtering
- Sentence Transformers
- Semantic similarity and embeddings

### 5. Knowledge & Vector Storage Layer

Responsible for processing and storing educational resources and their vector representations.

- PDF / document resource parser
- PyPDF / PDFPlumber
- ChromaDB Vector Store
- HNSW indexing

---

## 🔄 System Workflow

```text
User
  ↓
Web / Mobile Interface
  ↓
FastAPI REST API
  ↓
Authentication & Role-Based Access
  ↓
Business Logic Services
  ↓
Recommendation Engine
  ↓
Collaborative Filtering + Sentence Embeddings
  ↓
Knowledge Base / Vector Store
  ↓
Personalized Recommendation
  ↓
User Dashboard
