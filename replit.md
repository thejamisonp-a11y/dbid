# Damien Boyle Interior Design - Full Stack Application

## Overview

This is a sophisticated full-stack web application for Damien Boyle Interior Design, a luxury interior design business based in Perth, Australia. The application combines a modern React frontend with a Node.js/Express backend, featuring client management, project tracking, AI-powered chatbot interactions, and interactive design tools.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for client-side routing
- **Styling**: Tailwind CSS with custom design tokens for luxury branding
- **UI Components**: Radix UI primitives with shadcn/ui components
- **State Management**: TanStack Query for server state management
- **Animations**: Framer Motion for smooth animations and interactions
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript for type safety
- **Session Management**: Express sessions with PostgreSQL store
- **Authentication**: bcrypt for password hashing
- **API Design**: RESTful API endpoints with structured error handling

### Database Architecture
- **Database**: PostgreSQL with Neon serverless hosting
- **ORM**: Drizzle ORM for type-safe database operations
- **Schema Management**: Drizzle Kit for migrations and schema management
- **Connection**: Connection pooling with @neondatabase/serverless

## Key Components

### Client Portal System
- Client registration and authentication
- Project dashboard with real-time updates
- Milestone tracking and progress visualization
- Secure session-based authentication

### AI-Powered Lead Generation
- Intelligent chatbot for client engagement
- Lead scoring algorithm based on conversation analysis
- Fallback responses for OpenAI API unavailability
- Chat history and lead data persistence

### Interactive Design Tools
- Color palette generator and visualizer
- Cost calculator for project estimation
- Room measurement and planning tools
- Lighting design guidance
- Room visualization capabilities

### Content Management
- Dynamic hero section with luxury imagery carousel
- Portfolio showcase with filtering capabilities
- Testimonials and press mentions display
- Contact form with project type categorization

## Data Flow

### Client Interaction Flow
1. Client visits website and interacts with AI chatbot
2. Lead data is captured and scored based on engagement
3. Client can register for portal access
4. Authenticated clients view project dashboards with real-time updates
5. Project milestones and updates are managed through admin interface

### Data Processing Pipeline
1. Frontend React components fetch data via TanStack Query
2. API requests route through Express middleware for logging and error handling
3. Drizzle ORM handles database operations with type safety
4. Session management maintains client authentication state
5. Real-time updates propagate through the application

## External Dependencies

### Third-Party Services
- **OpenAI API**: Powers the AI chatbot for lead generation
- **Neon Database**: Serverless PostgreSQL hosting
- **Unsplash**: High-quality imagery for portfolio and gallery
- **Google Fonts**: Typography (Playfair Display, Inter, Cormorant Garamond)

### Key Libraries
- **UI Framework**: React 18 with TypeScript
- **Styling**: Tailwind CSS with custom design system
- **Database**: Drizzle ORM with PostgreSQL
- **Authentication**: bcrypt + express-session
- **API Client**: TanStack Query for data fetching
- **Animations**: Framer Motion
- **Form Handling**: React Hook Form with Zod validation

### Development Tools
- **Build Tool**: Vite with React plugin
- **Type Checking**: TypeScript with strict mode
- **Code Quality**: ESLint configuration
- **Development Server**: Hot module replacement via Vite

## Deployment Strategy

### Environment Configuration
- **Development**: Local development with Vite dev server on port 5000
- **Production**: Optimized build with static file serving
- **Database**: Environment-specific DATABASE_URL configuration
- **Sessions**: Configurable session secret via environment variables

### Build Process
1. Frontend builds via Vite to `dist/public`
2. Backend builds via esbuild to `dist/index.js`
3. Static assets served from built frontend
4. Server runs compiled Node.js application

### Replit Deployment
- **Modules**: nodejs-20, web, postgresql-16
- **Ports**: Internal port 5000 mapped to external port 80
- **Build Command**: `npm run build`
- **Start Command**: `npm run start`
- **Auto-scaling**: Configured for automatic scaling

## Changelog

```
Changelog:
- June 18, 2025. Initial setup
- June 18, 2025. Updated navigation with centred, larger logo and improved mobile menu
- June 18, 2025. Implemented structured AI chatbot with multiple choice sales funnel
- June 18, 2025. Updated all text to use Australian spellings (colour, specialises, etc.)
- June 18, 2025. Fixed contact details with correct mobile number (0402 733 077)
- June 18, 2025. Connected Schedule Consultation button to scroll to contact form
- June 18, 2025. Fixed deployment issues: Added health check endpoint, enhanced error handling, improved startup logging, and graceful shutdown for production
```

## User Preferences

```
Preferred communication style: Simple, everyday language.
```