# Kanban Task Manager

A full-stack task management application with Kanban board interface and drag-and-drop functionality, built with NestJS, Next.js, PostgreSQL, and Prisma.

## Features

- **Authentication**: JWT-based user authentication with registration and login
- **Task Management**: Full CRUD operations for tasks (Create, Read, Update, Delete)
- **Kanban Board**: Visual task management with three columns (To Do, In Progress, Done)
- **Drag & Drop**: Intuitive drag-and-drop interface for reordering tasks within columns and moving tasks between status columns
- **Optimistic UI Updates**: Instant visual feedback with automatic rollback on errors
- **Smart Ordering**: Efficient database ordering strategy using decimal positions
- **User Isolation**: Each user only sees and manages their own tasks
- **Modern UI**: Built with shadcn/ui components and Tailwind CSS

## Tech Stack

### Backend
- **NestJS** - Progressive Node.js framework
- **Prisma** - Next-generation ORM
- **PostgreSQL** - Relational database
- **JWT** - Authentication
- **TypeScript** - Strict mode

### Frontend
- **Next.js 14** - React framework with App Router
- **React** - UI library
- **TypeScript** - Strict mode
- **Tailwind CSS** - Utility-first CSS
- **shadcn/ui** - Component library
- **@dnd-kit** - Drag and drop library

## Project Structure

```
.
├── backend/          # NestJS backend application
│   ├── src/
│   │   ├── auth/     # Authentication module
│   │   │   ├── dto/   # Auth DTOs (register, login)
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.module.ts
│   │   │   └── jwt.strategy.ts
│   │   ├── tasks/    # Tasks module
│   │   │   ├── dto/   # Task DTOs (create, update, reorder)
│   │   │   ├── tasks.controller.ts
│   │   │   ├── tasks.service.ts
│   │   │   └── tasks.module.ts
│   │   ├── prisma/   # Prisma service
│   │   ├── app.module.ts
│   │   └── main.ts   # Application entry point
│   └── prisma/
│       └── schema.prisma
├── frontend/         # Next.js frontend application
│   ├── app/          # Next.js App Router pages
│   │   ├── (auth)/   # Authentication pages
│   │   ├── (protected)/ # Protected routes
│   │   └── layout.tsx
│   ├── components/   # React components
│   │   ├── kanban-board.tsx  # Kanban board component
│   │   ├── task-card.tsx     # Task card component
│   │   ├── create-task-dialog.tsx
│   │   └── ui/       # shadcn/ui components
│   ├── lib/          # Utilities and API client
│   ├── types/        # TypeScript type definitions
│   └── components.json
└── docker-compose.yml
```

## Database Design Strategy

### Decimal Position Ordering

Instead of using naive integer positions (1, 2, 3...) that require updating all rows on every move, this implementation uses a **decimal position system with midpoint insertion**.

#### How It Works

1. **Initial Positions**: Tasks are assigned positions like 1.0, 2.0, 3.0, etc.
2. **Midpoint Insertion**: When moving a task between positions 1.0 and 2.0, we assign 1.5. When moving between 1.5 and 2.0, we assign 1.75, and so on.
3. **O(1) Updates**: In most cases, only the moved task's position needs to be updated.
4. **Rebalancing**: When decimal precision runs out (very rare), the system automatically rebalances all positions to integer values (1.0, 2.0, 3.0...).

#### Benefits

- **Performance**: O(1) updates in 99.9% of cases (only update the moved task)
- **Minimal Database Writes**: No need to update multiple rows on every drag operation
- **Scalability**: Works efficiently even with thousands of tasks
- **Simple Logic**: Easy to understand and maintain

#### Example

```
Initial state:
Task A: position 1.0
Task B: position 2.0
Task C: position 3.0

Move Task C before Task A:
Task C: position 0.5  (inserted before 1.0)
Task A: position 1.0
Task B: position 2.0

Move Task B between Task C and Task A:
Task C: position 0.5
Task B: position 0.75  (midpoint of 0.5 and 1.0)
Task A: position 1.0
```

#### Trade-offs

- **Precision Limits**: In extremely rare cases (millions of operations), decimal precision might run out, triggering a rebalance
- **Rebalancing Cost**: When rebalancing occurs, all tasks are updated (O(n) operation), but this is extremely rare

## Setup Instructions

### Prerequisites

- Node.js 18+ and npm
- Docker and Docker Compose
- Git

### 1. Clone the Repository

```bash
git clone <repository-url>
cd challenge
```

### 2. Start PostgreSQL Database

The project includes a `docker-compose.yml` file that sets up a PostgreSQL database container.

```bash
docker-compose up -d
```

This will:
- Start a PostgreSQL 16 container named `task-manager-db`
- Create a database named `taskmanager`
- Set up a user `taskmanager` with password `taskmanager123`
- Expose the database on port `5432`
- Create a persistent volume for data storage

**Database Connection Details:**
- Host: `localhost`
- Port: `5432`
- Database: `taskmanager`
- Username: `taskmanager`
- Password: `taskmanager123`
- Connection String: `postgresql://taskmanager:taskmanager123@localhost:5432/taskmanager?schema=public`

