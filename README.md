# Government Welfare Schemes Portal

A web-based platform designed to help students and individuals discover government welfare schemes and scholarship opportunities based on their eligibility and requirements.

## About the Project

The **Government Welfare Schemes Portal** aims to make information about national and international government schemes accessible through a centralized platform.

Users can explore available schemes, understand eligibility requirements, and find opportunities relevant to their educational background and financial circumstances.

The project focuses on simplifying access to government welfare information through a user-friendly web interface and a MySQL database.

## Project Objectives

- Provide a centralized platform for government welfare schemes.
- Help students discover scholarship opportunities.
- Organize scheme information in a structured database.
- Make eligibility-related information easier to understand.
- Improve accessibility to educational and financial assistance information.
- Reduce the difficulty of finding relevant government schemes.

## Key Features

- **Scheme Information:** Browse available government welfare schemes.
- **Scholarship Discovery:** Explore educational scholarship opportunities.
- **Eligibility Information:** Understand scheme requirements.
- **Database Management:** Store and manage scheme-related information using MySQL.
- **User-Friendly Interface:** Access the portal through a simple web interface.
- **Backend Integration:** Connect the frontend with the backend server.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and layout |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| MySQL | Relational database |
| SQL | Database queries |
| Express.js | Backend server framework |

## Project Structure

```text
-project-Gov-schemes-/
│
├── public/
│   ├── CSS and frontend assets
│   ├── JavaScript files
│   └── Website pages
│
├── server/
│   ├── Backend application
│   ├── Database configuration
│   └── Environment configuration
│
├── schema.sql
├── view_data.sql
├── fix_server.bat
└── README.md
```

## System Architecture

The project follows a client-server architecture.

1. **Frontend:** Users interact with the website through the public folder.
2. **Backend:** Node.js handles application requests and server-side operations.
3. **Database:** MySQL stores scheme information and related records.
4. **Integration:** The backend communicates with MySQL and serves the frontend.

## Database

The project uses **MySQL** as its relational database.

Database name:

```sql
welfare_schemes_db
```

The `schema.sql` file contains the database structure and sample data.

The `view_data.sql` file contains SQL queries for viewing database information.

## Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js
- MySQL Server
- npm
- MySQL Workbench or another SQL client
- Visual Studio Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Ganesh-Machale/-project-Gov-schemes-.git
```

### Step 2: Navigate to the Project

```bash
cd -project-Gov-schemes-
```

### Step 3: Create the Database

Open MySQL Workbench and execute the SQL commands from `schema.sql`.

Alternatively, import the SQL file directly.

Create or use the database:

```sql
CREATE DATABASE welfare_schemes_db;

USE welfare_schemes_db;
```

### Step 4: Configure Environment Variables

Open the `server/.env` file and configure your MySQL credentials.

Example:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=welfare_schemes_db
```

Use the variable names expected by your existing backend configuration.

### Step 5: Install Backend Dependencies

```bash
cd server
npm install
```

### Step 6: Start the Backend Server

```bash
npm start
```

The server runs at:

```text
http://localhost:5002
```

### Step 7: Open the Website

Open the following address in your browser:

```text
http://localhost:5002
```

## Future Enhancements

- Add advanced scheme search and filtering.
- Implement personalized scholarship recommendations.
- Add AI-based eligibility prediction.
- Introduce OCR-based document verification.
- Add secure user authentication and profile management.
- Integrate application status tracking.
- Explore blockchain-based verification for improved transparency.
- Support multilingual access to government scheme information.

## Learning Outcomes

Through this project, I gained practical experience in:

- Frontend and backend integration.
- Node.js application development.
- MySQL database design and management.
- SQL queries and relational database concepts.
- Server-side application development.
- Environment configuration.
- Building a complete web-based project.

## Live Project

[Visit Government Welfare Schemes Portal](https://project-gov-schemes.vercel.app/)

## GitHub Repository

[View Source Code on GitHub](https://github.com/Ganesh-Machale/-project-Gov-schemes-)

## Author

**Ganesh Machale**

B.Tech – Computer Science and Engineering

MIT Art, Design and Technology University, Pune

GitHub: [Ganesh-Machale](https://github.com/Ganesh-Machale)

---

⭐ If you find this project useful, consider giving the repository a star.

**Developed with the goal of making government welfare and scholarship information more accessible.**
