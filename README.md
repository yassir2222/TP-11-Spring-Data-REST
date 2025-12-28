# MsBanque Application

MsBanque is a Spring Boot application designed to manage bank accounts (`Comptes`) and clients (`Clients`). It utilizes Spring Data JPA and Spring Data REST to expose RESTful APIs automatically.

## Technologies Used
- **Java 17**
- **Spring Boot 3.x**
- **Spring Data JPA**
- **Spring Data REST**
- **H2 Database** (In-memory)
- **Lombok**

## Getting Started

### Prerequisites
- JDK 17 or later
- Maven 3.x

### Installation
1. Clone the repository or extract the project files.
2. Navigate to the project root directory.

### Running the Application
Run the application using Maven:
```bash
mvn spring-boot:run
```
The application will start on port `8082`.

## Database
The application uses an in-memory H2 database.
- **Console URL**: [http://localhost:8082/h2-console](http://localhost:8082/h2-console)
- **JDBC URL**: `jdbc:h2:mem:banque`
- **Username**: `sa`
- **Password**: (leave empty)

## API Endpoints
Base URL: `http://localhost:8082/api`

### Accounts (Comptes)
- **List all accounts**: `GET /comptes`
- **Get specific account**: `GET /comptes/{id}`
- **Search by Type**: `GET /comptes/search/byType?t=EPARGNE` (or `COURANT`)
![alt text](image.png)
### Clients
- **List all clients**: `GET /clients`
- **Get specific client**: `GET /clients/{id}`
- **Get client's accounts**: `GET /clients/{id}/comptes`
![alt text](image-1.png)
### Projections
You can use projections to view specific data subsets:
- **Solde only**: `/comptes/{id}?projection=solde`
- **Solde & Type**: `/comptes/{id}?projection=mobile`
- **Client Details**: `/comptes/{id}/client?projection=clientDetails`
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
## Data Initialization
The application automatically initializes with:
- 2 Clients (`Amal`, `Ali`)
- 3 Accounts linked to these clients.
