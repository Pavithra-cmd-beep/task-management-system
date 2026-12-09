# Task Management System

## Project Description

This project is a Task Management REST API developed using Node.js, Express.js, and MongoDB.

The project contains two implementations of the same Task Management System:

1. **Native MongoDB:** Uses the MongoDB native driver to perform database operations.
2. **Mongoose:** Uses Mongoose to manage MongoDB data through schemas and models.

Both implementations provide APIs to create, view, update, delete, search, filter, and sort tasks.

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman
- Git and GitHub

## Project Structure

```text
task-management-system/
│
├── milestone3_mongo/
│   ├── controllers/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── milestone3_mongoose/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── documentation/
│   ├── MongoDB_API_Screenshots.docx
│   └── Mongoose_API_Screenshots.docx
│
├── .gitignore
└── README.md
```

## Task Fields

Each task contains the following fields:

| Field | Description |
|---|---|
| _id | Unique task ID |
| title | Task title (required) |
| description | Task description (optional) |
| status | Pending, In Progress, or Completed |
| priority | Low, Medium, or High |
| dueDate | Task deadline (optional) |
| createdAt | Task creation date |
| updatedAt | Last update date |

## API Endpoints

The following endpoints are implemented in the Mongoose version. The native MongoDB version also provides task CRUD and filtering functionality.

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/tasks | Get all tasks |
| POST | /api/tasks | Create a new task |
| GET | /api/tasks/:id | Get a task by ID |
| PATCH | /api/tasks/:id | Update a task |
| DELETE | /api/tasks/:id | Delete a task |
| GET | /api/tasks/stats | Get task summary statistics |

### Filtering, Searching and Sorting

The Mongoose implementation supports:

- Filter by priority: `?priority=High`
- Filter by status: `?status=Pending`
- Search by title: `?search=Project`
- Sort by due date ascending: `?sort=asc`
- Sort by due date descending: `?sort=desc`

Filters can also be combined.

## Installation and Setup

### Prerequisites

- Node.js installed
- MongoDB installed and running
- Postman for API testing

### 1. Clone the Repository

```bash
git clone https://github.com/Pavithra-cmd-beep/task-management-system.git
```

```bash
cd task-management-system
```

### 2. Run the Native MongoDB Version

```bash
cd milestone3_mongo
npm install
node server.js
```

### 3. Run the Mongoose Version

Open another terminal and run:

```bash
cd milestone3_mongoose
npm install
node server.js
```

The Mongoose implementation connects to the local MongoDB database named `mytasks` and starts the Express server on port `3000`.

Run the two versions separately if they use the same port.

## API Testing

The APIs were tested using Postman.

Testing includes:

- Getting all tasks
- Filtering tasks by priority
- Filtering tasks by status
- Searching tasks by title
- Sorting tasks by due date
- Creating a task
- Getting a task by ID
- Updating a task
- Deleting a task
- Viewing task summary statistics

Screenshots of the API testing results are available in the `documentation` folder.

## Error Handling and Validation

The project includes task validation and error handling for API requests, including:

- Required task title
- Valid task status and priority values
- Task not found responses
- Invalid task ID handling
- Database and request errors

## AI Assistance Acknowledgment

AI tools were used as learning and development assistance during this project for understanding concepts, debugging errors, improving code, and preparing documentation. The project was tested using Postman.

## Author

**Name:** Pavithra V

**Project:** Task Management System


