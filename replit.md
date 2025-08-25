# Overview

HeartSync is a modern dating application built with React and Express.js that allows users to discover, match, and chat with potential romantic partners. The app features a swipe-based discovery system, real-time messaging, and comprehensive user profiles with photos and interests. The application follows a mobile-first design approach with a clean, modern interface optimized for dating interactions.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client-side application is built using React with TypeScript and follows a component-based architecture. The UI is built with shadcn/ui components and styled using Tailwind CSS for consistent, responsive design. The application uses Wouter for client-side routing and TanStack Query for efficient server state management and caching.

Key frontend patterns:
- **Component Architecture**: Modular UI components with clear separation of concerns
- **State Management**: TanStack Query for server state, local React state for UI interactions
- **Styling**: Tailwind CSS with CSS variables for theming and customization
- **Routing**: File-based routing with Wouter for lightweight navigation
- **Mobile-First Design**: Responsive layout optimized for mobile dating app experience

## Backend Architecture
The server follows a RESTful API architecture built with Express.js and TypeScript. The application uses a service layer pattern with separate modules for authentication, data storage, and business logic.

Core backend components:
- **Express Server**: Main application server with middleware for logging, error handling, and request parsing
- **Authentication Layer**: Replit Auth integration with OpenID Connect for secure user authentication
- **Storage Layer**: Abstracted data access layer with interface-based design for database operations
- **Route Handlers**: RESTful endpoints for user management, profile operations, discovery, swiping, matching, and messaging

## Data Storage
The application uses PostgreSQL as the primary database with Drizzle ORM for type-safe database operations. The database schema supports user authentication, detailed user profiles, swipe tracking, match creation, and real-time messaging.

Database design patterns:
- **User Management**: Separate users and profiles tables for authentication vs. dating-specific data
- **Matching System**: Swipes table tracks user interactions, matches table stores mutual likes
- **Messaging**: Messages table with foreign key relationships to matches and users
- **Session Storage**: PostgreSQL-based session storage for authentication persistence

## Authentication and Authorization
Authentication is handled through Replit Auth using OpenID Connect protocol. The system maintains user sessions in PostgreSQL and protects API endpoints with authentication middleware.

Security features:
- **OpenID Connect**: Industry-standard authentication protocol
- **Session Management**: Secure session storage with PostgreSQL backend
- **Route Protection**: Middleware-based authentication checks on protected endpoints
- **CSRF Protection**: Secure session handling with HTTP-only cookies

# External Dependencies

## Core Framework Dependencies
- **React 18**: Frontend framework with modern hooks and concurrent features
- **Express.js**: Backend web application framework for Node.js
- **TypeScript**: Type safety across both frontend and backend
- **Vite**: Frontend build tool and development server

## UI and Styling
- **shadcn/ui**: Pre-built React component library based on Radix UI
- **Radix UI**: Unstyled, accessible UI primitives
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Lucide React**: Icon library for consistent iconography

## Database and ORM
- **Drizzle ORM**: Type-safe SQL ORM for database operations
- **@neondatabase/serverless**: PostgreSQL database connection for serverless environments
- **Neon Database**: Cloud-hosted PostgreSQL database service

## State Management and Data Fetching
- **TanStack Query**: Server state management with caching and synchronization
- **React Hook Form**: Form state management and validation
- **Zod**: Schema validation for form data and API requests

## Authentication and Session Management
- **Replit Auth**: Authentication service with OpenID Connect
- **express-session**: Session middleware for Express.js
- **connect-pg-simple**: PostgreSQL session store for Express sessions
- **passport**: Authentication middleware for Node.js

## Development and Build Tools
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS post-processing for Tailwind CSS
- **tsx**: TypeScript execution environment for development