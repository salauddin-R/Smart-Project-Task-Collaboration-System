# TaskForge — Smart Project & Task Collaboration System

A full-stack MERN application for managing projects, tasks, team members, and work progress with role-based access control and project management features.

**This repository contains the frontend of the TaskForge application, built with React + Vite.**

## 🔗 Live Application

**Live App:** https://elite-alumni-pool-frontend.vercel.app

---

## 🔐 Demo Credentials

The application provides demo accounts for exploring different user roles.

**Password for all demo accounts:** `Demo@123456`

| Role            | Email                        |
| --------------- | ---------------------------- |
| Admin           | `admin@demo.elitepool.com`   |
| Project Manager | `manager@demo.elitepool.com` |
| Team Member     | `member@demo.elitepool.com`  |

> Public signup creates a Team Member account by default.

---

## 👥 User Roles & Permissions

TaskForge has three different roles:

### 👑 Admin

The Admin has **overall access** to the system.

* Full system access
* Manage projects
* Manage team members
* Manage tasks
* Control users and their activities
* View overall project and team progress
* Access dashboard and analytics
* Monitor system activities

### 🧑‍💼 Project Manager

The Project Manager is responsible for managing projects and team members.

* Create new projects
* Manage existing projects
* Add team members to projects
* Manage project team members
* Create and assign tasks
* Control and monitor team members' work
* Track project progress
* Monitor task status and deadlines
* View team workload and productivity

### 👨‍💻 Team Member

Team Members focus on completing assigned work and updating their progress.

* View assigned projects
* View assigned tasks
* Update task status
* Update work progress
* Show completed and ongoing work
* View task details
* Participate in project activities
* Add comments where permitted

---

## ✨ Features

### 🔑 Authentication & Role-Based Access

* Email and password authentication
* JWT-based authentication
* Demo login
* Three user roles:

  * Admin
  * Project Manager
  * Team Member
* Role-based access control

### 📁 Project Management

* Create new projects
* Manage projects
* Project status:

  * Active
  * Completed
  * On Hold
* Set project deadlines
* Add and manage project members
* Track overall project progress

### ✅ Task Management

* Create tasks
* Assign tasks to project members
* Update task status
* Set task priority
* Track task progress
* Quick status updates
* Bulk task actions
* Progress indicators

### 👥 Team Management

* Add members to projects
* Manage project team members
* View member-wise tasks
* Track individual workload
* Monitor completed and pending tasks
* View team productivity

### 📊 Dashboard & Analytics

The dashboard provides an overview of the project and team activities.

* KPI cards
* Tasks by priority
* Task status distribution
* Project progress
* Team productivity
* Recent activities
* Upcoming deadlines
* High-priority tasks
* Team workload summary

### 🔔 Additional Features

* Activity log
* Comments
* File attachments
* Notifications
* Search
* Filtering
* Sorting
* Pagination
* Dark mode
* Light mode
* Responsive design
* Mobile-friendly navigation
* Skeleton loaders

---

## 🛠 Tech Stack

### Frontend

* React 19
* Vite
* TypeScript
* React Query
* Zustand
* React Router
* Recharts

### Backend

* Node.js
* Express.js
* TypeScript
* Mongoose
* Zod
* JWT

### Database

* MongoDB Atlas

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd taskforge
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file and add your backend API URL:

```env
VITE_API_URL=http://localhost:5000/api
```

For the deployed backend, use your production API URL.

### 4. Run the Development Server

```bash
npm run dev
```

The application will run at:

```text
http://localhost:5173
```

---

## 📜 Available Scripts

```bash
npm run dev
npm run build
npm run preview
npm run lint
```

### Development

```bash
npm run dev
```

Starts the Vite development server.

### Production Build

```bash
npm run build
```

Creates an optimized production build.

### Preview

```bash
npm run preview
```

Runs the production build locally.

### Lint

```bash
npm run lint
```

Checks the project for code quality and linting issues.

---

## ☁️ Deployment

The frontend can be deployed using Vercel.

### Vercel Configuration

* Framework Preset: **Vite**
* Build Command:

```bash
npm run build
```

* Output Directory:

```text
dist
```

Set the following environment variable in Vercel:

```env
VITE_API_URL=<your-backend-api-url>
```

Make sure the backend allows the deployed frontend URL through CORS.

---

## 📱 Responsive Design

TaskForge is designed to work across different screen sizes.

* Desktop
* Laptop
* Tablet
* Mobile

The application includes a responsive navigation system with a mobile drawer for smaller screens.

---

## 🎯 Project Goal

The main goal of TaskForge is to provide a simple and organized platform where administrators, project managers, and team members can work together efficiently.

The system helps teams:

* Organize projects
* Assign and manage tasks
* Monitor team members
* Track work progress
* Manage deadlines
* Improve team productivity
* Understand project performance through analytics

---

## 👨‍💻 Developer

**Md Salauddin Rony**,

*Flutter Developer*
