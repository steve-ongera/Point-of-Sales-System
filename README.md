# Point of Sales System

A modern, full-stack Point of Sales (POS) system built with Django, Django Rest Framework, Vue.js, and PostgreSQL.

## 👨‍💻 Developer Information

**Developer:** Steve Ongera  
**Email:** steveongera001@gmail.com  
**Phone:** +254112284093  
**GitHub:** [@steveongera](https://github.com/steveongera)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

This Point of Sales (POS) system is a comprehensive solution designed for retail businesses to manage inventory, process transactions, and track sales efficiently. The system features a modern web interface with real-time updates and robust backend API.

### Key Capabilities

- **Inventory Management:** Complete CRUD operations for products and stock tracking
- **Transaction Processing:** Fast and secure checkout with multiple payment methods
- **User Management:** Role-based access control for administrators and cashiers
- **Reporting:** Sales analytics and transaction history
- **Responsive Design:** Works seamlessly on desktop and mobile devices

---

## ✨ Features

### 🛍️ Product Inventory Management

- Add, edit, and delete products with detailed information
- Track product quantities and stock levels
- Product categorization and search functionality
- Barcode/SKU management
- Low stock alerts and notifications
- Bulk product import/export

### 💳 Transaction Management

- Process sales transactions with shopping cart functionality
- View comprehensive transaction history
- Transaction search and filtering by:
  - Date range
  - Transaction ID
  - Customer name
  - Payment status
- Detailed transaction breakdown showing:
  - Individual product quantities
  - Unit prices and totals
  - Payment methods
  - Tax calculations
- Generate receipts and invoices
- Support for refunds and returns

### 👥 User Management

- Secure authentication and authorization
- Role-based permissions (Admin, Manager, Cashier)
- User account management:
  - Create and edit user profiles
  - Assign roles and permissions
  - Deactivate/activate accounts
- Activity logging and audit trails

### 💼 Cashier Interface

- Intuitive point-of-sale terminal
- Quick product search and barcode scanning
- Real-time cart updates
- Multiple payment method support
- Customer information management
- Print receipt functionality
- End-of-day reports

### 📊 Reporting & Analytics

- Daily, weekly, and monthly sales reports
- Top-selling products analysis
- Revenue tracking and trends
- Inventory turnover reports
- User performance metrics

---

## 🛠️ Technology Stack

### Backend
- **Framework:** Django 4.x
- **API:** Django Rest Framework (DRF)
- **Database:** PostgreSQL 14+
- **Package Manager:** Poetry
- **Authentication:** JWT (JSON Web Tokens)
- **CORS:** django-cors-headers

### Frontend
- **Framework:** Vue.js 3.x
- **State Management:** Vuex/Pinia
- **Routing:** Vue Router
- **HTTP Client:** Axios
- **UI Framework:** Vuetify/Bootstrap Vue
- **Build Tool:** Vite/Vue CLI

### Development Tools
- **Code Quality:** ESLint, Prettier, Black
- **Testing:** Pytest, Jest
- **Version Control:** Git

---

## 📁 Project Structure
```
pos-system/
│
├── backend/                          # Django Backend
│   ├── api/                          # API Application
│   │   ├── migrations/               # Database migrations
│   │   ├── models/                   # Data models
│   │   │   ├── __init__.py
│   │   │   ├── product.py           # Product model
│   │   │   ├── transaction.py       # Transaction model
│   │   │   └── user.py              # User model
│   │   ├── serializers/             # DRF Serializers
│   │   │   ├── __init__.py
│   │   │   ├── product_serializer.py
│   │   │   ├── transaction_serializer.py
│   │   │   └── user_serializer.py
│   │   ├── views/                   # API Views
│   │   │   ├── __init__.py
│   │   │   ├── product_views.py
│   │   │   ├── transaction_views.py
│   │   │   └── user_views.py
│   │   ├── urls.py                  # API URL routing
│   │   ├── permissions.py           # Custom permissions
│   │   ├── filters.py               # Query filters
│   │   └── utils.py                 # Utility functions
│   │
│   ├── config/                      # Project Configuration
│   │   ├── __init__.py
│   │   ├── settings.py              # Django settings
│   │   ├── urls.py                  # Root URL configuration
│   │   ├── wsgi.py                  # WSGI configuration
│   │   └── asgi.py                  # ASGI configuration
│   │
│   ├── media/                       # Uploaded files
│   ├── static/                      # Static files (CSS, JS, images)
│   ├── tests/                       # Backend tests
│   │   ├── test_models.py
│   │   ├── test_views.py
│   │   └── test_serializers.py
│   │
│   ├── manage.py                    # Django management script
│   ├── pyproject.toml               # Poetry dependencies
│   ├── poetry.lock                  # Lock file for dependencies
│   ├── .env.example                 # Environment variables template
│   └── pytest.ini                   # Pytest configuration
│
├── frontend/                        # Vue.js Frontend
│   ├── public/                      # Public assets
│   │   ├── index.html
│   │   └── favicon.ico
│   │
│   ├── src/                         # Source code
│   │   ├── assets/                  # Images, fonts, styles
│   │   │   ├── images/
│   │   │   ├── styles/
│   │   │   └── fonts/
│   │   │
│   │   ├── components/              # Reusable components
│   │   │   ├── common/              # Common components
│   │   │   │   ├── Header.vue
│   │   │   │   ├── Footer.vue
│   │   │   │   ├── Sidebar.vue
│   │   │   │   └── LoadingSpinner.vue
│   │   │   ├── products/            # Product components
│   │   │   │   ├── ProductList.vue
│   │   │   │   ├── ProductCard.vue
│   │   │   │   └── ProductForm.vue
│   │   │   ├── transactions/        # Transaction components
│   │   │   │   ├── TransactionList.vue
│   │   │   │   ├── TransactionDetail.vue
│   │   │   │   └── Cart.vue
│   │   │   └── users/               # User components
│   │   │       ├── UserList.vue
│   │   │       └── UserForm.vue
│   │   │
│   │   ├── views/                   # Page views
│   │   │   ├── Dashboard.vue
│   │   │   ├── Products.vue
│   │   │   ├── Transactions.vue
│   │   │   ├── Cashier.vue
│   │   │   ├── Users.vue
│   │   │   ├── Reports.vue
│   │   │   └── Login.vue
│   │   │
│   │   ├── router/                  # Vue Router
│   │   │   └── index.js
│   │   │
│   │   ├── store/                   # Vuex/Pinia Store
│   │   │   ├── index.js
│   │   │   ├── modules/
│   │   │   │   ├── products.js
│   │   │   │   ├── transactions.js
│   │   │   │   └── users.js
│   │   │   └── actions.js
│   │   │
│   │   ├── services/                # API services
│   │   │   ├── api.js               # Axios configuration
│   │   │   ├── productService.js
│   │   │   ├── transactionService.js
│   │   │   └── authService.js
│   │   │
│   │   ├── utils/                   # Utility functions
│   │   │   ├── formatters.js
│   │   │   ├── validators.js
│   │   │   └── helpers.js
│   │   │
│   │   ├── App.vue                  # Root component
│   │   └── main.js                  # Application entry point
│   │
│   ├── tests/                       # Frontend tests
│   │   ├── unit/
│   │   └── e2e/
│   │
│   ├── package.json                 # NPM dependencies
│   ├── package-lock.json
│   ├── vite.config.js               # Vite configuration
│   ├── .env.example                 # Environment variables template
│   └── vue.config.js                # Vue CLI configuration
│
├── docs/                            # Documentation
│   ├── API.md                       # API documentation
│   ├── DEPLOYMENT.md                # Deployment guide
│   └── USER_GUIDE.md                # User manual
│
├── scripts/                         # Utility scripts
│   ├── setup.sh                     # Initial setup script
│   ├── backup.sh                    # Database backup script
│   └── deploy.sh                    # Deployment script
│
├── .gitignore                       # Git ignore file
├── .env.example                     # Environment variables template
├── docker-compose.yml               # Docker compose configuration
├── Dockerfile                       # Docker configuration
└── README.md                        # This file
```

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Python:** 3.9 or higher
- **Poetry:** Latest version ([Installation Guide](https://python-poetry.org/docs/#installation))
- **Node.js:** 16.x or higher
- **npm:** 8.x or higher
- **PostgreSQL:** 14.x or higher
- **Git:** Latest version

---

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd pos-system
```

### 2. Backend Setup

#### Install Poetry (if not already installed)
```bash
curl -sSL https://install.python-poetry.org | python3 -
```

#### Navigate to Backend Directory
```bash
cd backend
```

#### Install Dependencies
```bash
poetry install
```

#### Activate Virtual Environment
```bash
poetry shell
```

#### Create Environment File
```bash
cp .env.example .env
```

Edit `.env` and configure your settings:
```env
# Django Settings
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# Database Settings
DB_NAME=pos_database
DB_USER=postgres
DB_PASSWORD=your-password
DB_HOST=localhost
DB_PORT=5432

# CORS Settings
CORS_ALLOWED_ORIGINS=http://localhost:8080,http://127.0.0.1:8080

# JWT Settings
JWT_SECRET_KEY=your-jwt-secret-key
JWT_EXPIRATION_DELTA=3600
```

#### Create PostgreSQL Database
```bash
# Login to PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE pos_database;

# Create user (if needed)
CREATE USER pos_user WITH PASSWORD 'your-password';

# Grant privileges
GRANT ALL PRIVILEGES ON DATABASE pos_database TO pos_user;

# Exit
\q
```

#### Run Migrations
```bash
poetry run python manage.py makemigrations
poetry run python manage.py migrate
```

#### Create Superuser
```bash
poetry run python manage.py createsuperuser
```

#### Load Initial Data (Optional)
```bash
poetry run python manage.py loaddata fixtures/initial_data.json
```

#### Run Development Server
```bash
poetry run python manage.py runserver
```

The backend API will be available at `http://localhost:8000`

### 3. Frontend Setup

#### Open New Terminal and Navigate to Frontend Directory
```bash
cd frontend
```

#### Install Dependencies
```bash
npm install
```

#### Create Environment File
```bash
cp .env.example .env
```

Edit `.env` and configure:
```env
VUE_APP_API_URL=http://localhost:8000/api
VUE_APP_ENVIRONMENT=development
```

#### Run Development Server
```bash
npm run serve
```

The frontend will be available at `http://localhost:8080`

---

## ⚙️ Configuration

### Database Configuration

Update `backend/config/settings.py`:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.getenv('DB_NAME', 'pos_database'),
        'USER': os.getenv('DB_USER', 'postgres'),
        'PASSWORD': os.getenv('DB_PASSWORD', ''),
        'HOST': os.getenv('DB_HOST', 'localhost'),
        'PORT': os.getenv('DB_PORT', '5432'),
    }
}
```

### CORS Configuration

Update CORS settings in `settings.py`:
```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:8080",
    "http://127.0.0.1:8080",
]
```

### API Endpoints Configuration

Frontend API configuration in `frontend/src/services/api.js`:
```javascript
import axios from 'axios';

