# The Evolution of Todo: Mastering Spec-Driven Development & Cloud-Native AI

**Created by: Ikram Alam**  
**Repository:** [The-Evolution-of-Todo-Mastering-Spec-Driven-Development-Cloud-Native-AI](https://github.com/Ikram-Alam/The-Evolution-of-Todo-Mastering-Spec-Driven-Development-Cloud-Native-AI)

A comprehensive full-stack todo application showcasing modern development practices including Spec-Driven Development (SDD), cloud-native architecture, and AI-powered features. This project demonstrates the evolution from a simple CLI tool to a sophisticated web application with advanced task management capabilities.

## 🚀 Project Vision

This project represents the complete journey of building a todo application using:
- **Spec-Driven Development (SDD)** methodology
- **Multi-phase evolution** from CLI to full-stack web app
- **Cloud-native architecture** with containerization
- **Modern tech stack** with FastAPI backend and Next.js frontend
- **Advanced features** for professional task management

## ✨ Features

- **🔐 Authentication**: Secure JWT-based authentication with signup/signin
- **📋 Task Management**: Create, read, update, delete, and toggle completion of tasks
- **🎯 Advanced Features**: Due dates, priorities, tags, recurrence patterns, and notifications
- **⚙️ User Preferences**: Customizable settings and themes
- **📱 Responsive UI**: Modern UI with shadcn/ui components
- **🏗️ Spec-Driven Development**: Complete specifications and documentation
- **🐳 Containerized Deployment**: Docker and Docker Compose ready

## Prerequisites

- Docker and Docker Compose
- Node.js (for local development)
- Python 3.12 (for local development)

## Running with Docker Compose (Recommended)

1. Navigate to the project root directory:
   ```bash
   cd Hackathon-II---Todo-Spec-Driven-Development
   ```

2. Start the application:
   ```bash
   docker-compose up --build
   ```

3. Access the applications:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8000

## Local Development Setup

### Backend (FastAPI)

1. Navigate to the backend directory:
   ```bash
   cd Phase 2 Full Stack ToDo_App/backend
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set up environment variables (copy `.env.example` to `.env` and update values)

4. Run the application:
   ```bash
   uvicorn main:app --reload
   ```

### Frontend (Next.js)

1. Navigate to the frontend directory:
   ```bash
   cd Phase 2 Full Stack ToDo_App/frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables in `.env.local`:
   ```
   NEXT_PUBLIC_API_URL=http://localhost:8000
   ```

4. Run the application:
   ```bash
   npm run dev
   ```

## API Endpoints

### Authentication
- `POST /api/auth/signup` - User registration
- `POST /api/auth/signin` - User login
- `GET /api/auth/me` - Get current user info

### Tasks
- `GET /api/{user_id}/tasks` - Get all tasks for a user
- `POST /api/{user_id}/tasks` - Create a new task
- `GET /api/{user_id}/tasks/{task_id}` - Get a specific task
- `PUT /api/{user_id}/tasks/{task_id}` - Update a task
- `PATCH /api/{user_id}/tasks/{task_id}/complete` - Toggle task completion
- `DELETE /api/{user_id}/tasks/{task_id}` - Delete a task

## Troubleshooting

- If you encounter CORS issues, ensure the `CORS_ORIGINS` environment variable includes your frontend URL
- If authentication fails, check that JWT_SECRET is consistent between frontend and backend
- For database issues, verify that PostgreSQL is running and accessible

## 📊 Project Structure

This project follows a multi-phase development approach:

```
📦 Project Root
├── 📁 Phase 1 Todo In-Memory Python Console App/  # CLI implementation
├── 📁 Phase 2 Full Stack Todo/                     # Web application
├── 📁 specs/                                       # Complete specifications
├── 📁 history/                                     # Development history & prompts
├── 🐳 docker-compose.yml                          # Container orchestration
├── 🧪 test_api.py                                 # API testing script
└── 📋 README.md                                   # This file
```

## 🧪 Testing

To test the API functionality, run the test script:
```bash
python test_api.py
```

## 👨‍💻 Author

**Ikram Alam**
- GitHub: [@Ikram-Alam](https://github.com/Ikram-Alam)
- Project: [The Evolution of Todo](https://github.com/Ikram-Alam/The-Evolution-of-Todo-Mastering-Spec-Driven-Development-Cloud-Native-AI)

## 🤝 Contributing

This project demonstrates Spec-Driven Development methodology. Contributions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Follow the SDD process documented in `/specs`
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ **Star this repository** if you found it helpful!

*Built with ❤️ using Spec-Driven Development*