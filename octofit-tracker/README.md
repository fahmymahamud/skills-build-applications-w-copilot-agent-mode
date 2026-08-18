# OctoFit Tracker

A modern multi-tier fitness tracking application built with React 19, Node.js/Express, and MongoDB.

## Architecture

The application consists of three main components:

### Frontend (React 19 + Vite)
- **Port**: 5173
- **Framework**: React 19 with TypeScript
- **Build Tool**: Vite
- **Linter**: Oxlint

### Backend (Node.js + Express + TypeScript)
- **Port**: 8000
- **Runtime**: Node.js with TypeScript
- **Framework**: Express 5
- **Database ORM**: Mongoose

### Database (MongoDB)
- **Port**: 27017
- **Data Store**: MongoDB 7.0

## Prerequisites

- Node.js 22+
- npm 11+
- Docker & Docker Compose (for containerized setup)
- MongoDB 7.0 (or use Docker Compose)

## Quick Start

### Local Development (Without Docker)

1. **Start MongoDB**:
   ```bash
   mongod --port 27017
   ```

2. **Backend Setup**:
   ```bash
   cd backend
   npm install
   cp .env.example .env
   npm run dev
   ```

3. **Frontend Setup** (in a new terminal):
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

Access the application at `http://localhost:5173`

### Docker Compose Setup

```bash
docker-compose up -d
```

This will start all three services:
- Frontend: http://localhost:5173
- Backend: http://localhost:8000
- MongoDB: localhost:27017

## Available Scripts

### Backend
- `npm run dev` - Start development server with ts-node
- `npm run build` - Compile TypeScript to JavaScript
- `npm start` - Run compiled JavaScript
- `npm test` - Run tests (not configured yet)

### Frontend
- `npm run dev` - Start Vite dev server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Lint code with Oxlint

## Environment Variables

### Backend (.env)
```
PORT=8000
MONGODB_URI=mongodb://localhost:27017/octofit
NODE_ENV=development
```

### Frontend (.env.local or .env)
```
VITE_API_URL=http://localhost:8000
```

## API Endpoints

- `GET /` - Welcome message
- `GET /health` - Health check

More endpoints will be added as the application develops.

## Database Models

Models will be defined in `backend/src/models/` directory using Mongoose schemas.

## Project Structure

```
octofit-tracker/
├── frontend/          # React 19 + Vite
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── Dockerfile
├── backend/           # Node.js + Express + TypeScript
│   ├── src/
│   │   ├── index.ts
│   │   ├── config/
│   │   ├── models/
│   │   ├── routes/
│   │   └── controllers/
│   ├── dist/
│   ├── package.json
│   ├── tsconfig.json
│   ├── Dockerfile
│   └── .env.example
├── docker-compose.yml
└── README.md
```

## Development Guidelines

1. Always use TypeScript in the backend
2. Follow ES6+ standards in the frontend
3. Use meaningful commit messages
4. Create feature branches for new development
5. Test your changes before committing

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running on port 27017
- Check `MONGODB_URI` in backend `.env` file

### Port Already in Use
- Change port in `vite.config.js` (frontend) or backend environment variables
- Or kill the process using the port: `lsof -i :PORT` then `kill -9 PID`

### Module Not Found Errors
- Run `npm install` in both frontend and backend directories
- Clear `node_modules` and `package-lock.json`, then reinstall: `rm -rf node_modules package-lock.json && npm install`

## Contributing

Follow the project structure and guidelines above when contributing.

## License

See LICENSE file for details.
