# HealPoint - Healthcare Management System

A comprehensive healthcare management platform built with Laravel that connects patients with doctors and provides robust administrative tools for healthcare facility management.

## 🏥 About HealPoint

HealPoint is a modern healthcare management system designed to streamline the appointment booking process between patients and doctors while providing powerful administrative controls. The platform supports multiple user roles including patients, doctors, and administrators, each with tailored dashboards and functionalities.

## ✨ Key Features

### 👥 Multi-Role System

-   **Patients**: Book appointments, manage profiles, view appointment history
-   **Doctors**: Manage schedules, view appointments, update availability, subscription management
-   **Administrators**: Full system control, user management, analytics, and oversight

### 🔐 Authentication & Authorization

-   Role-based access control (RBAC)
-   Secure authentication for all user types
-   Email verification and password reset functionality
-   Guest and authenticated user flows

### 📅 Appointment Management

-   Real-time appointment booking system
-   Doctor availability management with weekly schedules
-   Appointment status tracking (pending, confirmed, completed, cancelled)
-   Payment status management
-   Doctor unavailability periods

### 👨‍⚕️ Doctor Features

-   Professional profile management with specializations
-   Experience and bio information
-   Document verification system
-   Pricing per appointment
-   Working hours and availability settings
-   Governorate-based location services (Jordan-focused)
-   Subscription-based access control

### 🏛️ Administrative Dashboard

-   Comprehensive user management
-   Doctor verification and approval system
-   Specialization management
-   Appointment oversight
-   Analytics and reporting charts
-   Patient records management

### 🏢 Specialization System

-   Medical specialization categories
-   Doctor-specialization relationships
-   Specialized search and filtering

### 💳 Subscription Management

-   Doctor subscription tracking
-   Active/expired/cancelled status management
-   Subscription-based feature access

## 🛠️ Technology Stack

### Backend

-   **Framework**: Laravel 11.x
-   **PHP**: 8.2+
-   **Database**: SQLite (development), easily configurable for MySQL/PostgreSQL
-   **Authentication**: Laravel Breeze with custom multi-guard authentication

### Frontend

-   **CSS Framework**: Tailwind CSS 3.x
-   **JavaScript**: Alpine.js for reactive components
-   **Build Tool**: Vite 6.x
-   **Forms**: Tailwind Forms plugin

### Development Tools

-   **Testing**: PestPHP with Laravel plugin
-   **Code Quality**: Laravel Pint for code formatting
-   **Package Management**: Composer (PHP), npm (JavaScript)
-   **Development Environment**: Laravel Sail support

## 📋 Requirements

-   PHP 8.2 or higher
-   Composer
-   Node.js & npm
-   SQLite (or MySQL/PostgreSQL for production)

## 🚀 Installation

1. **Clone the repository**

```bash
git clone https://github.com/your-username/healpoint.git
cd healpoint
```

2. **Install PHP dependencies**

```bash
composer install
```

3. **Install Node.js dependencies**

```bash
npm install
```

4. **Environment setup**

```bash
cp .env.example .env
php artisan key:generate
```

5. **Database setup**

```bash
touch database/database.sqlite
php artisan migrate --seed
```

6. **Build frontend assets**

```bash
npm run build
# or for development
npm run dev
```

7. **Start the development server**

```bash
php artisan serve
```

Visit `http://localhost:8000` to access the application.

## 🗄️ Database Schema

### Core Tables

-   **users**: Patient user accounts
-   **doctors**: Doctor profiles and credentials
-   **admins**: Administrative users
-   **patients**: Patient information
-   **appointments**: Appointment records
-   **specializations**: Medical specializations
-   **subscriptions**: Doctor subscription management
-   **doctor_unavailabilities**: Doctor time-off periods
-   **testimonials**: Patient feedback system

### Key Relationships

-   Doctors belong to specializations
-   Appointments link doctors and patients
-   Subscriptions track doctor access
-   Admin users manage specializations

## 🎯 Usage

### For Patients

1. Register/login to the platform
2. Browse available doctors by specialization
3. View doctor profiles and availability
4. Book appointments
5. Manage your profile and appointment history

### For Doctors

1. Register and submit verification documents
2. Wait for admin approval
3. Complete profile with specialization, experience, and availability
4. Manage subscription status
5. View and manage appointments
6. Update availability and working hours

### For Administrators

1. Login to admin dashboard
2. Review and approve doctor registrations
3. Manage specializations and system users
4. Monitor appointments and system analytics
5. Oversee subscription management

## 🧪 Testing

Run the test suite using PestPHP:

```bash
./vendor/bin/pest
```

For specific test types:

```bash
./vendor/bin/pest --testsuite=Feature
./vendor/bin/pest --testsuite=Unit
```

## 📁 Project Structure

```
app/
├── Http/Controllers/     # Application controllers
├── Models/              # Eloquent models
├── Policies/            # Authorization policies
└── Providers/           # Service providers

database/
├── migrations/          # Database migrations
├── factories/           # Model factories
└── seeders/            # Database seeders

resources/
├── views/              # Blade templates
├── css/                # Stylesheets
└── js/                 # JavaScript files

routes/
├── web.php             # Web routes
└── auth.php            # Authentication routes
```

## 🔧 Configuration

### Environment Variables

Key environment variables to configure:

```env
APP_NAME=HealPoint
APP_URL=http://localhost

DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/to/database.sqlite

MAIL_MAILER=smtp
# Configure mail settings for notifications
```

### Custom Guards

The application uses custom authentication guards:

-   `web`: Patient authentication
-   `doctor`: Doctor authentication
-   `admin`: Administrator authentication

## 🚢 Deployment

### Production Setup

1. Configure production environment variables
2. Set up proper database (MySQL/PostgreSQL)
3. Configure mail service
4. Set up SSL certificates
5. Configure web server (Apache/Nginx)
6. Run production builds: `npm run build`
7. Optimize Laravel: `php artisan optimize`

### Docker Support

The project includes Laravel Sail for Docker development:

```bash
./vendor/bin/sail up
./vendor/bin/sail artisan migrate --seed
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🎯 Roadmap

-   [ ] Mobile application development
-   [ ] Telemedicine integration
-   [ ] Payment gateway integration
-   [ ] Multi-language support
-   [ ] Advanced analytics dashboard
-   [ ] API development for third-party integrations
-   [ ] Real-time notifications system

## 📞 Support

For support and questions:

-   Create an issue on GitHub
-   Contact the development team
-   Check the documentation

---

**HealPoint** - Connecting Healthcare, Simplifying Lives ❤️
