# Project Management Tool

A web-based Project Management Tool developed using HTML, CSS, JavaScript, Node.js, and Express.js. The application helps users organize projects, manage project-related discussions, and communicate through individual project chat sections.

## Features

- Create new projects.
- View all available projects.
- Delete existing projects.
- Open individual project chats.
- Send messages within project-specific chats.
- View messages associated with each project.
- Maintain separate conversations for different projects.
- User-friendly interface.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Node.js
- Express.js
- REST APIs

## Project Structure

    Project-Management-Tool/
    │
    ├── frontend/
    │   ├── index.html
    │   ├── style.css
    │   └── app.js
    │
    ├── backend/
    │   ├── app.js
    │   └── package.json
    │
    ├── screenshots/
    │   ├── 01-project-dashboard.png
    │   ├── 02-create-project.png
    │   ├── 03-project-chat.png
    │   └── 04-delete-project.png
    │
    └── README.md

## Application Screenshots

### 1. Project Dashboard

![Project Dashboard](screenshots/01-project-dashboard.png)

### 2. Create New Project

![Create Project](screenshots/02-create-project.png)

### 3. Project Chat

![Project Chat](screenshots/03-project-chat.png)

### 4. Delete Project

![Delete Project](screenshots/04-delete-project.png)

## Installation and Setup

### 1. Clone the Repository

    git clone https://github.com/Santhoshini309/Project-Management-Tool.git

### 2. Navigate to the Backend Directory

    cd Project-Management-Tool/backend

### 3. Install Dependencies

    npm install

### 4. Start the Application

    node app.js

### 5. Open in Browser

    http://localhost:3000

## Working

1. View the available projects on the home page.
2. Create a new project by entering its name.
3. Open a project to access its individual chat section.
4. Send messages within the selected project's chat.
5. View messages associated with that project.
6. Delete projects when they are no longer required.

## Current Limitations

- Project and chat data are stored in memory.
- Data is lost when the server restarts.
- Database integration is not implemented.
- User authentication is not implemented.
- Real-time messaging is not implemented.

## Future Enhancements

- MySQL database integration.
- User registration and login.
- Permanent project and chat storage.
- Real-time communication.
- Team member management.
- Task assignment and deadline tracking.

## Author

**Santhoshini Poladi**

- GitHub: [Santhoshini309](https://github.com/Santhoshini309)
- LinkedIn: [Santhoshini Poladi](https://www.linkedin.com/in/santhoshini-poladi/)
