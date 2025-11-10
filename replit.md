# DataViz AI - Dashboard Builder

## Overview

DataViz AI is a developer-focused data dashboard builder with AI-powered capabilities for creating custom dashboards and reports. The application allows users to upload Excel files, manage records, and visualize data through a drag-and-drop interface. It features Arabic language support (RTL layout) and is built as a full-stack web application with a focus on data management and visualization.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with TypeScript, using Vite as the build tool and development server.

**Routing**: Wouter for client-side routing, providing a lightweight alternative to React Router.

**UI Component System**: Shadcn/ui components built on Radix UI primitives, following the "New York" style variant. The design system implements a Fluent Design-inspired approach with influences from Linear, Retool, and Grafana, prioritizing data-first layouts with efficient workflows.

**Styling**: Tailwind CSS with custom CSS variables for theming. Supports both light and dark modes through a context-based theme provider. The configuration uses a neutral base color with extensive customization for borders, backgrounds, and interactive states.

**State Management**: TanStack Query (React Query) v5 for server state management, handling data fetching, caching, and synchronization. Local component state uses React hooks.

**Form Handling**: React Hook Form with Zod for schema validation via @hookform/resolvers.

**Design Rationale**: The component architecture separates presentational components (DataTable, MetricCard, StatsCards) from container components (Home page). This allows for reusable, testable UI elements that can be composed into complex layouts. The use of shadcn/ui provides consistency while maintaining flexibility for customization.

### Backend Architecture

**Server Framework**: Express.js running on Node.js with TypeScript.

**API Structure**: RESTful API with endpoints organized in `server/routes.ts`. Key endpoints include:
- `/api/records` - CRUD operations for data records
- `/api/records/page-omar` - Filtered records by page (Omar)
- `/api/records/page-mohammed` - Filtered records by page (Mohammed)
- `/api/records/search` - Search functionality

**File Upload Handling**: Multer middleware for processing Excel file uploads with a 10MB file size limit, using in-memory storage.

**Excel Processing**: XLSX library for parsing Excel files and converting data to JSON format.

**Development Server**: Custom Vite integration in development mode with HMR (Hot Module Replacement) support. In production, serves static assets from the built frontend.

**Error Handling**: Centralized error handling with try-catch blocks in route handlers, returning appropriate HTTP status codes and error messages.

**Design Rationale**: Express provides a minimal, unopinionated foundation that allows for flexibility in API design. The separation of routes from the main server file promotes maintainability. Multer's memory storage is chosen for simplicity, though disk storage could be considered for larger file handling requirements in production.

### Data Storage

**ORM**: Drizzle ORM for type-safe database operations with PostgreSQL.

**Database Schemas**:
- `records` table: Stores data records with fields for name, master_number, page_omar, page_mohammed, job, and source
- `users` table: User authentication with username and password fields

**In-Memory Fallback**: A MemStorage class provides an in-memory implementation of the storage interface for development/testing purposes, using Map data structures.

**Schema Validation**: Drizzle-Zod integration generates Zod schemas from database table definitions, ensuring type safety from database to API layer.

**Design Rationale**: Drizzle ORM was chosen for its TypeScript-first approach and minimal abstraction over SQL. The dual storage implementation (database + in-memory) provides flexibility for different deployment scenarios. PostgreSQL offers robust data integrity and query capabilities needed for dashboard analytics.

### External Dependencies

**Database**: Neon Serverless PostgreSQL (@neondatabase/serverless) - A serverless PostgreSQL solution with WebSocket support for connection pooling.

**Session Management**: connect-pg-simple for PostgreSQL-backed session storage (prepared for authentication features).

**Development Tools**:
- Replit-specific plugins (@replit/vite-plugin-*) for development environment integration
- ESBuild for production server bundling
- Drizzle Kit for database migrations

**UI Libraries**:
- Radix UI primitives for accessible, unstyled components
- Lucide React for icons
- cmdk for command palette interface
- class-variance-authority for variant-based component styling
- date-fns for date manipulation

**Design Rationale**: Neon Serverless was selected for its developer-friendly serverless PostgreSQL offering with automatic scaling. Radix UI primitives ensure accessibility compliance while allowing complete style customization. The extensive use of type-safe libraries (TypeScript, Zod, Drizzle) creates a robust development experience with early error detection.