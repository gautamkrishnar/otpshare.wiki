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
- **SQLite** - Database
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
                  │
┌─────────────────┴───────────────────────────────────────────────┐
│                        SQLite Database                           │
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

## Related Documentation

- [Development Setup](Development-Setup) - Set up local environment
- [Adding Vendor Integrations](Adding-Vendor-Integrations) - Create parsers
- [Contributing Guide](Contributing) - Contribution guidelines