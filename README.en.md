# tlias-web-management

This is a backend management system based on Spring Boot, designed to manage information such as students, teachers, and departments in schools or training institutions. This project provides RESTful API interfaces and supports functions such as class management, staff management, student management, department management, report statistics, and more.

## Project Features

- Provides comprehensive RESTful API interfaces  
- Supports management of class, staff, student, and department information  
- Includes login authentication and permission control  
- Offers data statistics and reporting functionality  
- Supports file upload (integrated with Alibaba Cloud OSS)  
- Includes global exception handling and unified result returns  

## Key Features

- **Class Management**: Supports add, delete, update, and query operations for class information  
- **Staff Management**: Supports add, delete, update, and query operations for staff information, including login functionality  
- **Student Management**: Supports add, delete, update, and query operations for student information, along with disciplinary handling  
- **Department Management**: Supports add, delete, update, and query operations for department information  
- **Data Reports**: Provides statistical reports such as staff position distribution, gender ratio, and student education level distribution  
- **File Upload**: Integrates Alibaba Cloud OSS to implement file upload functionality  
- **Session Management**: Supports management of Cookies and Sessions  

## Technology Stack

- Spring Boot  
- MyBatis  
- MySQL  
- RESTful API  
- JWT (for authentication)  
- Alibaba Cloud OSS (for file storage)  
- Spring MVC  
- Spring Security (basic permission control)  

## Directory Structure

```
src/main/java
├── com/itheima
│   ├── TliasWebManagementApplication.java       // Spring Boot startup class
│   ├── config                                   // Configuration classes
│   ├── controller                               // Controller layer (API interfaces)
│   ├── exception                                // Exception handling
│   ├── filter                                   // Filters
│   ├── interceptor                              // Interceptors
│   ├── mapper                                   // MyBatis Mapper interfaces
│   ├── pojo                                     // Entity classes and common response results
│   ├── service                                  // Business interfaces
│   ├── service/impl                             // Business implementation classes
│   └── utils                                    // Utility classes (JWT, OSS, etc.)
```

## Quick Start

1. Clone the project to your local machine  
2. Create and configure the MySQL database  
3. Modify the database connection information in `application.yml`  
4. Execute the SQL script to create the table structure  
5. Start the Spring Boot application  

## Usage Examples

### Login Interface

```http
POST /login
Content-Type: application/json

{
  "username": "admin",
  "password": "123456"
}
```

### Get Employee List

```http
GET /emps
Authorization: Bearer <token>
```

### Create a New Class

```http
POST /clazzs
Content-Type: application/json
Authorization: Bearer <token>

{
  "name": "Java Development Class",
  "room": "A101",
  "beginDate": "2023-09-01",
  "endDate": "2024-06-30"
}
```

## API Documentation

For complete API documentation, please refer to the controller classes in the project. Each interface contains detailed comments and explanations.

## Contribution Guide

Contributions are welcome! Please follow these steps:

1. Fork the project  
2. Create a new branch  
3. Submit code changes  
4. Create a Pull Request  

## License

This project is licensed under the MIT License. For details, please refer to the LICENSE file.