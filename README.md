# College Complaint Tracking System

A full-stack web application built for college students to submit complaints and for administrators to manage them effectively.

## Features

*   **Student Facing:**
    *   Professional landing page.
    *   Complaint submission form with categories (Hostel, Wi-Fi, Classroom, etc.).
    *   Complaint tracking system using Complaint ID or Register Number.
*   **Admin Facing:**
    *   Dashboard with a summary of all complaints.
    *   Filter complaints by Status and Priority.
    *   Search functionality.
    *   View detailed complaint information.
    *   Update complaint status (Pending, In Progress, Resolved, Rejected).
    *   Basic admin authentication (mock implementation).

## Technology Stack

*   **Backend:** Java 17, Spring Boot 3, Spring Data JPA
*   **Database:** MySQL
*   **Frontend:** HTML5, CSS3, Bootstrap 5, Thymeleaf

## Setup Instructions

1.  **Prerequisites:** Ensure you have Java 17+, Maven, and MySQL Server installed.
2.  **Database Configuration:**
    *   Open `src/main/resources/application.properties`.
    *   Update `spring.datasource.username` and `spring.datasource.password` if your MySQL credentials differ from `root`/`root`.
    *   The application is configured to automatically create the database `college_complaint_db` if it doesn't exist.
3.  **Run the Application:**
    *   Navigate to the project root directory in your terminal.
    *   Run the command: `mvn spring-boot:run`
4.  **Access the Application:**
    *   Open your browser and navigate to `http://localhost:8080`.
    *   Admin Dashboard URL: `http://localhost:8080/admin` (Default mock credentials: username `admin`, password `admin`).

## Database Schema
The database uses a single table `complaints` mapped to the `Complaint` JPA entity. Hibernate manages the schema creation.

## Future Enhancements
*   Integrate a robust security framework like Spring Security for admin roles.
*   Add email notifications using JavaMailSender when a complaint status changes.
*   Export functionality for reports (CSV/Excel).
*   Pagination for the admin dashboard table.
