# Architecture Overview

This document provides a high-level overview of OTP Manager's architecture, technology stack, and design decisions.

## Technology Stack

### Frontend
- **React 18** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **PatternFly React** - UI component library
- **React Router** - Client-side routing
- **TanStack Query** - Server state management
- **Formik** - Form handling

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **TypeScript** - Type safety
- **PostgreSQL** - Database
- **node-postgres (pg)** - PostgreSQL client
- **bcrypt** - Password hashing
- **jsonwebtoken** - JWT authentication
- **multer** - File upload handling
- **pdf-parse** - PDF parsing for vendor integrations

### Development Tools
- **Biome** - Linting and formatting
- **Yarn 4** - Package manager (workspace support)
- **Husky** - Git hooks
- **corepack** - Package manager version management

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                           Client Browser                         │
│                         (React Frontend)                         │
└─────────────────┬───────────────────────────────────────────────┘
                  │ HTTP/REST API
                  │ (JSON)
┌─────────────────┴───────────────────────────────────────────────┐
│                        Express Backend                           │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐   │
│  │    Routes    │──│ Controllers  │──│    Services        │   │
│  └──────────────┘  └──────────────┘  └────────────────────┘   │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐   │
│  │ Middleware   │  │   Parsers    │  │    Models          │   │
│  └──────────────┘  └──────────────┘  └────────────────────┘   │
└─────────────────┬───────────────────────────────────────────────┘
                  │ SQL Queries
                  │ (pg client)
┌─────────────────┴───────────────────────────────────────────────┐
│                       PostgreSQL Database                        │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐   │
│  │    users     │  │     otps     │  │  otp_usage_logs    │   │
│  └──────────────┘  └──────────────┘  └────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

## Monorepo Structure

OTP Manager uses Yarn workspaces to manage a monorepo:

```
otpshare/
├── packages/
│   ├── frontend/    # React application
│   ├── backend/     # Express API server
│   └── shared/      # Shared TypeScript types
```

### Workspace Benefits

- **Shared Types**: Common types across frontend/backend
- **Unified Dependencies**: Single `yarn.lock` for consistency
- **Cross-workspace Scripts**: Run commands across all packages
- **Simplified Development**: One repository for the entire stack

## Frontend Architecture

### Component Structure

```
src/
├── components/
│   ├── AdminPage/           # Admin dashboard and tabs
│   │   ├── OTPManagementTab/
│   │   ├── UserManagementTab/
│   │   └── SettingsTab/
│   ├── DashboardPage/       # End-user dashboard
│   ├── LoginPage/           # Authentication
│   └── shared/              # Reusable components
├── hooks/
│   ├── useAuth.ts           # Authentication hook
│   ├── useOTPQueries.ts     # OTP data queries
│   └── useUserQueries.ts    # User data queries
├── services/
│   └── api.ts               # API client configuration
└── App.tsx                  # Root component with routing
```

### State Management Strategy

- **Server State**: TanStack Query (React Query)
  - Automatic caching and background refetching
  - Optimistic updates
  - Loading and error states
  - Used for: OTPs, users, settings

- **Authentication State**: Custom `useAuth` hook with Context API
  - JWT token management
  - User session persistence (localStorage)
  - Role-based access control

- **UI State**: React component state (`useState`)
  - Modal open/close states
  - Form inputs
  - Sidebar toggle

### Routing Strategy

```typescript
/login          → LoginPage (public)
/dashboard      → DashboardPage (authenticated users)
/admin          → AdminPage (admin only)
  ├── /admin#otps      → OTP Management tab
  ├── /admin#users     → User Management tab
  └── /admin#settings  → Settings tab
```

Client-side routing with route guards:
- `PublicRoute`: Redirects authenticated users
- `PrivateRoute`: Requires authentication
- `PrivateRoute (adminOnly)`: Requires admin role

## Backend Architecture

### Layered Architecture

```
Request Flow:
Client → Route → Middleware → Controller → Service → Model → Database
                    ↓
              Authentication
              Validation
              Error Handling
```

#### Layer Responsibilities

1. **Routes** (`src/routes/`)
   - Define API endpoints
   - Map HTTP methods to controllers
   - Apply middleware

2. **Middleware** (`src/middleware/`)
   - `auth.ts`: JWT authentication
   - `validate.ts`: Request validation
   - `errorHandler.ts`: Global error handling
   - `upload.ts`: File upload handling

3. **Controllers** (`src/controllers/`)
   - Handle HTTP requests/responses
   - Input validation
   - Call service layer
   - Return appropriate status codes

4. **Services** (`src/services/`)
   - Business logic
   - Database operations
   - External integrations
   - Transaction management

5. **Models** (`src/models/`)
   - Database table definitions
   - Type definitions
   - SQL query builders

6. **Parsers** (`src/parsers/`)
   - Vendor-specific file parsing
   - PDF/CSV/Excel parsing
   - Code extraction logic

### API Design

RESTful API with consistent patterns:

```
Authentication:
POST   /api/auth/login              # Login
POST   /api/auth/logout             # Logout
POST   /api/auth/change-password    # Change password

OTPs:
GET    /api/otps                    # List OTPs (admin)
GET    /api/otps/available          # Get available OTP (user)
POST   /api/otps/import             # Import OTPs (admin)
POST   /api/otps/mark-used/:id      # Mark OTP as used
DELETE /api/otps/:id                # Delete OTP (admin)
DELETE /api/otps/bulk               # Bulk delete (admin)

Users:
GET    /api/users                   # List users (admin)
POST   /api/users                   # Create user (admin)
PUT    /api/users/:id               # Update user (admin)
DELETE /api/users/:id               # Delete user (admin)

Settings:
GET    /api/settings                # Get settings (admin)
PUT    /api/settings                # Update settings (admin)
```

