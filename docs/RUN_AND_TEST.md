# Run and Test Instructions

## 1. Requirements

| Tool | Notes |
|---|---|
| Java 21 | Required by the backend |
| Maven | The Maven Wrapper (`mvnw`) is included, so a separate install is optional |
| Node.js and npm | Required by the Angular frontend |
| PostgreSQL | Local instance or a hosted one such as Neon |

## 2. Get the Source Code

```powershell
git clone ADD_YOUR_REPOSITORY_URL
cd TaskFlow-Presentation
```

## 3. Run the Backend

Set the database connection as environment variables **before** starting the backend.

```powershell
$env:DB_URL = "jdbc:postgresql://HOST:5432/DATABASE_NAME"
$env:DB_USERNAME = "your_username"
$env:DB_PASSWORD = "your_password"
```

Then start the application:

```powershell
cd source/backend
.\mvnw.cmd spring-boot:run
```

Check that it works by opening http://localhost:8080/api/tasks (adjust the port if you configured a different one).

## 4. Run the Frontend

Open a second terminal:

```powershell
cd source/frontend
npm install
npx ng serve
```

Open http://localhost:4200 in your browser.

> For local development the frontend must point to the local backend URL. Check the API URL in the Angular environment/service configuration.

## 5. Automated Backend Tests

```powershell
cd source/backend
.\mvnw.cmd test
```

## 6. Manual Test Plan

| # | Test | Steps | Expected result |
|---|---|---|---|
| 1 | Create a task | Fill in the form and submit | The task appears in the list |
| 2 | Update a task | Edit an existing task and save | The changes are shown in the list |
| 3 | Delete a task | Delete a task | It disappears from the list |
| 4 | Search | Enter a keyword | Only matching tasks are displayed |
| 5 | Filter by status | Select a status | Only tasks with that status are displayed |
| 6 | Filter by priority | Select a priority | Only tasks with that priority are displayed |
| 7 | Persistence | Refresh the page | All tasks are still there |

## 7. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Backend fails to start | Check that `DB_URL`, `DB_USERNAME` and `DB_PASSWORD` are set in the same terminal |
| Frontend shows no data | Make sure the backend is running and the API URL is correct |
| Browser reports a CORS error | Allow the frontend origin in the backend CORS configuration |
| First request to the deployed backend is slow | Render may be waking the service from idle; wait and retry |
