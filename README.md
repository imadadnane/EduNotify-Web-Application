# EduNotify Web Application

Welcome to the **EduNotify-Web-Application** repository! This project is a comprehensive Attendance Manager System tailored for educational environments, built primarily with PHP.

## 📌 Overview

EduNotify provides an intuitive platform for tracking and managing student attendance. The system is designed to streamline administrative tasks by allowing educators and administrators to monitor attendance records seamlessly, while providing automated notification integrations to keep students and parents informed.

## 🚀 Key Features

- **User Authentication**: Secure `login.php` and `register.php` mechanisms to manage access for administrators and students.
- **Admin Dashboard**: A dedicated `admin/` portal for managing users, viewing attendance analytics, and maintaining system settings.
- **Notification Integration**: Includes specialized scripts (e.g., `test_final_whatsapp.php`, `test_email_simple.php`) to test and execute automated attendance notifications via WhatsApp and Email.
- **Data Import**: Supports bulk uploading of attendance data and user information via `.csv` formats (tested with various data schemas such as `test_accents.csv`, `test_simple.csv`, `test_ultime.csv`).

## 📁 Repository Structure

- `admin/`: Backend interface for system administrators.
- `assets/`: Frontend resources including CSS, JavaScript, and images.
- `classes/`: Object-Oriented PHP class definitions handling core logic.
- `config/`: Application configuration files.
- `database/`: SQL scripts and database connection parameters.
- `uploads/`: Directory handling imported data files and user uploads.
- `test/`: Contains integration tests and scripts for verifying email/WhatsApp functionalities.

## 🛠️ Usage

1. Clone the repository into your local server environment (e.g., XAMPP/WAMP/LAMP).
2. Configure your database settings inside the `config/` directory.
3. Import the necessary SQL schemas from `database/` into your MySQL instance.
4. Run `composer install` to fetch any required PHP dependencies defined in `composer.json`.
5. Access the application via your browser at `localhost/EduNotify-Web-Application/index.php`.