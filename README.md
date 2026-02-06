# Task Manager API

A RESTful API for managing tasks built with Symfony and API Platform.

## Requirements

- Docker Desktop
- Docker Compose

## Installation & Setup

### 1. Clone or download the project
```bash
cd task-manager-api
```

### 2. Configure environment variables

The `.env` file is already configured with the following settings:
```
DATABASE_URL="mysql://user:password@mysql:3306/task_manager_api?serverVersion=8.0&charset=utf8mb4"
```

### 3. Start Docker containers
```bash
docker-compose up -d
```

This will start the following services:
- **PHP** (php:8.2-fpm) - Application server
- **MySQL** (mysql:8.0) - Database
- **Nginx** (nginx:alpine) - Web server
- **phpMyAdmin** - Database management interface

### 4. Install dependencies (if not already installed)
```bash
docker-compose exec php composer install
```

### 5. Run database migrations
```bash
docker-compose exec php php bin/console doctrine:migrations:migrate
```

Type `yes` when prompted.

## Usage

### Access Points

- **API Documentation**: http://localhost:8000/api
- **phpMyAdmin**: http://localhost:8080
  - Username: `user`
  - Password: `password`

### API Endpoints

All endpoints are available at `http://localhost:8000/api/tasks`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | Get all tasks |
| POST | `/api/tasks` | Create a new task |
| GET | `/api/tasks/{id}` | Get a specific task |
| PUT | `/api/tasks/{id}` | Update a task (full) |
| PATCH | `/api/tasks/{id}` | Update a task (partial) |
| DELETE | `/api/tasks/{id}` | Delete a task |

### Example: Create a Task

**Request:**
```bash
POST http://localhost:8000/api/tasks
Content-Type: application/json

{
  "title": "Complete assignment",
  "description": "Finish the Task Manager API project"
}
```

**Response:**
```json
{
  "@context": "/api/contexts/Task",
  "@id": "/api/tasks/1",
  "@type": "Task",
  "id": 1,
  "title": "Complete assignment",
  "description": "Finish the Task Manager API project",
  "isCompleted": false,
  "createdAt": "2026-02-06T05:30:00+00:00"
}
```

### Example: Mark Task as Completed

**Request:**
```bash
PATCH http://localhost:8000/api/tasks/1
Content-Type: application/merge-patch+json

{
  "isCompleted": true
}
```

## Task Entity Structure

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| id | integer | Primary key | Auto-generated |
| title | string(255) | Task title | Required |
| description | text | Task description | null (optional) |
| isCompleted | boolean | Completion status | false |
| createdAt | datetime | Creation timestamp | Current time |

## Useful Commands

### View all running containers
```bash
docker-compose ps
```

### Stop all containers
```bash
docker-compose down
```

### View logs
```bash
docker-compose logs -f
```

### Access PHP container shell
```bash
docker-compose exec php bash
```

### Clear Symfony cache
```bash
docker-compose exec php php bin/console cache:clear
```

### Create a new migration
```bash
docker-compose exec php php bin/console make:migration
```

## Troubleshooting

### Database connection errors
Make sure all containers are running:
```bash
docker-compose ps
```

If MySQL container is not running, restart it:
```bash
docker-compose restart mysql
```

### Port conflicts
If ports 8000, 8080, or 3306 are already in use, you can change them in `docker-compose.yml`

## Project Structure
```
task-manager-api/
├── docker/
│   └── nginx/
│       └── default.conf
├── migrations/
├── src/
│   └── Entity/
│       └── Task.php
├── .env
├── docker-compose.yml
├── Dockerfile
└── README.md
```

## Technologies Used

- **Symfony 7.4** - PHP Framework
- **API Platform** - REST/GraphQL API framework
- **Doctrine ORM** - Database abstraction
- **MySQL 8.0** - Database
- **Docker** - Containerization
- **Nginx** - Web server

## License

This project is created for educational purposes.
