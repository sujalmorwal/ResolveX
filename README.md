# Complaint Management Portal

This is a microservices-based application for managing user registrations and complaints, using Spring Boot, Eureka for service discovery, MySQL for persistence, and HTML/JS for the frontend.

## Prerequisites
- Java 21+ and Maven 3.6+
- MySQL 8+ running on localhost:3306 (create database `complaint_db` with user `root` / password `<your-mysql-password>` or update properties)
- Open the project in VSCode: File > Open Folder > Select `C:\Users\sujal\Desktop\complaint-management-portal`

## Setup
1. Start MySQL and create database:
   ```
   CREATE DATABASE complaint_db;
   ```

2. Run Eureka Server (service discovery):
   ```
cd C:\Users\sujal\Desktop\complaint-management-portal\eureka-server ; & "C:\Users\sujal\Downloads\apache-maven-3.9.11-bin (1)\apache-maven-3.9.11\bin\mvn.bat" spring-boot:run
   ```
   - Access dashboard: http://localhost:8762

3. Run User Service (port 8081):
   ```
cd C:\Users\sujal\Desktop\complaint-management-portal\user-service ; & "C:\Users\sujal\Downloads\apache-maven-3.9.11-bin (1)\apache-maven-3.9.11\bin\mvn.bat" spring-boot:run
   ```
   - Registers with Eureka automatically.

4. Run Complaint Service (port 8082):
   ```
cd C:\Users\sujal\Desktop\complaint-management-portal\complaint-service ; & "C:\Users\sujal\Downloads\apache-maven-3.9.11-bin (1)\apache-maven-3.9.11\bin\mvn.bat" spring-boot:run
   ```

5. Open Frontend:
   - Open `frontend/index.html` in a browser (e.g., double-click or serve via a local server).
   - Access: file:///C:/Users/sujal/Desktop/complaint-management-portal/frontend/index.html
   - Interacts with services via direct URLs.

## Testing
- Use Postman/Curl for APIs:
  - Register user: POST http://localhost:8081/users/register { "username": "john", "email": "john@example.com", "password": "pass" }
  - Login: POST http://localhost:8081/users/login { "username": "john", "password": "pass" }
  - File complaint: POST http://localhost:8082/complaints { "title": "Issue", "description": "Details", "userId": 1 }
  - Get complaints: GET http://localhost:8082/complaints/user/1
- Frontend: Register/login, log/track complaints.
- Check Eureka for service registrations.

## Notes
- Security: Basic auth in user-service for protected endpoints.
- Services use Hibernate/JPA for ORM, JDBC for additional data access.
- Update MySQL credentials in application.properties if needed.
- For Windows CMD: Use '&&' for command chaining, e.g., 'cd user-service && mvn spring-boot:run'

## Structure
- eureka-server/: Service discovery.
- user-service/: User management with Spring Security.
- complaint-service/: Complaint handling.
- frontend/: HTML/JS UI.
