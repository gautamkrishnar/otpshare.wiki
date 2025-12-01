# Development Setup

This guide will help you set up a local development environment for OTP Manager.

## Prerequisites

### Required Software

- **Node.js** >= 20.11.0
  - Download from [nodejs.org](https://nodejs.org/)
  - Or use [nvm](https://github.com/nvm-sh/nvm) for version management
- **Yarn** 4.0.2 (managed via corepack)
  - Included with Node.js 16.10+
  - No separate installation needed
- **Git** for version control

### Recommended Tools

- **Code Editor**: VS Code, WebStorm, or your preferred editor
- **Database Client**: DBeaver, TablePlus, or pgAdmin (for PostgreSQL inspection)
- **API Client**: Postman, Insomnia, or Thunder Client (for API testing)

## Initial Setup

### 1. Clone the Repository

```bash
# Clone via HTTPS
git clone https://github.com/gautamkrishnar/otpshare.git

# Or clone via SSH
git clone git@github.com:gautamkrishnar/otpshare.git

cd otpshare
```

### 2. Enable Corepack

Corepack manages the Yarn version automatically.

```bash
corepack enable
```

If you encounter permission issues:

```bash
# On macOS/Linux with nvm
corepack enable

# On macOS/Linux without nvm (may need sudo)
sudo corepack enable

# On Windows (as Administrator)
corepack enable
```

### 3. Install Dependencies

```bash
yarn install
```

This installs dependencies for all workspaces (frontend, backend, shared).

### 4. Build Shared Types

The shared workspace contains TypeScript types used by both frontend and backend.

```bash
yarn workspace @otpshare/shared build
```

### 5. Configure Environment

Create environment configuration:

```bash
cp .env.example .env
```

Edit `.env` with your settings:

```bash
# Server Configuration
PORT=3001
NODE_ENV=development

# Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_NAME=otpshare
DB_USER=postgres
DB_PASSWORD=your_password_here

# JWT Configuration
JWT_SECRET=your-development-jwt-secret-change-this
JWT_EXPIRES_IN=7d

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:5173

# File Upload
MAX_FILE_SIZE=10485760
UPLOAD_DIR=./uploads
```

### 6. Set Up Database

#### Option A: Using Docker/Podman (Recommended)

```bash
# Using Podman
podman run -d \
  --name otpshare-postgres \
  -e POSTGRES_PASSWORD=your_password_here \
  -e POSTGRES_DB=otpshare \
  -p 5432:5432 \
  postgres:16-alpine

# Or using Docker
docker run -d \
  --name otpshare-postgres \
  -e POSTGRES_PASSWORD=your_password_here \
  -e POSTGRES_DB=otpshare \
  -p 5432:5432 \
  postgres:16-alpine
```

#### Option B: Local PostgreSQL Installation

Install PostgreSQL 16+ locally and create a database:

```sql
CREATE DATABASE otpshare;
```

### 7. Run Database Migrations

The backend automatically runs migrations on startup, but you can run them manually:

```bash
yarn workspace @otpshare/backend migrate
```

## Running the Development Server

### Start Everything

```bash
yarn dev
```

This starts both frontend and backend in development mode with hot reload.

### Access the Application

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3001
- **API Health Check**: http://localhost:3001/health

### Start Individual Services

If you need to run services separately:

```bash
# Frontend only
yarn workspace @otpshare/frontend dev

# Backend only
yarn workspace @otpshare/backend dev
```

## Project Structure

```
otpshare/
├── packages/
│   ├── frontend/          # React frontend application
│   │   ├── src/
│   │   │   ├── components/    # React components
│   │   │   ├── hooks/         # Custom React hooks
│   │   │   ├── services/      # API services
│   │   │   ├── types/         # TypeScript types
│   │   │   └── utils/         # Utility functions
│   │   ├── public/            # Static assets
│   │   └── package.json
│   │
│   ├── backend/           # Express backend application
│   │   ├── src/
│   │   │   ├── controllers/   # Request handlers
│   │   │   ├── middleware/    # Express middleware
│   │   │   ├── models/        # Database models
│   │   │   ├── routes/        # API routes
│   │   │   ├── services/      # Business logic
│   │   │   ├── parsers/       # Vendor file parsers
│   │   │   └── utils/         # Utility functions
│   │   └── package.json
│   │
│   └── shared/            # Shared types and utilities
│       ├── src/
│       │   └── types/         # Shared TypeScript types
│       └── package.json
│
├── wiki/                  # Documentation
├── .env.example           # Environment template
├── package.json           # Root package.json
└── yarn.lock              # Dependency lock file
```

## Development Workflow

### Making Changes

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Edit code in the appropriate workspace
   - Frontend: `packages/frontend/`
   - Backend: `packages/backend/`
   - Shared types: `packages/shared/`

3. **Test your changes**
   - Frontend hot-reloads automatically
   - Backend restarts on file changes (via nodemon)
   - Test in the browser at http://localhost:5173

4. **Check code quality**
   ```bash
   # Run linting
   yarn lint

   # Format code
   yarn format

   # Type checking
   yarn build

   # Run all checks
   yarn check
   ```

### Code Quality Tools

The project uses:

- **Biome** for linting and formatting
- **TypeScript** for type checking
- **Husky** for Git hooks
- **Prettier** for consistent formatting

### Working with the Database

#### View Data

```bash
# Connect to the database
psql -h localhost -U postgres -d otpshare

# Common queries
\dt                           # List tables
SELECT * FROM users;          # View users
SELECT * FROM otps;           # View OTPs
SELECT * FROM otp_usage_logs; # View usage logs
```

#### Reset Database

```bash
# Drop and recreate database
yarn workspace @otpshare/backend db:reset

# Or manually
dropdb otpshare
createdb otpshare
yarn workspace @otpshare/backend migrate
```

### Debugging

#### Frontend Debugging

- Use browser DevTools (F12)
- React DevTools extension recommended
- Check console for errors and logs

#### Backend Debugging

Add breakpoints in VS Code:

1. Create `.vscode/launch.json`:
   ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "type": "node",
         "request": "attach",
         "name": "Attach to Backend",
         "port": 9229,
         "restart": true,
         "skipFiles": ["<node_internals>/**"]
       }
     ]
   }
   ```

2. Start backend with debugging:
   ```bash
   yarn workspace @otpshare/backend dev:debug
   ```

3. Attach debugger in VS Code (F5)

## Common Tasks

### Adding Dependencies

```bash
# Add to frontend
yarn workspace @otpshare/frontend add package-name

