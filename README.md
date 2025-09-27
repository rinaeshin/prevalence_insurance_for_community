# Insurance Product API with React Frontend

A comprehensive insurance product management system built with Spring Boot backend and React frontend.

## 🚀 Features

### Backend (Spring Boot)
- **RESTful API** for insurance product management
- **JPA/Hibernate** for database operations
- **Flyway** for database migrations
- **Spring Security** with API key authentication
- **Swagger/OpenAPI** documentation
- **H2 Database** for development (PostgreSQL support for production)

### Frontend (React)
- **Modern UI** with responsive design
- **Login System** with authentication
- **Medical Records Management** for patient data
- **Product Recommendations** with insurance products
- **Mobile-optimized** interface (390px max width)

## 🛠️ Tech Stack

### Backend
- Java 17+
- Spring Boot 3.3.3
- Spring Data JPA
- Spring Security
- H2 Database (dev) / PostgreSQL (prod)
- Flyway
- Swagger/OpenAPI 3

### Frontend
- React 18
- Vite
- Modern CSS with gradients
- Responsive design

## 📋 Prerequisites

- Java 17 or higher
- Node.js 16+ (for frontend development)
- Git

## 🚀 Quick Start

### 1. Clone the repository
```bash
git clone <repository-url>
cd insurance
```

### 2. Run the application
```bash
./gradlew bootRun --args='--spring.profiles.active=dev'
```

### 3. Access the application
- **React Frontend**: http://localhost:8080/
- **API Documentation**: http://localhost:8080/swagger-ui/index.html
- **API Endpoints**: http://localhost:8080/api/v1/products

## 📚 API Documentation

### Public API Endpoints

#### Get Products
```bash
GET /api/v1/products
Headers: X-API-Key: dev-public-key
```

#### Get Product by ID
```bash
GET /api/v1/products/{id}
Headers: X-API-Key: dev-public-key
```

### Admin API Endpoints

#### Create Product
```bash
POST /api/v1/admin/products
Content-Type: application/json
Authorization: Basic (username/password)

{
  "name": "Product Name",
  "monthlyPremium": 25000,
  "company": "Insurance Company",
  "description": "Product description",
  "benefits": ["Benefit 1", "Benefit 2"]
}
```

#### Update Product
```bash
PATCH /api/v1/admin/products/{id}
Content-Type: application/json
Authorization: Basic (username/password)

{
  "name": "Updated Product Name",
  "monthlyPremium": 30000
}
```

## 🔧 Configuration

### Environment Variables
- `PUBLIC_API_KEY`: API key for public endpoints (default: "dev-public-key")
- `DATABASE_URL`: Database connection URL
- `DATABASE_USERNAME`: Database username
- `DATABASE_PASSWORD`: Database password

### Profiles
- **dev**: Uses H2 in-memory database
- **prod**: Uses PostgreSQL database

## 📱 Frontend Features

### Login System
- Modern gradient design
- Form validation
- Responsive layout

### Medical Records
- Patient information management
- Medical history tracking
- Record organization

### Product Recommendations
- Insurance product cards
- Company logos and branding
- Benefit listings
- Price information

## 🗄️ Database Schema

### Products Table
- `id` (UUID, Primary Key)
- `name` (VARCHAR)
- `monthly_premium` (INTEGER)
- `company` (VARCHAR)
- `company_logo_url` (VARCHAR)
- `description` (TEXT)
- `product_url` (VARCHAR)
- `tags` (JSON)
- `status` (VARCHAR)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

### Product Benefits Table
- `product_id` (UUID, Foreign Key)
- `benefit` (VARCHAR)
- Composite Primary Key (product_id, benefit)

## 🚀 Deployment

### Development
```bash
./gradlew bootRun --args='--spring.profiles.active=dev'
```

### Production
```bash
./gradlew bootRun --args='--spring.profiles.active=prod'
```

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📞 Support

For support, please open an issue in the repository or contact the development team.
