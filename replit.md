# نظام حصر معاملات منصة إحكام (Ehkam Transaction Management System)

## Overview

This is an Arabic-language transaction management system for the Ehkam platform. The application allows users to track and manage transactions with features including location management, file attachments, transaction recommendations, user management, statistics, and notifications.

The system follows a client-server architecture with:
- HTML/CSS/Bootstrap 5.3/JavaScript frontend (no frameworks)
- ASP.NET Core 8.0 Web API backend
- PostgreSQL database for data persistence

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: Pure HTML/CSS/JavaScript with Bootstrap 5.3 RTL
- **Styling**: Custom CSS with Arabic (RTL) layout support, green theme (#008769, #3B773B)
- **Font**: Tajawal (Google Fonts) for Arabic text rendering
- **Icons**: Bootstrap Icons
- **Location**: `EhkamSystem/EhkamApp/wwwroot/`

Key files:
- `wwwroot/index.html` - Main HTML with all UI components and modals
- `wwwroot/css/style.css` - Custom styles with green theme
- `wwwroot/js/app.js` - JavaScript with all API calls and UI logic

### Backend Architecture
- **Framework**: ASP.NET Core 8.0 Web API
- **ORM**: Entity Framework Core 8.0.11 with Npgsql for PostgreSQL
- **Excel Export**: ClosedXML 0.104.2
- **API Pattern**: RESTful JSON API with `/api` prefix
- **File Handling**: Built-in IFormFile for file uploads, stored in `/uploads` directory
- **Port**: 5000

Key API Controllers:
- `TransactionsController` - CRUD, archive/unarchive, export, statistics
- `UsersController` - CRUD and login
- `LocationsController` - CRUD for locations
- `NotificationsController` - Notifications management

### Database Design
- **Database**: PostgreSQL (via Entity Framework Core + Npgsql)
- **Connection**: Uses `DATABASE_URL` environment variable (parsed from URL format)
- **Tables**: locations, users, transactions, notifications

**Core Tables**:
1. `locations` - Reference table for location data (Saudi Arabian cities)
2. `users` - System users with roles (admin/user)
3. `transactions` - Main transaction records
4. `notifications` - System notifications

**Default Admin**: admin / admin123

### Authentication
- Simple username/password authentication via API
- Role-based access control (admin, user)

## Project Structure

```
EhkamSystem/EhkamApp/
├── Program.cs              - Main entry point, database setup
├── EhkamApp.csproj        - Project file with NuGet packages
├── Controllers/
│   ├── TransactionsController.cs
│   ├── UsersController.cs
│   ├── LocationsController.cs
│   └── NotificationsController.cs
├── Models/
│   ├── Transaction.cs
│   ├── User.cs
│   ├── Location.cs
│   └── Notification.cs
├── Data/
│   └── AppDbContext.cs    - Entity Framework DbContext
├── wwwroot/
│   ├── index.html         - Main HTML file
│   ├── css/style.css      - Custom styles
│   └── js/app.js          - JavaScript application
└── uploads/               - File uploads directory
```

## External Dependencies

### Database
- **PostgreSQL**: Primary database, connected via `DATABASE_URL` environment variable

### NuGet Packages
| Package | Version | Purpose |
|---------|---------|---------|
| Npgsql.EntityFrameworkCore.PostgreSQL | 8.0.11 | PostgreSQL provider for EF Core |
| Microsoft.EntityFrameworkCore.Design | 8.0.11 | EF Core design-time tools |
| ClosedXML | 0.104.2 | Excel file generation |

### External Services
- **Google Fonts**: Tajawal font family for Arabic typography
- **Bootstrap CDN**: Bootstrap 5.3 RTL and Bootstrap Icons

### Environment Variables Required
- `DATABASE_URL` - PostgreSQL connection string (URL format supported)

## Recent Changes

- **2025-12-27**: Converted from React + Node.js/Express to ASP.NET Core 8.0 + vanilla JavaScript
  - Created ASP.NET Core Web API project
  - Implemented Entity Framework Core with PostgreSQL
  - Created all API controllers (Transactions, Users, Locations, Notifications)
  - Built HTML/CSS/Bootstrap frontend with same features
  - Added Excel export with ClosedXML
  - Maintained same database schema and existing data
