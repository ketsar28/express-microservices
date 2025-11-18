# 🚀 Employee Service Microservice

<div align="center">

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.17-brightgreen?style=for-the-badge&logo=spring)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql)
![Maven](https://img.shields.io/badge/Maven-Build-red?style=for-the-badge&logo=apache-maven)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**A robust and scalable microservice for employee management built with Spring Boot**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [API Docs](#-api-documentation) • [Contact](#-connect-with-me)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [API Documentation](#-api-documentation)
- [Contributing](#-contributing)
- [Connect With Me](#-connect-with-me)
- [License](#-license)

---

## 🎯 About

**Employee Service Microservice** adalah aplikasi backend berbasis Spring Boot yang dirancang untuk mengelola data karyawan dengan arsitektur microservice. Project ini mengimplementasikan best practices dalam pengembangan RESTful API dan siap untuk di-deploy dalam environment production.

### Why This Project?

- ✅ Arsitektur microservice yang scalable
- ✅ RESTful API dengan dokumentasi lengkap
- ✅ Data validation dan error handling
- ✅ Integration dengan MySQL database
- ✅ Clean code dan maintainable

---

## ✨ Features

- 🔐 **Employee Management** - CRUD operations untuk data karyawan
- 📊 **Data Validation** - Validasi input menggunakan Spring Validation
- 🗄️ **Database Integration** - Integrasi dengan MySQL menggunakan Spring Data JPA
- 🚀 **RESTful API** - API endpoints yang well-documented
- 🔄 **Auto Reload** - Development mode dengan Spring DevTools
- 📦 **Lombok Integration** - Mengurangi boilerplate code
- ⚡ **High Performance** - Optimized queries dan caching

---

## 🛠️ Tech Stack

### Backend
- **Java 17** - Programming language
- **Spring Boot 2.7.17** - Application framework
- **Spring Data JPA** - Data access layer
- **Spring Web** - RESTful web services
- **Spring Validation** - Input validation

### Database
- **MySQL** - Relational database management system

### Build Tool
- **Maven** - Dependency management dan build automation

### Additional Libraries
- **Lombok** - Reduce boilerplate code
- **Spring DevTools** - Development productivity tools

---

## 📦 Prerequisites

Pastikan Anda telah menginstall software berikut:

- ☕ **Java JDK 17** atau lebih tinggi
- 🗄️ **MySQL 8.0** atau lebih tinggi
- 📦 **Maven 3.6+** (opsional, project sudah include Maven Wrapper)
- 🔧 **IDE** (IntelliJ IDEA, Eclipse, atau VS Code)

---

## 🚀 Installation

### 1. Clone Repository

```bash
git clone https://github.com/ketsar28/express-microservices.git
cd express-microservices
```

### 2. Setup Database

Buat database MySQL baru:

```sql
CREATE DATABASE employee_db;
```

### 3. Configure Application

Edit file `src/main/resources/application.properties`:

```properties
# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Server Configuration
server.port=8080
```

### 4. Build Project

Menggunakan Maven Wrapper (recommended):

```bash
# Linux/Mac
./mvnw clean install

# Windows
mvnw.cmd clean install
```

Atau menggunakan Maven:

```bash
mvn clean install
```

---

## ⚙️ Configuration

### Application Properties

File konfigurasi utama terletak di `src/main/resources/application.properties`. Anda dapat mengkustomisasi:

| Property | Description | Default |
|----------|-------------|---------|
| `server.port` | Port aplikasi | 8080 |
| `spring.datasource.url` | URL database MySQL | - |
| `spring.jpa.hibernate.ddl-auto` | DDL mode | update |
| `spring.jpa.show-sql` | Show SQL queries | true |

### Profile Configuration

Anda dapat membuat profile berbeda untuk environment berbeda:

- `application-dev.properties` - Development
- `application-prod.properties` - Production
- `application-test.properties` - Testing

Jalankan dengan profile tertentu:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

---

## 💻 Usage

### Running the Application

#### Development Mode

```bash
./mvnw spring-boot:run
```

#### Production Mode

```bash
java -jar target/employee-service-0.0.1-SNAPSHOT.jar
```

### Testing the Application

```bash
./mvnw test
```

### Access the Application

Setelah aplikasi berjalan, akses melalui:

```
http://localhost:8080
```

---

## 📁 Project Structure

```
express-microservices/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── express/
│   │   │           └── employeeservice/
│   │   │               ├── controller/      # REST Controllers
│   │   │               ├── service/         # Business Logic
│   │   │               ├── repository/      # Data Access Layer
│   │   │               ├── model/           # Entity Models
│   │   │               ├── dto/             # Data Transfer Objects
│   │   │               ├── exception/       # Custom Exceptions
│   │   │               └── EmployeeServiceApplication.java
│   │   └── resources/
│   │       ├── application.properties       # Configuration
│   │       └── static/                      # Static Resources
│   └── test/
│       └── java/                            # Unit & Integration Tests
├── .mvn/                                    # Maven Wrapper
├── target/                                  # Build Output
├── mvnw                                     # Maven Wrapper Script (Unix)
├── mvnw.cmd                                 # Maven Wrapper Script (Windows)
├── pom.xml                                  # Maven Configuration
└── README.md                                # Documentation
```

---

## 📚 API Documentation

### Base URL

```
http://localhost:8080/api/v1
```

### Endpoints

#### Employee Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/employees` | Get all employees |
| GET | `/employees/{id}` | Get employee by ID |
| POST | `/employees` | Create new employee |
| PUT | `/employees/{id}` | Update employee |
| DELETE | `/employees/{id}` | Delete employee |

### Example Request

#### Create Employee

```bash
curl -X POST http://localhost:8080/api/v1/employees \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "department": "IT"
  }'
```

#### Get All Employees

```bash
curl -X GET http://localhost:8080/api/v1/employees
```

---

## 🤝 Contributing

Kontribusi sangat diterima! Jika Anda ingin berkontribusi:

1. Fork repository ini
2. Buat branch feature (`git checkout -b feature/AmazingFeature`)
3. Commit changes Anda (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

---

## 🌐 Connect With Me

<div align="center">

### Ketsar Ali - Full Stack Developer

[![GitHub](https://img.shields.io/badge/GitHub-ketsar28-181717?style=for-the-badge&logo=github)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ketsarali-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-ketsar.aaw-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/ketsar.aaw/)

[![HuggingFace](https://img.shields.io/badge/🤗_HuggingFace-ketsar-FFD21E?style=for-the-badge)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-ketsar28-FF4B4B?style=for-the-badge&logo=streamlit)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contact_Me-25D366?style=for-the-badge&logo=whatsapp)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hi%20Ketsar!)

</div>

---

## 📄 License

```
MIT License

Copyright (c) 2025 Ketsar Ali

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

<div align="center">

### ⭐ Star this repository if you find it helpful!

**Made with ❤️ by [Ketsar Ali](https://github.com/ketsar28)**

*© 2025 Ketsar Ali. All Rights Reserved.*

</div>
