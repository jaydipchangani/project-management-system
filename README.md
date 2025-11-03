# 🧭 Project Management System

A full-stack project management system built with **Node.js/Express (Backend)** and **React/Vite (Frontend)**.  
It provides **role-based access control (Admin, Project Manager, Team Member)** for managing projects, tasks, and users.  
The backend offers secure RESTful APIs with JWT authentication, and the frontend delivers a responsive, interactive dashboard.

---

Live URL : https://project-management-frontend-alpha.vercel.app/login

## 📘 Overview

This system is divided into two main parts:
1. **Backend (Node.js/Express)** — REST API with MongoDB integration.
2. **Frontend (React/Vite)** — Web interface consuming backend APIs.

Both parts work together to create a robust project and task management experience.

---

## ⚙️ Backend — Project Management API

### 🔹 Summary
A **Node.js/Express-based RESTful API** for managing users, projects, tasks, and activities.  
Uses **MongoDB (via Mongoose)** for data storage and **JWT** for authentication.

### 🧩 Features
- Role-based access (Admin, ProjectManager, TeamMember)
- User, Project, and Task management
- Activity logging for all project updates
- File uploads for project documents
- Dashboard analytics
- Secure JWT authentication

### 📂 Directory Structure
```
backend/
├── src/
│   ├── controllers/      # API business logic (auth, users, projects, tasks, dashboard)
│   ├── models/           # Mongoose schemas
│   ├── routes/           # Route definitions
│   ├── middlewares/      # Auth, role-based access, file uploads
│   ├── config/           # Database connection setup
│   ├── utils/            # Helper utilities (pagination, filtering)
│   ├── app.js            # Express app setup
│   └── server.js         # Server entry point
├── uploads/              # Uploaded project files
└── .env                  # Environment variables
```

### 📦 Dependencies
| Type | Package | Description |
|------|----------|-------------|
| Main | express | Web framework for REST APIs |
| Main | mongoose | MongoDB ODM |
| Main | bcryptjs | Password hashing |
| Main | jsonwebtoken | JWT authentication |
| Main | multer | File uploads |
| Main | cors | CORS support |
| Main | dotenv | Environment management |
| Dev  | nodemon | Auto-reload for development |

### 🚀 Setup
```bash
cd backend
npm install
npm run dev   # for development
npm start     # for production
```

### ⚙️ Environment Variables (`.env`)
```
PORT=5000
MONGO_URI=<your_mongodb_connection_string>
JWT_SECRET=<your_secret_key>
JWT_EXPIRE=1d
```

### 🔗 API Routes
| Module | Base Path | Description |
|---------|------------|-------------|
| Authentication | `/api/auth` | Login, Register, Token validation |
| Users | `/api/users` | User management |
| Projects | `/api/projects` | Project CRUD, members, uploads |
| Tasks | `/api/tasks` | Task management |
| Dashboard | `/api/dashboard` | Overview analytics |
| Files | `/uploads` | Static serving of uploaded files |

---

## 💻 Frontend — Project Management Web App

### 🔹 Summary
A **React (Vite)** frontend providing an intuitive UI for managing projects, tasks, and users.  
Integrates with the backend API and renders dashboards based on user roles.

### 🧩 Features
- Role-based dashboards (Admin, Manager, Team Member)
- JWT-based authentication and protected routes
- CRUD interfaces for projects and tasks
- Axios API integration with interceptors
- TailwindCSS and Bootstrap styling
- Context API for global state management

### 📂 Directory Structure
```
frontend/
├── src/
│   ├── api/           # Axios instance configuration
│   ├── components/    # Reusable UI components
│   │   ├── admin/     # Admin-specific UI
│   │   └── common/    # Shared components (ProtectedRoute, etc.)
│   ├── contexts/      # React Context (AuthContext)
│   ├── pages/         # Pages for auth, dashboard, projects, tasks
│   ├── services/      # API services (auth, project, task, user, dashboard)
│   ├── App.jsx        # Main component
│   └── main.jsx       # Entry point
├── public/            # Static assets
├── vite.config.js     # Vite config
└── .env               # Environment variables
```

### 📦 Dependencies
| Type | Package | Description |
|------|----------|-------------|
| Main | react / react-dom | Core UI library |
| Main | react-router-dom | Routing |
| Main | axios | API communication |
| Main | bootstrap / react-bootstrap | UI components |
| Main | tailwindcss | Utility CSS |
| Main | dayjs | Date utilities |
| Dev  | vite | Build tool |
| Dev  | @vitejs/plugin-react | React plugin for Vite |
| Dev  | eslint | Linting |
| Dev  | postcss / autoprefixer | CSS processing |

### 🚀 Setup
```bash
cd frontend
npm install
npm run dev        # start development server
npm run build      # build for production
npm run preview    # preview production build
npm run lint       # run ESLint
```

### ⚙️ Environment Variables (`.env`)
```
VITE_API_BASE_URL=http://localhost:5000/api
```

### 🧱 Configuration Files
- `vite.config.js` — Build and dev configuration  
- `tailwind.config.js` — Tailwind setup  
- `postcss.config.js` — PostCSS configuration  
- `eslint.config.js` — ESLint rules  
- `index.html` — App entry point  

### 🛠️ Development Stack
- **Styling**: TailwindCSS + Bootstrap  
- **State Management**: React Context (AuthContext)  
- **Routing**: React Router DOM  
- **API**: Axios (with interceptors)  
- **Build**: Vite with Hot Module Replacement  

---

## 🧩 Running the Full Stack App

### 1. Clone Repository
```bash
git clone https://github.com/jaydipchangani/project-management-system.git
cd project-management-system
```

### 2. Setup Backend
```bash
cd backend
npm install
cp .env.example .env   # configure environment variables
npm run dev
```
Backend runs at **http://localhost:5000**

### 3. Setup Frontend
```bash
cd ../frontend
npm install
cp .env.example .env   # add API base URL (e.g. http://localhost:5000/api)
npm run dev
```
Frontend runs at **http://localhost:5173**

---

## 🧠 Tech Stack Summary

| Layer | Technology |
|--------|-------------|
| Frontend | React 19, Vite, Tailwind CSS, Bootstrap |
| Backend | Node.js, Express, MongoDB, Mongoose |
| Authentication | JWT |
| Build Tools | Vite, npm |
| Deployment | Render / Vercel / Docker (optional) |

---

## 🧑‍💻 Contributing

1. Fork the repository  
2. Create a new feature branch: `git checkout -b feature-name`  
3. Commit your changes: `git commit -m "Add feature"`  
4. Push to your branch: `git push origin feature-name`  
5. Open a Pull Request  

---

## 🪪 License
This project is licensed under the **MIT License**.

---

**© 2025 Project Management System – Full Stack MERN Application**
