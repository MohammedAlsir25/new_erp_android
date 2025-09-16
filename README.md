# TAJ AL AMAL ERP System

A comprehensive Enterprise Resource Planning (ERP) system built with Flutter for multi-platform support, specifically designed for TAJ AL AMAL company to streamline business operations.

## Features

### 🏢 Dashboard
- Overview of key business metrics
- Real-time financial summaries (income, expenses, balance)
- Recent transactions display
- Quick access to all modules

### 👥 Customer Relationship Management (CRM)
- Customer database management
- Add, edit, and delete customer records
- Customer contact information tracking
- Email and phone validation

### 🛒 Sales Management
- Create and manage sales orders
- Link sales to customers and products
- Track sale status (Pending, Completed, Cancelled)
- Automatic total calculation

### 📦 Inventory Management
- Product catalog management
- Stock level tracking
- Product categorization
- Price and description management

### 💰 Accounting
- Transaction recording (income and expenses)
- Financial reporting
- Category-based transaction organization
- Balance calculations

### 👨‍💼 Human Resources (HR)
- Employee database management
- Position and department tracking
- Salary information
- Hire date recording

### 🔐 User Authentication
- Secure user registration and login
- Email verification system
- Password validation
- User session management

## Technology Stack

- **Framework**: Flutter (Dart)
- **State Management**: Provider
- **Database**: SQLite (sqflite) for local storage
- **Additional Libraries**:
  - `intl`: Internationalization support
  - `shared_preferences`: Local data persistence
  - `path_provider`: File system access
  - `email_validator`: Email validation
  - `sqflite_common_ffi`: Cross-platform SQLite support
  - `mongo_dart`: MongoDB integration (for future cloud features)

## Installation

### Prerequisites
- Flutter SDK (version 3.0.0 or higher)
- Dart SDK (version 2.19.0 or higher)
- Android Studio or Xcode (for mobile development)
- Git

### Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone https://github.com/MohammedAlsir25/new_erp_android.git
   cd new_erp_android
   ```

2. **Install dependencies**:
   ```bash
   flutter pub get
   ```

3. **Run the app**:
   - For Android:
     ```bash
     flutter run
     ```
   - For iOS (macOS only):
     ```bash
     flutter run --platform ios
     ```
   - For Web:
     ```bash
     flutter run -d chrome
     ```

## Project Structure

```
lib/
├── main.dart                 # Main application entry point
├── database/
│   └── database_helper.dart  # SQLite database operations
├── models/
│   ├── customer.dart         # Customer data model
│   ├── employee.dart         # Employee data model
│   ├── product.dart          # Product data model
│   ├── sale.dart             # Sale data model
│   ├── transaction.dart      # Transaction data model
│   └── user.dart             # User data model
└── inventory_module.dart     # Inventory management logic
```

## Database Schema

The app uses SQLite for local data storage with the following main tables:
- **Users**: User authentication and profile information
- **Customers**: Customer contact and details
- **Products**: Product catalog with pricing and inventory
- **Sales**: Sales transactions linking customers and products
- **Transactions**: Financial transactions for accounting
- **Employees**: HR information for staff management

## Usage

1. **First Time Setup**:
   - Launch the app
   - Create a new account or sign up
   - Verify your email address

2. **Navigation**:
   - Use the sidebar navigation to switch between modules
   - Dashboard provides an overview of all business data
   - Each module allows CRUD operations on respective data

3. **Data Management**:
   - Add new records using the "Add" buttons
   - Edit existing records by clicking the edit icon
   - Delete records with confirmation dialogs
   - All changes are automatically saved to local database

## Development

### Running Tests
```bash
flutter test
```

### Code Analysis
```bash
flutter analyze
```

### Building for Production
```bash
# Android APK
flutter build apk --release

# iOS (macOS only)
flutter build ios --release

# Web
flutter build web --release
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Future Enhancements

- [ ] Cloud synchronization with MongoDB
- [ ] Advanced reporting and analytics
- [ ] Barcode scanning for inventory
- [ ] Multi-language support
- [ ] Push notifications
- [ ] API integration for external services
- [ ] Advanced user role management

## License

This project is proprietary software for TAJ AL AMAL company. All rights reserved.

## Support

For support or questions, please contact the development team at [contact information].

## Version History

- **v1.0.0** (Current)
  - Initial release with core ERP functionality
  - Local database implementation
  - Multi-platform Flutter app
  - User authentication system
