# Features Documentation
This page documents the key features of the Activity Tracker application.

## Task Management
The task management system allows users to organize and track their work.

### Core Functionality
* Create new tasks with title and description
* Mark tasks as complete/incomplete
* View a list of all user tasks
* Delete tasks when no longer needed

### Implementation
Tasks are stored in Firestore and managed through the Task API endpoints. The frontend uses the ``TaskBoard`` and ``TaskItem`` components to display and interact with tasks.

## Active Task Tracking
The active task feature allows users to designate which task they're currently focusing on.

### Core Functionality
* Set any task as the currently active task
* Only one task can be active at a time
* Active tasks are highlighted in the UI
* Deactivate the current task when needed

### Implementation
Active tasks are tracked in a separate ``activeTasks`` collection, with one document per user. The ``activeTaskId`` is retrieved along with tasks and used to highlight the current task.

## Pomodoro Timer
The Pomodoro Timer helps users maintain focus using timed work and break periods.

### Core Functionality
* 25-minute focus periods followed by 5-minute breaks
* Visual countdown timer
* Start, pause, and reset controls
* Audio notifications (future)

### Implementation
The ``PomodoroTimer`` component manages the timer state and controls. It also logs completed sessions through the ``logActivity`` callback which will be used for statistics.

## User Authentication
The authentication system secures user data and provides personalized experiences.

### Core Functionality
* User registration with email and password
* Login functionality
* Persistent sessions
* Protected routes for authenticated users only

### Implementation
Firebase Authentication provides the backend services. The ``AuthContext`` and ``AuthProvider`` manage authentication state throughout the application.