const API_URL = process.env.VUE_APP_API_URL || 'http://localhost:8000/api';

const api = axios.create({
  baseURL: API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

export default api;
```

---

## 💻 Usage

### Accessing the Application

1. **Admin Dashboard:** `http://localhost:8080/admin`
   - Login with superuser credentials
   - Manage users, products, and view reports

2. **Cashier Interface:** `http://localhost:8080/cashier`
   - Login with cashier credentials
   - Process transactions and view history

3. **API Documentation:** `http://localhost:8000/api/docs`
   - Interactive API documentation (Swagger/ReDoc)

### Common Operations

#### Adding a Product

1. Navigate to Products page
2. Click "Add New Product"
3. Fill in product details (name, price, quantity, etc.)
4. Click "Save"

#### Processing a Transaction

1. Login as cashier
2. Search and add products to cart
3. Review cart items
4. Enter customer information (optional)
5. Select payment method
6. Complete transaction

#### Viewing Reports

1. Login as admin/manager
2. Navigate to Reports section
3. Select report type and date range
4. View or export report

---

## 📚 API Documentation

### Authentication Endpoints
```
POST /api/auth/login/          # User login
POST /api/auth/logout/         # User logout
POST /api/auth/refresh/        # Refresh JWT token
POST /api/auth/register/       # User registration
```

### Product Endpoints
```
GET    /api/products/          # List all products
POST   /api/products/          # Create new product
GET    /api/products/{id}/     # Get product details
PUT    /api/products/{id}/     # Update product
DELETE /api/products/{id}/     # Delete product
GET    /api/products/search/   # Search products
```

### Transaction Endpoints
```
GET    /api/transactions/      # List all transactions
POST   /api/transactions/      # Create new transaction
GET    /api/transactions/{id}/ # Get transaction details
PUT    /api/transactions/{id}/ # Update transaction
DELETE /api/transactions/{id}/ # Delete transaction
GET    /api/transactions/filter/ # Filter transactions
```

### User Endpoints
```
GET    /api/users/             # List all users
POST   /api/users/             # Create new user
GET    /api/users/{id}/        # Get user details
PUT    /api/users/{id}/        # Update user
DELETE /api/users/{id}/        # Delete user
```

For detailed API documentation, visit `http://localhost:8000/api/docs` when the server is running.

---

## 🧪 Testing

### Backend Tests
```bash
cd backend

# Run all tests
poetry run pytest

# Run with coverage
poetry run pytest --cov=api

# Run specific test file
poetry run pytest tests/test_models.py
```

### Frontend Tests
```bash
cd frontend

# Run unit tests
npm run test:unit

# Run end-to-end tests
npm run test:e2e

# Run with coverage
npm run test:coverage
```

---

## 🚢 Deployment

### Production Checklist

- [ ] Set `DEBUG=False` in backend settings
- [ ] Configure production database
- [ ] Set up static file serving
- [ ] Configure HTTPS/SSL
- [ ] Set secure `SECRET_KEY`
- [ ] Enable security middleware
- [ ] Configure CORS for production domain
- [ ] Set up logging and monitoring
- [ ] Configure backup strategy

### Docker Deployment
```bash
# Build and run with Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f

# Stop containers
docker-compose down
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Support

For support, please contact:

**Steve Ongera**  
- Email: steveongera001@gmail.com
- Phone: +254112284093

---

## 🙏 Acknowledgments

- Django Documentation
- Vue.js Community
- Django Rest Framework
- All contributors and testers

---

**Built with ❤️ by Steve Ongera**