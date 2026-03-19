# Testiva - Online Test & Study Portal

Testiva is a comprehensive, web-based examination and study management system designed to streamline the process of conducting online tests and sharing educational resources. Built using modern web technologies, it provides a seamless experience for both administrators and students.

## 🚀 Key Features

### 👨‍🎓 Student Module
- **Registration & Profile**: Secure student registration and profile management (including profile picture uploads).
- **Online Exams**: Browse scheduled tests and attempt them in a controlled environment.
- **Real-time Scoring**: Immediate results after test submission.
- **Result Archive**: View historical performance and detailed scores.
- **Study Resources**: Access shared PDF materials and watch educational video tutorials.
- **Support**: Integrated enquiry system to contact administrators.

### 🛡️ Administrator Module
- **Intuitive Dashboard**: Overview of system statistics (students, tests, materials).
- **Test Management**: Schedule new tests and manage the Question Bank (CRUD operations).
- **Student Management**: Monitor registered students and manage their accounts.
- **Content Management**: Upload and organize PDF study materials and video links.
- **Analytics**: View and export student test results.
- **Communication**: Manage enquiries received from students.

## 🛠️ Technology Stack

- **Backend**: [Spring Boot](https://spring.io/projects/spring-boot) (v3.5.3)
- **Programming Language**: Java 21
- **Database**: [MySQL](https://www.mysql.com/)
- **ORM/JPA**: Spring Data JPA with Hibernate
- **Templating Engine**: [Thymeleaf](https://www.thymeleaf.org/)
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap
- **Mailing**: JavaMailSender (Gmail SMTP integration)
- **Build Tool**: Maven

## 📁 Project Structure

```text
src/main/java/com/myproject/testiva/
├── Controller/      # Web controllers (Admin, Student, Main)
├── Model/           # JPA Entities (StudentInfo, TestInfo, etc.)
├── Repository/      # Data access layer (Interfaces extending JpaRepository)
├── ServiceAPI/      # Business logic services
└── TestivaApplication.java  # Main application entry point

src/main/resources/
├── static/          # Static assets (CSS, JS, Images)
├── templates/       # Thymeleaf HTML views
└── application.properties # Configuration file
```

## ⚙️ Setup & Installation

### Prerequisites
- JDK 21 or higher
- MySQL Server
- Maven

### 1. Database Configuration
1. Create a MySQL database named `test_portal`:
   ```sql
   CREATE DATABASE test_portal;
   ```
2. Update `src/main/resources/application.properties` with your MySQL credentials:
   ```properties
   spring.datasource.url = jdbc:mysql://localhost:3306/test_portal
   spring.datasource.username = YOUR_USERNAME
   spring.datasource.password = YOUR_PASSWORD
   ```

### 2. Email Configuration
The system uses Gmail SMTP for sending notifications. To enable this:
1. Generate a **Google App Password**.
2. Update `application.properties`:
   ```properties
   spring.mail.username = YOUR_GMAIL
   spring.mail.password = YOUR_APP_PASSWORD
   ```

### 3. Running the Application
Open your terminal in the project root and run:
```bash
mvn spring-boot:run
```
Alternatively, run `TestivaApplication.java` from your preferred IDE (IntelliJ, Eclipse, VS Code).

Access the portal at: `http://localhost:9090`

## 📧 Contact
For any queries or feedback, please reach out via the "Contact Us" section within the application.
