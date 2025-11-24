# Educational Math Simulations Platform

## Overview

This is an educational web application that provides access to two PhET Interactive Simulations focused on teaching fractions to students. The application serves as a simple menu-based interface to two embedded math simulations:

1. **Fractions: Mixed Numbers** (Жәй бөлшектер мен аралас сандар)
2. **Fraction Matcher** (Тең бөлшектер)

The platform is designed with Kazakh language support and prioritizes clarity and accessibility for educational use. Users can navigate between a landing page menu and full-screen simulation views.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight client-side routing)
- **State Management**: TanStack Query (React Query) for server state
- **UI Components**: Shadcn/UI component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom design tokens

**Component Structure**:
- Route-based page components (`menu.tsx`, `simulation.tsx`, `not-found.tsx`)
- Reusable UI components from Shadcn/UI library
- Three main routes: landing menu, two simulation pages

**Design Philosophy**:
- Utility-focused educational interface
- Minimal distractions to keep focus on learning content
- Large touch-friendly targets for student interaction
- System font stack for performance
- Responsive design with mobile-first approach

### Backend Architecture

**Framework**: Express.js with TypeScript
- **Build Tool**: Vite for development and production builds
- **Module System**: ES Modules (ESM)
- **Development**: tsx for TypeScript execution
- **Production**: esbuild for server bundling

**Server Responsibilities**:
- Serves static HTML files for PhET simulations from `attached_assets` directory
- Provides Vite middleware integration in development
- Handles static file serving in production
- Minimal API surface - primarily a static file server

**Session Management**: Session infrastructure exists (connect-pg-simple) but is not actively used for the current feature set.

### Data Storage Solutions

**Database**: PostgreSQL via Neon serverless
- **ORM**: Drizzle ORM
- **Schema Management**: Drizzle Kit for migrations

**Current Schema**:
- Users table with id, username, password fields
- Schema is defined but not utilized in the current application flow
- In-memory storage adapter (MemStorage) used as fallback

**Design Decision**: Database infrastructure is provisioned for future authentication/user tracking features, but the current MVP focuses on unauthenticated simulation access.

### External Dependencies

**Third-Party Services**:
- **Neon Database**: Serverless PostgreSQL hosting
- **PhET Interactive Simulations**: Pre-downloaded HTML simulation files stored locally in `attached_assets/`

**Key Libraries**:
- **Radix UI**: Accessible component primitives (accordion, dialog, dropdown, etc.)
- **React Hook Form**: Form state management with Zod validation
- **Embla Carousel**: Touch-friendly carousel component
- **Lucide React**: Icon library
- **date-fns**: Date manipulation utilities

**Development Tools**:
- **Replit Plugins**: Runtime error overlay, cartographer, dev banner
- **PostCSS**: CSS processing with Tailwind and Autoprefixer

**Simulation Assets**: Two PhET simulations are stored as complete HTML files with embedded JavaScript, allowing offline operation without external API dependencies.