# Add to backend
yarn workspace @otpshare/backend add package-name

# Add dev dependency
yarn workspace @otpshare/frontend add -D package-name
```

### Updating Dependencies

```bash
# Update all dependencies
yarn upgrade-interactive

# Update specific package
yarn workspace @otpshare/frontend upgrade package-name
```

### Running Tests

```bash
# Run all tests
yarn test

# Run frontend tests
yarn workspace @otpshare/frontend test

# Run backend tests
yarn workspace @otpshare/backend test

# Run tests in watch mode
yarn workspace @otpshare/frontend test:watch
```

### Building for Production

```bash
# Build all packages
yarn build

# Build specific workspace
yarn workspace @otpshare/frontend build
yarn workspace @otpshare/backend build
```

## Troubleshooting

### Port Already in Use

If ports 3001 or 5173 are already in use:

```bash
# Change in .env
PORT=3002

# Or kill the process
# macOS/Linux
lsof -ti:3001 | xargs kill -9

# Windows
netstat -ano | findstr :3001
taskkill /PID <PID> /F
```

### Database Connection Errors

- Verify PostgreSQL is running
- Check credentials in `.env`
- Ensure database exists: `createdb otpshare`
- Check PostgreSQL logs for errors

### Module Not Found Errors

```bash
# Clean and reinstall
rm -rf node_modules
rm -rf packages/*/node_modules
yarn cache clean
yarn install

# Rebuild shared package
yarn workspace @otpshare/shared build
```

### Type Errors After Updating Shared Types

```bash
# Rebuild shared package
yarn workspace @otpshare/shared build

# Restart TypeScript server in VS Code
# Command Palette (Cmd/Ctrl+Shift+P) > TypeScript: Restart TS Server
```

## Next Steps

- [Architecture Overview](Architecture-Overview) - Understand the system design
- [Contributing Guide](Contributing) - Contribution guidelines
- [Adding Vendor Integrations](Adding-Vendor-Integrations) - Create new parsers

## Getting Help

- Check existing [GitHub Issues](https://github.com/gautamkrishnar/otpshare/issues)
- Ask in [GitHub Discussions](https://github.com/gautamkrishnar/otpshare/discussions)
- Review the [Contributing Guide](Contributing)