# Overview

Moniq Learn is a Duolingo-style learning platform for the stock market, built as a production-ready MVP web application. The platform gamifies financial education through interactive lessons, tracks, and modules covering topics like technical analysis, options basics, and risk psychology. Users progress through bite-sized lessons with various exercise types (multiple choice, short answer, matching pairs) while earning XP, maintaining streaks, and competing on leaderboards.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript using Vite for fast development and building
- **UI Components**: Radix UI primitives with shadcn/ui component library for consistent design
- **Styling**: TailwindCSS with CSS variables for theming and responsive design
- **State Management**: 
  - React Query for server state management and caching
  - React Hook Form for form state and validation
  - React Context for authentication state
- **Routing**: Wouter for lightweight client-side routing
- **Build Tool**: Vite with ESM modules, optimized for development speed

## Backend Architecture
- **Runtime**: Node.js with Express server using TypeScript
- **Authentication**: Passport.js with local strategy using scrypt for password hashing
- **Session Management**: Express sessions with PostgreSQL session store
- **API Design**: RESTful endpoints with JSON responses
- **Security**: 
  - CORS configuration for frontend origin
  - HTTP-only cookies for session management
  - Input validation with Zod schemas
- **File Structure**: Modular route handlers with separation of concerns

## Database Design
- **Primary Database**: PostgreSQL using Neon serverless database
- **ORM**: Drizzle ORM for type-safe database operations
- **Schema Design**:
  - Users table with gamification fields (XP, level, streaks, gems)
  - Learning content hierarchy: Tracks → Modules → Lessons → Exercises
  - Progress tracking through attempts and XP events
  - Badge system for achievements
  - Leaderboard support with weekly rankings
- **Connection**: Connection pooling with @neondatabase/serverless

## Gamification System
- **XP and Leveling**: Users earn experience points for completing lessons and exercises
- **Streak System**: Daily activity tracking with streak freeze mechanics
- **Badge System**: Achievement system with various badge types and criteria
- **Leaderboards**: Weekly competitive rankings based on XP earned
- **Progress Tracking**: Detailed attempt history and lesson completion status

## Authentication & Authorization
- **Strategy**: Session-based authentication with Passport.js
- **Password Security**: Scrypt hashing with salt for secure password storage
- **Session Storage**: PostgreSQL-backed sessions using connect-pg-simple
- **Role-based Access**: User and Admin roles with protected routes
- **Frontend Protection**: Protected route components with authentication checks

## Content Management
- **Learning Tracks**: Structured courses like "Foundations", "Technical Analysis", "Options Basics"
- **Exercise Types**: Multiple choice (single/multi), short answer, matching pairs, ordering steps
- **Progress Tracking**: User attempts stored with scores and completion status
- **Admin Interface**: Content creation and management tools for tracks, modules, lessons, and exercises

## Development Tooling
- **Type Safety**: Shared TypeScript schemas between frontend and backend
- **Development Server**: Vite dev server with HMR and Express API proxy
- **Build Process**: Separate builds for client (Vite) and server (esbuild)
- **Code Quality**: ESLint and Prettier configuration
- **Path Mapping**: Absolute imports using TypeScript path mapping

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL database for production
- **Connection Pool**: @neondatabase/serverless for optimized connections
- **Session Store**: connect-pg-simple for PostgreSQL session storage

## UI and Styling
- **Radix UI**: Comprehensive set of unstyled, accessible UI primitives
- **TailwindCSS**: Utility-first CSS framework with custom design tokens
- **Lucide React**: Icon library for consistent iconography
- **Class Variance Authority**: Type-safe variant API for component styling

## Authentication & Security
- **Passport.js**: Authentication middleware with local strategy
- **bcrypt**: Password hashing (though scrypt is used in implementation)
- **Express Session**: Session management middleware
- **CORS**: Cross-origin resource sharing configuration

## Development Dependencies
- **Vite**: Frontend build tool and development server
- **TypeScript**: Type safety across the entire application
- **Drizzle Kit**: Database migration and schema management tools
- **React Hook Form**: Form state management with validation
- **Zod**: Runtime type validation and schema definition

## Payment Integration (Stub Ready)
- **Stripe**: Payment processing with React Stripe.js components
- **Test Mode**: Development-ready payment infrastructure

## Planned Integrations
- **Email Service**: Nodemailer setup for transactional emails
- **Google OAuth**: Alternative authentication method (currently stubbed)
- **Real-time Features**: WebSocket support for live competitions and updates