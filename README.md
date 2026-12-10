# Employee Management System

A Java 17 / Spring Boot REST API for practicing GitHub, Jenkins, Docker, and AWS EC2 deployment.

## Requirements
- JDK 17
- Maven 3.6+ (or use the included Maven Docker build)

## Build and run
```bash
mvn clean package
java -jar target/employee-management-1.0.0.jar
```

The API listens on `http://localhost:8080`.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/employees` | List employees |
| GET | `/api/employees/{id}` | Get one employee |
| POST | `/api/employees` | Create employee |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |

### Create an employee
```bash
curl -X POST http://localhost:8080/api/employees \
  -H 'Content-Type: application/json' \
  -d '{"name":"Venkat","email":"venkat@example.com","department":"DevOps"}'
```

### List employees
```bash
curl http://localhost:8080/api/employees
```

## Run with Docker
```bash
docker build -t employee-management:1.0 .
docker run --name employee-management -p 8080:8080 employee-management:1.0
```

The H2 database is file-based and stored under `./data` when running directly. For Docker persistence, mount a volume at `/app/data`, for example:
```bash
docker run --name employee-management -p 8080:8080 \
  -v employee-data:/app/data employee-management:1.0
```

## H2 console
Open `http://localhost:8080/h2-console` and use:
- JDBC URL: `jdbc:h2:file:./data/employeedb`
- User: `sa`
- Password: (leave blank)

## GitHub
Create an empty GitHub repository, then run:
```bash
git init
git add .
git commit -m "Initial commit - Employee Management System"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/employee-management.git
git push -u origin main
```
Replace `YOUR_USERNAME` with your GitHub username.
Testing GitHub Actions PR validation
