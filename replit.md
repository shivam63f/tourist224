# SafeTour - Smart Tourist Safety Monitoring System

## Overview

SafeTour is a comprehensive Smart Tourist Safety Monitoring & Incident Response System built for the Smart India Hackathon. The system leverages AI, Blockchain, and Geo-Fencing technologies to provide real-time safety monitoring, emergency response, and group coordination for tourists. The platform features role-based access for tourists, authorities, and service providers, with comprehensive location tracking, emergency incident management, and safety zone monitoring.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool for fast development and optimized production builds
- **UI Library**: Shadcn/ui components built on Radix UI primitives for accessibility and consistent design patterns
- **Styling**: Tailwind CSS with custom CSS variables for theming, including dark/light mode support with glass morphism effects
- **Routing**: Wouter for lightweight client-side routing with authentication guards
- **State Management**: TanStack Query for server state management, caching, and synchronization
- **Real-time Communication**: WebSocket integration for live location updates, emergency alerts, and group messaging
- **Mobile-First Design**: Responsive design optimized for mobile devices with native-like interactions including haptic feedback and PWA capabilities

### Backend Architecture
- **Runtime**: Node.js with Express.js framework using ES modules for modern JavaScript support
- **Language**: TypeScript with strict type checking for enhanced developer experience and runtime safety
- **API Design**: RESTful APIs with real-time WebSocket endpoints for bidirectional communication
- **Authentication**: Replit Auth integration with session-based authentication using OpenID Connect
- **Session Management**: PostgreSQL session storage with configurable TTL and secure cookie handling
- **Middleware**: Custom request logging, error handling, and authentication guards

### Data Storage
- **Database**: PostgreSQL with comprehensive relational schema covering all safety monitoring aspects
- **ORM**: Drizzle ORM with type-safe queries and schema management
- **Schema Design**: Normalized tables for users, groups, emergency incidents, location history, safety zones, services, and emergency contacts
- **Connection**: Neon serverless PostgreSQL for scalability and managed infrastructure
- **Migrations**: Drizzle Kit for schema versioning and database migrations

### Authentication and Authorization
- **Authentication Provider**: Replit Auth with OpenID Connect for secure user authentication
- **Role-based Access**: Three distinct user roles (tourist, authority, service_provider) with appropriate permissions
- **Session Security**: Secure session management with HTTP-only cookies and CSRF protection
- **Route Protection**: Client-side and server-side authentication guards

### Real-time Features
- **WebSocket Server**: Dedicated WebSocket server integrated with HTTP server for real-time updates
- **Live Location Tracking**: Continuous GPS monitoring with configurable accuracy and update intervals
- **Emergency Broadcasting**: Instant notification system for panic alerts and emergency incidents
- **Group Communication**: Real-time messaging and location sharing within tourist groups
- **Anomaly Detection**: Background monitoring for unusual behavior patterns and automatic alerts

### Geographic Services
- **Geo-fencing**: Zone-based safety monitoring with four risk levels (safe, caution, high-risk, restricted)
- **Location Services**: HTML5 Geolocation API with high accuracy positioning and error handling
- **Distance Calculations**: Haversine formula implementation for proximity-based services and group clustering
- **Safety Zones**: Dynamic safety zone management with real-time monitoring and breach detection
- **Service Discovery**: Location-based service discovery for hospitals, police stations, hotels, and other amenities

### Mobile-Specific Features
- **Haptic Feedback**: Native vibration patterns for different alert types and user interactions
- **PWA Support**: Progressive Web App capabilities with offline functionality and app installation
- **Pull-to-Refresh**: Native mobile gestures for data refreshing
- **Touch Optimizations**: Large touch targets and gesture-based navigation
- **Battery Optimization**: Efficient location tracking with configurable update intervals

## External Dependencies

### Database and Storage
- **Neon Database**: Serverless PostgreSQL database for scalable data storage
- **Drizzle ORM**: Type-safe database queries and schema management
- **connect-pg-simple**: PostgreSQL session store for Express sessions

### Authentication
- **Replit Auth**: OpenID Connect authentication provider
- **Passport**: Authentication middleware for Node.js
- **openid-client**: OpenID Connect client library

### Frontend Libraries
- **React**: Component-based UI framework with hooks
- **TanStack Query**: Data fetching and state management
- **Wouter**: Lightweight routing library
- **Radix UI**: Accessible component primitives
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Icon library
- **date-fns**: Date manipulation utilities

### Real-time Communication
- **WebSocket (ws)**: WebSocket server implementation
- **Custom WebSocket Manager**: Client-side WebSocket connection management with reconnection logic

### Development Tools
- **Vite**: Build tool and development server
- **TypeScript**: Type checking and enhanced IDE support
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS processing with Autoprefixer

### Validation and Utilities
- **Zod**: Schema validation for type-safe data parsing
- **clsx**: Conditional CSS class management
- **class-variance-authority**: Type-safe CSS variants