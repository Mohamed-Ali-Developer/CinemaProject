# FILMAX – Cinema Management System

A cinema management system built with **Laravel 13**, providing an admin dashboard and a RESTful API for managing cinema operations and user interactions.

FILMAX allows administrators to manage movies, cinema halls, showtimes, and bookings, while users can browse movies, reserve seats, manage their watchlists, and interact with an AI-powered movie assistant.

## Features

### Admin Dashboard
- Dashboard with key cinema statistics and revenue insights.
- Movie management (Create, Read, Update, Delete).
- Cinema hall management.
- Showtime scheduling and management.
- Booking management, search, and cancellation.

### User Features
- Browse currently showing and upcoming movies.
- View movie details and available showtimes.
- Select seats and create bookings.
- Confirm or cancel bookings.
- Manage personal watchlists.
- Get AI-powered movie recommendations.
- Chat with an AI movie assistant.

### Authentication & Authorization
- Session-based authentication for the admin dashboard.
- Laravel Sanctum token authentication for API users.
- Role-based access control for Admin and User roles.
- Middleware-based route protection.

### AI Integration
- Integrated with Google Gemini API.
- Personalized movie recommendations.
- Movie-related conversational assistant.
- Dedicated service layer for handling AI communication.

## Architecture & Technical Implementation

The application follows Laravel's MVC architecture and uses several Laravel features and software engineering practices:

- **MVC Architecture:** Separation of application logic, data handling, and presentation.
- **Service Layer:** Isolates AI integration logic from controllers.
- **Dependency Injection:** Uses Laravel's service container.
- **Form Request Validation:** Centralizes request validation.
- **API Resources:** Structures API responses.
- **Middleware:** Handles authentication, authorization, and access control.
- **Eloquent ORM:** Manages database operations and model relationships.
- **Database Migrations:** Maintains and versions the database schema.

## Database Design

The database is designed around the main cinema operations and includes entities such as:

- Users
- Movies
- Genres
- Halls
- Showtimes
- Bookings
- Seats
- Ticket Prices

The application uses:
- One-to-Many relationships.
- Many-to-Many relationships.
- Foreign key constraints.
- Eloquent relationships and eager loading.

### Entity Relationship Diagram

> Add the project's ERD here.

<!-- Replace the placeholder below with your ERD image when available. -->
<!-- ![FILMAX Database ERD](docs/erd.png) -->

## Technologies Used

| Category | Technologies |
|---|---|
| Backend | PHP 8.3+, Laravel 13 |
| Database | MySQL |
| Authentication | Laravel Sanctum, Session Authentication |
| ORM | Eloquent ORM |
| Frontend | Blade, HTML, CSS, JavaScript |
| AI Integration | Google Gemini API |
| Development Tools | Composer, Git, Postman |

## Installation & Setup

### Prerequisites

Make sure you have the following installed:

- PHP 8.3 or higher
- Composer
- MySQL
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Mohamed-Ali-Developer/CinemaProject.git
cd CinemaProject
```

### 2. Install Dependencies

```bash
composer install
npm install
```

### 3. Configure Environment

```bash
cp .env.example .env
php artisan key:generate
```

Update your `.env` file with your database credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=cinema_project
DB_USERNAME=root
DB_PASSWORD=
```

Add your Google Gemini API key using the environment variable expected by the project's AI configuration.

### 4. Run Database Migrations

```bash
php artisan migrate
```

### 5. Build Frontend Assets

```bash
npm run build
```

### 6. Start the Development Server

```bash
php artisan serve
```

The application will be available at:

```text
http://127.0.0.1:8000
```

## Project Structure

The application follows Laravel's standard project structure, with additional organization for application services, requests, resources, and middleware.

```text
app/
├── Http/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Requests/
│   └── Resources/
├── Models/
└── Services/

database/
└── migrations/

resources/
└── views/

routes/
├── web.php
└── api.php
```


## Future Improvements

- Add automated feature and unit tests.
- Add database seeders and sample data.
- Document API endpoints and request/response examples.
- Improve database query performance.
- Add more comprehensive application monitoring.

## License

This project is developed for learning and demonstration purposes.
