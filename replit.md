# Student Management System

## Overview

A comprehensive web-based Student Management System designed for educational institutions to efficiently manage student records, staff information, fee tracking, and academic details. Built with a modern full-stack architecture using React, Express, and PostgreSQL with Drizzle ORM.

The system provides intuitive interfaces for:
- Student record management with detailed personal, parent/guardian, and fee information
- Staff management with professional details and salary tracking
- Dashboard analytics with real-time statistics
- Search and filter capabilities across all entities
- Responsive Material Design 3 interface optimized for data-dense administrative workflows

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System:**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server with hot module replacement
- Wouter for lightweight client-side routing (instead of React Router)

**UI Component Strategy:**
- Shadcn/ui component library (New York variant) built on Radix UI primitives
- Material Design 3 principles for consistency in data-heavy administrative interfaces
- Tailwind CSS for utility-first styling with custom design tokens
- CSS variables for theming support (light/dark mode ready)
- Custom color palette optimized for educational institution branding (deep blue primary, teal secondary)

**State Management:**
- TanStack Query (React Query) for server state management, caching, and data synchronization
- React Hook Form with Zod resolvers for form state and validation
- No global client state management (relies on server state patterns)

**Form Handling:**
- React Hook Form for performant form management with minimal re-renders
- Zod schema validation shared between client and server via `@shared/schema`
- Hookform resolvers bridge Zod schemas to form validation

### Backend Architecture

**Server Framework:**
- Express.js with TypeScript for RESTful API endpoints
- Custom middleware for request logging and JSON body parsing
- Modular route registration pattern separating concerns

**API Design:**
- RESTful endpoints following resource-based URL patterns (`/api/students`, `/api/staff`, `/api/dashboard/stats`)
- Search functionality via query parameters
- Standard HTTP status codes (200, 201, 404, 500)
- JSON request/response format throughout

**Data Access Layer:**
- Storage abstraction interface (`IStorage`) for testability and flexibility
- `DatabaseStorage` implementation handling all database operations
- Drizzle ORM queries with type-safe database access
- Support for filtering via `ilike` for case-insensitive search

**Database Schema Design:**
- Students table: Comprehensive fields including personal details, parent/guardian information, fee tracking (total fees, fees paid, scholarship amounts), and academic information (roll number, branch, year)
- Staff table: Professional details including employee ID, department, designation, qualification, experience, and salary information
- Auto-incrementing integer primary keys
- Date fields for DOB, joining dates, and creation timestamps
- Decimal precision for financial data (fees, salaries)
- Unique constraints on roll numbers and employee IDs

### External Dependencies

**Database:**
- PostgreSQL via Neon serverless driver (`@neondatabase/serverless`)
- WebSocket support for connection pooling (using `ws` package)
- Connection string from `DATABASE_URL` environment variable
- Drizzle Kit for schema migrations in `./migrations` directory

**UI Component Libraries:**
- Radix UI primitives for accessible, unstyled components (dialogs, dropdowns, forms, etc.)
- Embla Carousel for carousel functionality
- Lucide React for consistent icon system
- Class Variance Authority (CVA) for component variant management

**Styling & Design:**
- Tailwind CSS with custom configuration
- PostCSS for CSS processing with autoprefixer
- Custom border radius values (9px, 6px, 3px for lg/md/sm)
- Extended color system with status colors (paid/pending/overdue/scholarship)

**Development Tools:**
- Replit-specific plugins for error overlays and development banners
- TSX for running TypeScript server in development
- ESBuild for production server bundling
- TypeScript path aliases for clean imports (`@/`, `@shared/`)

**Validation & Type Safety:**
- Zod for runtime validation and schema definition
- Drizzle-Zod for automatic schema generation from database models
- Shared schema definitions between client and server ensuring data contract consistency

**Date Handling:**
- date-fns library for date formatting and manipulation

**Session Management:**
- Express session handling prepared (connect-pg-simple for PostgreSQL session store)