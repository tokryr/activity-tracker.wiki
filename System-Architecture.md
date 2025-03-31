# System Architecture - Activity Tracker
This wiki page documents the current architecture of the Activity Tracker application as implemented.

## Database Structure
The application uses Firebase Firestore with the following collections:

### Collections
* tasks
  * Stores all user tasks
  * Document ID: auto-generated
  * Key fields:
       * ``userId``: Links to Firebase Auth user
       * ``title``: Task title
       * ``description``: Optional detailed description
       * ``isCompleted``: Boolean completion status
       * ``isRecurring``: Boolean flag for recurring tasks
       * ``totalTimeSpent``: Time spent on task (in seconds)
       * ``createdAt``: Timestamp of creation
       * updatedAt: Timestamp of last update'

* activeTasks
  * Tracks which task a user is currently focusing on
  * Document ID: User's UID
  * Key fields:
       * ``userId``: Same as document ID
       * ``taskId``: Reference to active task (or null)
       * ``updatedAt``: Timestamp of last update

## Authentication System
The application uses Firebase Authentication:
* Email/password authentication
* JWT tokens for API authorization
* Protected routes redirect unauthenticated users to login

## API Architecture
The backend is built with Firebase Cloud Functions using Express:

### Endpoints
* Task Management
  * ``GET /tasks`` - Retrieve user's tasks and active task ID
  * ``POST /tasks`` - Create a new task
  * ``PATCH /tasks/:id`` - Update a task
  * ``DELETE /tasks/:id`` - Delete a task
* Active Task
  * ``POST /activeTask`` - Set or clear the active task

### Authentication Middleware
All API endpoints are protected by middleware that:
* Verifies Firebase JWT tokens
* Extracts user ID from token
* Attaches user information to the request object

## Frontend Structure
### Component Hierarchy
> * ``AuthContextProvider``: Manages authentication state
> * ``RootComponent``: Main layout with navigation
>   * ``WelcomePage``: Landing page for users
>   * ``LoginPage``: Authentication entry point
>   * ``FocusPage``: Main productivity screen
>     * ``PomodoroTimer``: Timer component
>     * ``TaskBoard``: Task management interface
>       * ``TaskItem``: Individual task diplay  

### State Management
* Authentication state is managed via Context API
* Task data is fetched from API and stored in local component state
* Active task state is synchronized with Firestore

### Routing
Uses TanStack Router with:
* Protected routes requiring authentication
* Route loaders for data fetching
* Redirection for unauthenticated users

## Services
### Frontend Services
* ``authService``: Handles Firebase authentication
* ``taskService``: Communicates with task-related endpoints

### Dev/Build Pipeline
* TypeScript for type safety
* Vite for fast development and bundling
* Tailwind CSS for styling
* GitHub Actions for CI/CD

### Security Considerations
* Firestore rules restrict access to authenticated users
* Cloud Functions verify JWT tokens for all API requests
* Authentication state persists between sessions
* HTTPS enforced with HSTS headers