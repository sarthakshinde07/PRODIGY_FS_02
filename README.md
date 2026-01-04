# 🔥 EmployeeHub — Secure Employee Management Suite

EmployeeHub is a full-stack personnel command center built during the Prodigy InfoTech internship. It mixes a hardened Node/Express API, JWT-secured workflows, and a custom orange-on-carbon UI to keep team data safe, searchable, and always within reach.

---

## 📌 Quick Facts
- **Scope**: Create/Read/Update/Delete employees with per-user isolation
- **Security**: JWT auth, bcrypt hashing, validation middleware
- **Frontend Stack**: Vanilla HTML/CSS/JS with modern, responsive layouts in [frontend](frontend)
- **Backend Stack**: Node.js + Express + MongoDB Atlas (see [backend](backend))
- **Status**: Production-ready for demos, easily extensible for role-based controls

---

## 🧱 High-Level Architecture
```
┌────────────┐      JWT       ┌────────────┐        ┌────────────┐
│  Frontend  │ ─────────────▶ │  Express   │ ──────▶ │  MongoDB   │
│  (HTML/JS) │ ◀──────────────│  API       │◀────── │  Atlas     │
└────────────┘   Fetch API    └────────────┘        └────────────┘
        ▲                                 │                  │
        └──────────── LocalStorage Token ─┘          Models: User, Employee
```

---

## ✨ Feature Highlights
| Cluster | Details |
|---------|---------|
| Authentication | JWT login/reg, secure token storage, guarded routes |
| Employee Ops | Inline editing, instant search, optimistic UI reloads |
| UX Touches | Toast notifications, loading states, empty-state coaching |
| Reliability | Centralized error handling, schema validation, hashed secrets |

---

## 🧰 Tech Stack
| Layer | Tools |
|-------|-------|
| Frontend | HTML5, Modular CSS, Vanilla JS (Fetch API) |
| Backend | Node.js, Express, Mongoose |
| Database | MongoDB Atlas |
| Security | bcrypt, JSON Web Tokens |

---

## ⚙️ Setup & Run
### 1. Clone & Install
```bash
git clone https://github.com/Saurabh9122-tech/PRODIGY_FS_02.git
cd PRODIGY_FS_02-main/backend
npm install
```

### 2. Environment Variables
Create **backend/.env**:
```
PORT=5000
MONGO_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/employeehub
JWT_SECRET=<generate_a_long_random_string>
```
> Replace placeholders with your Atlas credentials. Keep `JWT_SECRET` unique per deployment.

### 3. Start Servers
```bash
# Backend API
cd backend
node server.js

# Frontend (static)
cd ../frontend
python -m http.server 8000   # or open login.html directly in a browser
```
Visit `http://localhost:8000/login.html` (or double-click the HTML files) and point API URLs to `http://localhost:5000`.

---

## 🔌 API Surface (default `/api` prefix)
| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/auth/register` | Create a new user account |
| POST | `/auth/login` | Obtain JWT token |
| GET | `/employees` | List employees for the authenticated user |
| POST | `/employees` | Create employee |
| PUT | `/employees/:id` | Update employee |
| DELETE | `/employees/:id` | Remove employee |

All non-auth routes require `Authorization: Bearer <token>` headers.

---

## 🖥️ Frontend Entry Points
| File | Description |
|------|-------------|
| [frontend/register.html](frontend/register.html) | Account creation screen |
| [frontend/login.html](frontend/login.html) | Sign-in + token bootstrap |
| [frontend/dashboard.html](frontend/dashboard.html) | CRUD workspace, search, inline edit 
---

## 📄 License & Credits
- Licensed under [MIT](https://github.com/Saurabh9122-tech/PRODIGY_FS_02?tab=MIT-1-ov-file)
- Built by [Saurabh Singh](https://www.linkedin.com/in/saurabh-kumar-9999s) during the Prodigy InfoTech internship
- Thanks to MongoDB Atlas, JWT & bcrypt ecosystems for tooling# PRODIGY_FS_02
# 🧑‍💼 Employee Management Web Application

This is a secure full-stack web application developed as part of **Prodigy InfoTech Internship Task 2**. It allows administrators to **Create, Read, Update, and Delete (CRUD)** employee records with proper **authentication and validation** to protect sensitive employee data.

---

## 🚀 Features

- ✅ User Registration & Secure Login (with JWT)
- ✅ Passwords hashed using `bcrypt`
- ✅ Add New Employee Records
- ✅ View All Employees (by logged-in user)
- ✅ Update or Delete Employees
- ✅ Authenticated Routes using JWT Middleware
- ✅ Responsive, human-friendly UI 

---

# 🛠️ Tech Stack

| Frontend | Backend | Database |
|----------|---------|----------|
| HTML, CSS, JS | Node.js, Express | MongoDB (Atlas) |

---

# 📁 Project Structure

PRODIGY_FS_02/  
├── backend/  
│ ├── models/  
│ ├── routes/  
│ ├── middleware/  
│ ├── server.js  
│ └── .env  
├── public/   
│ ├── login.html   
│ ├── register.html   
│ ├── dashboard.html   
│ ├── style1.css // inverted theme    
│ └── style.css
└── README.md 

# **🔒 Authentication**
All employee operations are protected using a JWT token. After login, the token is stored and used to authorize all further actions like view, edit, or delete.  

# **📃 License**
This project is licensed under the [MIT License](https://github.com/Saurabh9122-tech/PRODIGY_FS_02?tab=MIT-1-ov-file).  

# **✨ Acknowledgements**
[Prodigy InfoTech](https://prodigyinfotech.dev/)   
[MongoDB Atlas](https://www.mongodb.com/lp/cloud/atlas/try4-reg?utm_source=google&utm_campaign=search_gs_pl_evergreen_atlas_core-high-int_prosp-brand_gic-null_apac-in_ps-all_desktop_eng_lead&utm_term=mongodb%20atlas&utm_medium=cpc_paid_search&utm_ad=e&utm_ad_campaign_id=19617021259&adgroup=173739098353&cq_cmp=19617021259&gad_source=1&gad_campaignid=19617021259&gbraid=0AAAAADQ1402A8m4PZrg2zwZdgMl1WfoYq&gclid=CjwKCAjwvO7CBhAqEiwA9q2YJW1uvug-6ZVH_gWc7-dyWD6XOLgOrIzhRCwfILZHTziQYQU8UrkxvxoCxWIQAvD_BwE)  
[GeeksforGeeks](https://www.geeksforgeeks.org/?utm_source=Google&utm_medium=Organic&utm_campaign=gmb_listing&utm_id=geeksforgeekspune)   
**JWT & bcrypt community**  

# **👨‍💻 Developed By**
[Sarthak Shinde](www.linkedin.com/in/shindesarthak)  
  
Intern [Prodigy InfoTech](https://www.linkedin.com/company/prodigy-infotech/posts/?feedView=all)   