**Verify the database is running:**
```bash
docker ps
# You should see the task-manager-db container running
```

**Stop the database (if needed):**
```bash
docker-compose down
```

**Stop and remove all data:**
```bash
docker-compose down -v
```

### 3. Install Dependencies

```bash
# Install root dependencies
npm install

# Install backend dependencies
cd backend && npm install && cd ..

# Install frontend dependencies
cd frontend && npm install && cd ..
```

### 4. Set Up Backend

```bash
cd backend

# Create .env file (copy from .env.example if needed)
# DATABASE_URL="postgresql://taskmanager:taskmanager123@localhost:5432/taskmanager?schema=public"
# JWT_SECRET="your-super-secret-jwt-key-change-this-in-production"
# JWT_EXPIRES_IN="7d"
# PORT=3001

# Generate Prisma Client
npm run prisma:generate

# Run database migrations
npm run prisma:migrate

# Start the backend server (in development mode)
npm run start:dev
```

The backend will be available at `http://localhost:3001`

### 5. Set Up Frontend

```bash
cd frontend

# Create .env.local file (optional, defaults are set)
# NEXT_PUBLIC_API_URL=http://localhost:3001

# Start the frontend development server
npm run dev
```

The frontend will be available at `http://localhost:3000`

### 6. Access the Application

1. Open `http://localhost:3000` in your browser
2. Register a new account or login
3. Start creating and managing tasks in the Kanban board!
4. Drag tasks between columns to change their status
5. Drag tasks within a column to reorder them

## Development

### Running Both Services

From the root directory:

```bash
npm run dev
```

This will start both backend and frontend concurrently.

### Database Management

```bash
# Start/Stop the database container
docker-compose up -d    # Start
docker-compose down     # Stop
docker-compose down -v  # Stop and remove all data

# Access Prisma Studio (database GUI)
cd backend
npm run prisma:studio

# Create a new migration
npm run prisma:migrate

# Reset database (WARNING: deletes all data)
npx prisma migrate reset
```

### Building for Production

```bash
# Build backend
cd backend && npm run build

# Build frontend
cd frontend && npm run build
```

## API Endpoints

### Authentication

- `POST /auth/register` - Register a new user
- `POST /auth/login` - Login user

### Tasks

- `GET /tasks` - Get all user's tasks (ordered by position)
- `POST /tasks` - Create a new task
- `GET /tasks/:id` - Get a specific task
- `PATCH /tasks/:id` - Update a task
- `DELETE /tasks/:id` - Delete a task
- `PATCH /tasks/reorder` - Reorder tasks within a column or move between columns
  - Body: `{ taskId: string, targetTaskId?: string, position?: 'before' | 'after', newPosition?: number }`
  - Either provide `targetTaskId` and `position`, or provide `newPosition`

All task endpoints require JWT authentication (Bearer token in Authorization header).

## Design Decisions

### Why Prisma over TypeORM?

- Better TypeScript support and type safety
- Simpler migration system
- Excellent developer experience with Prisma Studio
- Better performance for most use cases

### Why Decimal Position Strategy?

- **Performance**: O(1) updates vs O(n) for naive integer positions
- **Simplicity**: Easier to implement and maintain than linked lists
- **Scalability**: Works efficiently with large datasets
- **Rare Rebalancing**: Decimal precision (20,10) provides sufficient range for most use cases

### Why @dnd-kit over react-beautiful-dnd?

- Modern, actively maintained library
- Better accessibility support
- Smaller bundle size
- More flexible API
- Better support for complex drag scenarios (cross-container dragging)

### Why Optimistic UI Updates?

- **Instant Feedback**: UI updates immediately without waiting for server response
- **Better UX**: Users see changes instantly, making the app feel faster and more responsive
- **Error Handling**: Automatic rollback on failure with user notification via toast messages
- **Seamless Experience**: Drag and drop feels instant, with backend sync happening in the background

### Why Kanban Board Interface?

- **Visual Workflow**: Clear visualization of task status and progress
- **Intuitive Organization**: Natural way to organize tasks by their current state
- **Easy Status Changes**: Drag tasks between columns to update status instantly
- **Better Overview**: See all tasks at a glance across different stages

## Trade-offs

### Time Constraints

1. **No Refresh Tokens**: Only access tokens are implemented. In production, refresh tokens should be added for better security.
2. **Simple Error Handling**: Basic error handling is implemented. Production apps should have more comprehensive error boundaries and retry logic.
3. **No Pagination**: All tasks are loaded at once. For users with many tasks, pagination or virtualization should be added.
4. **Basic Validation**: Frontend validation is minimal. More robust validation with better error messages could be added.

### Architecture Choices

1. **Monorepo**: Chosen for code organization and easier development workflow. Types are defined in the frontend for simplicity.
2. **Context API**: Used for auth state. For larger apps, consider Zustand or Redux.
3. **No Caching**: API responses aren't cached. Consider React Query or SWR for production.

## Testing

While not implemented due to time constraints, the following should be added:

- Unit tests for backend services
- Integration tests for API endpoints
- E2E tests for critical user flows
- Frontend component tests

