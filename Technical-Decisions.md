# Technical Decisions
This page documents key technical decisions made during the development of Activity Tracker.

## Firebase vs. Custom Backend
**Decision**: Use Firebase (Firestore + Cloud Functions) instead of a custom backend.

**Reasoning**:
* Reduced development time for authentication and database setup
* Built-in security rules and authentication integration
* Scalable and managed infrastructure
* Suitable for a serverless architecture

## Firestore Data Structure
**Decision**: Use separate collections for tasks and active tasks, with user-based filtering.

**Reasoning**:
* Allows efficient querying by user ID
* Separation of concerns between task storage and active task state
* Enables real-time updates for active task status
* Simplifies frontend state management

## TanStack Router vs. React Router
**Decision**: Use TanStack Router for routing.

**Reasoning**:
* Type-safe routing with TypeScript
* Built-in data loading capabilities
* Automatic code-splitting support
* Modern APIs and performance benefits

## Authentication Flow
**Decision**: Use Firebase Auth with Context API.

**Reasoning**:
* Centralized auth state management
* Simpler integration with Firebase services
* Reduced boilerplate code for auth-related features
* Easy protection of routes based on authentication state

## API Structure
**Decision**: RESTful API endpoints with Express and Cloud Functions.

**Reasoning**:
* Familiar REST patterns for clear API design
* Express middleware for authentication and error handling
* Cloud Functions for serverless deployment
* Suitable for the application's data access patterns

## Frontend State Management
**Decision**: Use React's built-in state hooks instead of external state libraries.

**Reasoning**:
* Application complexity doesn't warrant Redux or similar
* Component-local state is sufficient for current needs
* Easier to understand and maintain
* Context API handles cross-component state like authentication

## CSS Approach
**Decision**: Use Tailwind CSS with custom component classes.

**Reasoning**:
* Rapid UI development with utility classes
* Consistent design system
* Custom component classes for reusable UI elements
* Good performance characteristics

## CI/CD Pipeline
**Decision**: GitHub Actions for continuous deployment.

**Reasoning**:
* Seamless integration with GitHub repository
* Automated builds and deployments
* Simplified workflow configuration
* Free for open-source projects