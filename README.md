# SkillBridge – Skill Sharing and Mentorship Platform

**Course:** I3301 – Software Engineering  
**Institution:** Lebanese University – Faculty of Sciences I  
**Academic Year:** 2026–2027  
**Prepared by:** Karim Al Ajami

## Project Overview

SkillBridge is a web application that connects learners with experienced mentors. It allows users to explore different skills, find suitable mentors, book learning sessions, and exchange knowledge to improve their personal and professional skills.

The platform aims to make learning more accessible by creating a space where people can share their knowledge and learn from others.

## Main Features

- User registration and login.
- Role-based access for learners, mentors, and administrators.
- Browse and explore available mentors.
- Search for suitable learning opportunities.
- Request learning sessions with mentors.
- Mentors can confirm, reject, or complete session requests.
- Basic dashboards for different user roles.
- Administrative overview.

## User Roles

### 1. Learner
- Create an account and log in.
- Browse available mentors.
- Request learning sessions.
- Follow the status of session requests.

### 2. Mentor
- Access the mentor dashboard.
- View incoming session requests.
- Confirm or reject booking requests.
- Mark sessions as completed.

### 3. Administrator
- Access the administrative dashboard.
- View basic platform information.

## Technologies Used

- **Backend:** PHP 8+
- **Database:** MySQL 8+
- **Frontend:** HTML5, CSS3, JavaScript
- **Framework:** Bootstrap 5
- **Development Environment:** XAMPP

## Project Structure

```text
SkillBridge/
│
├── admin/          # Administrator pages
├── assets/         # CSS, JavaScript, and static files
├── auth/           # Registration and login
├── config/         # Database configuration
├── database/       # SQL database file
├── includes/       # Shared application components
├── learner/        # Learner pages
├── mentor/         # Mentor pages
├── index.php       # Main application page
├── setup.php       # Initial setup helper
└── README.md       # Project documentation
```

## Installation and Setup

Follow these steps to run the project locally:

1. Install [XAMPP](https://www.apachefriends.org/).
2. Start Apache and MySQL from the XAMPP Control Panel.
3. Copy the `SkillBridge` folder into:

   `C:\xampp\htdocs\SkillBridge`

4. Open phpMyAdmin:

   `http://localhost/phpmyadmin`

5. Import the SQL file located in:

   `database/skillbridge.sql`

6. Check the database configuration in:

   `config/database.php`

7. Make sure the database name, username, and password are correct.

8. Open the project in your browser:

   `http://localhost/SkillBridge/`

## Demo Administrator Account

The project includes a demo administrator account:

- **Email:** admin@skillbridge.local
- **Password:** SkillBridge@123

Change the demo password before sharing or deploying the application. Restrict or remove access to `setup.php` after the initial setup.

## Future Improvements

The project can be extended with additional features, such as:

- Complete mentor profile management.
- Skill management and categorization.
- Learner reviews and ratings.
- Real-time messaging between learners and mentors.
- Online payment integration.
- Calendar integration and session reminders.
- Improved security and user experience.

## Project Scope

SkillBridge is an academic prototype developed for the Software Engineering course. Some features listed as future improvements are not fully implemented in the current version. The application is intended for educational and demonstration purposes and is not yet production-ready.

## Author

**Karim Al Ajami**  
Lebanese University – Faculty of Sciences I  
Software Engineering – I3301  
Academic Year 2026–2027
