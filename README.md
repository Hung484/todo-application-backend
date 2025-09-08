# TodoApp Backend

A NestJS-based RESTful API for managing todo items.

## Features

- CRUD operations for todo items
- Mark todo items as complete/incomplete
- Data validation
- Error handling
- SQLite database integration

## Tech Stack

- NestJS
- TypeScript
- TypeORM
- SQLite

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository
2. Install dependencies:

```bash
npm install
# or
yarn install
```

3. Start the development server:

```bash
npm run start:dev
# or
yarn start:dev
```

The API will be available at `http://localhost:3001/api`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/todos | Get all todos |
| GET | /api/todos/:id | Get a specific todo by ID |
| POST | /api/todos | Create a new todo |
| PATCH | /api/todos/:id | Update a todo |
| DELETE | /api/todos/:id | Delete a todo |
| PATCH | /api/todos/:id/toggle | Toggle the completion status |

## Building for Production

```bash
npm run build
# or
yarn build
```

## Project Structure

```
todoapp-be/
├── src/
│   ├── todos/              # Todo module
│   │   ├── dto/            # Data Transfer Objects
│   │   ├── entities/       # TypeORM entities
│   │   ├── todos.controller.ts
│   │   ├── todos.module.ts
│   │   └── todos.service.ts
│   ├── app.module.ts       # Main application module
│   └── main.ts             # Application entry point
└── package.json            # Project dependencies and scripts
```