### Authentication & Authorization

#### JWT-Based Authentication

```typescript
// Login flow
1. User submits credentials
2. Backend validates username/password
3. Generate JWT token with payload:
   {
     userId: number,
     username: string,
     isAdmin: boolean
   }
4. Return token to client
5. Client stores token in localStorage
6. Client includes token in Authorization header
```

#### Role-Based Access Control

Two roles:
- **User**: Can view and use available OTPs
- **Admin**: Full access to manage OTPs, users, and settings

Implemented via:
- Database: `users.is_admin` boolean field
- JWT: `isAdmin` claim in token
- Middleware: `requireAuth`, `requireAdmin`
- Frontend: Route guards, conditional UI rendering

### Database Schema

```sql
-- Users table
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  is_admin BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- OTPs table
CREATE TABLE otps (
  id SERIAL PRIMARY KEY,
  code VARCHAR(255) UNIQUE NOT NULL,
  status VARCHAR(20) DEFAULT 'available', -- available, used
  imported_by INTEGER REFERENCES users(id),
  imported_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  used_at TIMESTAMP,
  used_by INTEGER REFERENCES users(id)
);

-- OTP usage logs
CREATE TABLE otp_usage_logs (
  id SERIAL PRIMARY KEY,
  otp_id INTEGER REFERENCES otps(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id),
  action VARCHAR(50), -- marked_used, deleted, imported
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Settings table
CREATE TABLE settings (
  key VARCHAR(100) PRIMARY KEY,
  value TEXT,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_by INTEGER REFERENCES users(id)
);
```

### Vendor Parser Framework

Extensible architecture for adding vendor integrations:

```typescript
// Base parser interface
interface VendorParser {
  vendor: string;
  parse(file: Buffer): Promise<string[]>;
  validate(codes: string[]): boolean;
}

// Example: TP-Link Omada parser
class OmadaParser implements VendorParser {
  vendor = 'tp-link-omada';

  async parse(pdfBuffer: Buffer): Promise<string[]> {
    // Extract text from PDF
    // Parse voucher codes
    // Return array of codes
  }

  validate(codes: string[]): boolean {
    // Validate code format
    // Check for duplicates
  }
}
```

Parsers are registered in `src/parsers/index.ts` and selected based on user's vendor choice.

## Security Considerations

### Password Security
- Passwords hashed with bcrypt (salt rounds: 10)
- Never stored or logged in plain text
- Password change requires current password verification

### JWT Security
- Tokens signed with secret key (configurable via `JWT_SECRET`)
- Token expiration (default: 7 days)
- Tokens validated on every protected route
- No refresh tokens (yet) - user must re-login on expiration

### Input Validation
- Request validation middleware
- SQL injection prevention (parameterized queries)
- XSS prevention (React escapes by default)
- File upload restrictions (size limits, type checking)

### CORS Configuration
- Configurable via `FRONTEND_URL` environment variable
- Restricts API access to specified origin(s)
- Credentials allowed for authenticated requests

## Performance Optimization

### Frontend
- Code splitting with React.lazy (planned)
- TanStack Query caching reduces API calls
- Optimistic updates for better UX
- Virtualized tables for large datasets (planned)

### Backend
- Database connection pooling (pg)
- Indexed columns (username, code)
- Bulk operations for imports/deletes
- Streaming for large file uploads

### Database
- Indexes on frequently queried columns
- Foreign key constraints for referential integrity
- Triggers for updated_at timestamps
- Efficient joins with proper indexes

## Deployment Architecture

### Production Deployment

```
                   ┌─────────────┐
                   │   Reverse   │
Internet ────────► │    Proxy    │
                   │ (Nginx/etc) │
                   └──────┬──────┘
                          │
          ┌───────────────┴───────────────┐
          │                               │
    ┌─────▼─────┐                  ┌──────▼──────┐
    │  Frontend │                  │   Backend   │
    │   (Vite   │                  │  (Express)  │
    │   build)  │                  │             │
    └───────────┘                  └──────┬──────┘
                                          │
                                   ┌──────▼──────┐
                                   │  PostgreSQL │
                                   │   Database  │
                                   └─────────────┘
```

### Container Deployment

Uses multi-stage Docker build:

1. **Builder Stage**: Build frontend and backend
2. **Production Stage**: Copy build artifacts, run application
3. **Single Container**: Frontend served by Express static middleware

Environment variables control configuration in production.

## Future Architecture Plans

### Planned Improvements

1. **Microservices** (if needed at scale)
   - Separate parser service
   - Separate notification service

2. **Real-time Updates**
   - WebSocket integration
   - Live OTP status updates

3. **Caching Layer**
   - Redis for session storage
   - Cache frequently accessed data

4. **Background Jobs**
   - Queue for large imports
   - Scheduled cleanup tasks

5. **API Improvements**
   - GraphQL API option
   - REST API versioning
   - Rate limiting

6. **Database**
   - Read replicas for scaling
   - Backup automation
   - Partitioning for large tables

## Related Documentation

- [Development Setup](Development-Setup) - Set up local environment
- [Adding Vendor Integrations](Adding-Vendor-Integrations) - Create parsers
- [Contributing Guide](Contributing) - Contribution guidelines