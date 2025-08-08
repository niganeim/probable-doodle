# Overview

This is a construction company website built as a single-page application showcasing construction services, particularly home building. The application is named "СтройДом" (StroyDom) and presents a professional construction company with 15+ years of experience. The site features sections for quality, beauty, reliability, projects, services, testimonials, and contact forms. It's built as a full-stack application with a React frontend and Express backend, designed to handle contact form submissions and display company information.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **React with TypeScript**: Single-page application using React 18 with TypeScript for type safety
- **Routing**: Uses wouter for lightweight client-side routing with home page and 404 handling
- **State Management**: React Query (@tanstack/react-query) for server state management and API calls
- **UI Framework**: Shadcn/ui components built on Radix UI primitives for accessible, customizable components
- **Styling**: Tailwind CSS with custom color scheme and typography using Inter, Open Sans, and Roboto Slab fonts
- **Component Structure**: Modular component architecture with separate components for each website section (hero, quality, beauty, reliability, projects, services, testimonials, contact, footer)

## Backend Architecture
- **Express.js Server**: RESTful API server with TypeScript support
- **Storage Layer**: Abstract storage interface with in-memory implementation for development
- **Middleware**: Request logging, JSON parsing, and error handling middleware
- **API Endpoints**: 
  - POST /api/contact - Contact form submission
  - GET /api/contact - Retrieve contact submissions (admin functionality)

## Data Storage Solutions
- **Database**: PostgreSQL with Drizzle ORM for database operations
- **Schema**: Defined in shared/schema.ts with users and contact_submissions tables
- **Migrations**: Drizzle migrations in dedicated migrations directory
- **Development Storage**: In-memory storage implementation for development/testing

## Form Handling & Validation
- **Schema Validation**: Zod for runtime type checking and form validation
- **Form Library**: React Hook Form with Hookform resolvers for form state management
- **Toast Notifications**: Custom toast system for user feedback on form submissions

## Build & Development
- **Build Tool**: Vite for fast development and optimized production builds
- **Development**: Hot module replacement and development server integration
- **Production**: Bundled static assets served by Express server
- **TypeScript**: Comprehensive TypeScript configuration with path aliases

# External Dependencies

## Database & ORM
- **Neon Database**: PostgreSQL serverless database (@neondatabase/serverless)
- **Drizzle ORM**: Type-safe database toolkit with PostgreSQL dialect
- **Drizzle Kit**: Database migration and schema management tools

## UI & Styling
- **Radix UI**: Comprehensive set of accessible UI primitives for all interactive components
- **Tailwind CSS**: Utility-first CSS framework with custom design system
- **Lucide React**: Icon library for consistent iconography
- **Class Variance Authority**: Type-safe variant API for component styling
- **React Icons**: Additional icons (specifically SiVk for VK social media)

## Development Tools
- **Replit Integration**: Vite plugins for Replit environment (@replit/vite-plugin-runtime-error-modal, @replit/vite-plugin-cartographer)
- **ESBuild**: Fast JavaScript bundler for server-side code
- **TSX**: TypeScript execution environment for development server

## Form & Validation
- **React Hook Form**: Performant forms with easy validation
- **Zod**: TypeScript-first schema declaration and validation library
- **Drizzle Zod**: Integration between Drizzle ORM and Zod for schema validation

## Additional Libraries
- **Date-fns**: Modern JavaScript date utility library
- **Wouter**: Minimalist routing for React applications
- **Embla Carousel**: Carousel component for image galleries
- **CMDK**: Command palette component library
- **Nanoid**: Unique string ID generator