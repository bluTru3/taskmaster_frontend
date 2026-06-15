
# Task Manager Frontend

## Live Deployment

| Component | URL |
|-----------|-----|
| **Live Frontend** | https://taskmanager-frontend.onrender.com |
| **Backend API** | https://tackmaster-api.onrender.com/api |

## Project Overview

React-based frontend for the Task Manager API. Provides user authentication and full CRUD operations for task management.

### Technology Stack

| Technology | Version |
|------------|---------|
| React | 18.2.0 |
| Vite | 5.0.0 |
| React Router DOM | 6.22.0 |
| Axios | 1.6.0 |

---

## Features

| Feature | Status |
|---------|--------|
| User Registration | ✅ |
| User Login | ✅ |
| JWT Token Storage | ✅ |
| Protected Routes | ✅ |
| Create Task | ✅ |
| Read Tasks | ✅ |
| Update Task | ✅ |
| Delete Task | ✅ |
| User Profile | ✅ |
| Logout | ✅ |

**Full CRUD operations demonstrated.**

---

## Local Development Setup

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/bluTru3/task_manager_client.git
cd task_manager_client

# 2. Install dependencies
npm install

# 3. Create environment file
cp .env.example .env.local

# 4. Update API URL in .env.local
# VITE_API_URL=http://localhost:8000/api

# 5. Start development server
npm run dev

#AI tools were used for debugging assistance, CLI support, and documentation formatting. I reviewed, tested, and understood the code.
