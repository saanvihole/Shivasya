# Shivasya Web App

A full-stack web application designed for a non-profit organization to manage volunteers, track attendance, and showcase community programs.

---

## 📌 Project Overview

The Shivasya Web App has three primary goals:

1. Manage volunteers and their submitted hours  
2. Track attendance for classes and programs  
3. Display events, classes, and volunteer opportunities  

The system provides two user roles:

### 👤 Volunteer / Participant
- Create and manage account  
- Submit attendance  
- Submit volunteer hours  
- View personal submissions  
- Update personal profile  
- View available classes/events/opportunities  

### 🛠 Admin / Staff
- Manage classes, events, and volunteer opportunities  
- Approve/deny volunteer hours  
- View attendance logs & generate reports  
- Manage users & roles  
- Access admin dashboard  

---

## 🧩 Functional Requirements

### Attendance Tracking
- Submitted by volunteers  
- No admin approval required  
- Auto timestamp (date + time)  
- Includes class/program name, user info  

### Volunteer Hour Tracking
- Volunteers submit their hours  
- Admins approve or deny  
- Report generation available  

### Public Pages
- Home  
- About  
- Events & Classes Overview  
- Volunteer Opportunities  

### Authenticated Pages
#### Volunteer Dashboard
- Submit attendance  
- Submit hours  
- View history  
- Update profile  

#### Admin Dashboard
- Manage classes/events  
- Manage volunteer opportunities  
- Approve volunteer hours  
- View attendance reports  
- Manage users & roles  
- View system stats  

---

## 🗄 Database Schema Overview

**Main Entities:**
- Users  
- Roles  
- Classes / Programs  
- Events  
- Attendance  
- VolunteerHours  

Detailed ERD shown below.

---

## 🛠 Tech Stack (recommended)
- Node.js / Express  
- MongoDB or PostgreSQL  
- React or Next.js frontend  
- TailwindCSS for UI  
- JWT Authentication  
- RBAC middleware  

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/YOUR_USERNAME/shivasya-web-app.git
cd shivasya-web-app
