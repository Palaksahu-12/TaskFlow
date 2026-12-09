# TaskFlow – Project Management Application

TaskFlow is a MERN stack-based project management web application designed to help users organize, manage, and track their projects efficiently. It provides a centralized platform where users can manage their projects through a simple and user-friendly interface.

##  Features

- **User Authentication:** User registration and login.
- **Secure Authentication:** JWT-based authentication.
- **Protected Routes:** Restricts access to authenticated users.
- **Project Management:** Create, view, update, and delete projects.
- **Dashboard:** Centralized interface for managing projects.
- **Database Integration:** MongoDB for storing user and project information.
- **RESTful APIs:** Backend APIs built using Node.js and Express.js.

##  Tech Stack

**Frontend**
- React.js
- JavaScript
- CSS
- Axios

**Backend**
- Node.js
- Express.js
- JWT Authentication
- bcrypt.js

**Database**
- MongoDB
- Mongoose

**Tools**
- Git & GitHub
- Postman
- VS Code

##  Project Structure

```text
TaskFlow/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── .env
│   └── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
└── README.md
```

*Note: The folder structure above is illustrative. Update it to match the actual project structure.*

##  Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Palaksahu-12/TaskFlow.git
```

### 2. Navigate to the Project

```bash
cd TaskFlow
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Replace the placeholder values with your actual MongoDB connection string and a secure JWT secret.

### 5. Start the Backend

```bash
npm start
```

### 6. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

### 7. Start the Frontend

```bash
npm run dev
```

The application will run at the local URL provided by Vite, usually:

```text
http://localhost:5173
```

##  Authentication

TaskFlow uses JSON Web Tokens (JWT) for authentication. Protected backend routes require valid authentication before allowing access to restricted resources.

##  Project Management

Users can manage their projects using CRUD operations:

- **Create:** Add new projects.
- **Read:** View existing projects.
- **Update:** Modify project information.
- **Delete:** Remove projects.

##  Future Enhancements

- Task creation and assignment.
- Project progress tracking.
- Task deadlines and priority management.
- Team collaboration.
- Notifications and reminders.
- Improved dashboard analytics.

##  Developer

**Palak Sahu**

B.Tech – Computer Science and Engineering  
Medi-Caps University, Indore

- GitHub: https://github.com/Palaksahu-12
- LinkedIn: https://www.linkedin.com/in/palak-sahu-b7084b320/

---

⭐ If you find this project interesting, consider giving the repository a star!
