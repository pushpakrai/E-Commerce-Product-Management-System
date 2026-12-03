# 🛒 E-Commerce Product Management System

<p align="center">
  <img src="readme-files/ecommerce-backend-banner.png" alt="E-Commerce Product Management System Architecture" width="100%">
</p>

<p align="center">
  <b>A RESTful E-Commerce Backend built with Node.js, Express.js, MongoDB, and AWS.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-Backend-green?logo=node.js" alt="Node.js">
  <img src="https://img.shields.io/badge/Express.js-Framework-black?logo=express" alt="Express.js">
  <img src="https://img.shields.io/badge/MongoDB-Database-green?logo=mongodb" alt="MongoDB">
  <img src="https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws" alt="AWS">
  <img src="https://img.shields.io/badge/Razorpay-Payment-blue" alt="Razorpay">
  <img src="https://img.shields.io/badge/JavaScript-ES6-yellow?logo=javascript" alt="JavaScript">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License">
</p>

## 📌 Overview

The **E-Commerce Product Management System** is a backend application developed using Node.js and Express.js to support essential e-commerce operations.

It provides RESTful APIs for managing users, products, categories, orders, and payments.

The application integrates:

- 🍃 MongoDB for database management.
- ☁️ AWS S3 for product image storage.
- 📨 AWS SQS for asynchronous order processing.
- 💳 Razorpay for payment integration.
- 🔐 Authentication and middleware-based request handling.

The project uses a modular backend architecture with dedicated controllers, models, routes, middleware, validators, and background workers.

## ✨ Key Features

### 👤 User Authentication
- User registration and authentication.
- Authentication middleware for protected routes.
- Dedicated authentication controllers and user models.

### 📦 Product Management
- Create, retrieve, update, and delete products.
- Product categorization.
- Dynamic product filtering.
- Search based on size, category, price, and featured status.
- Product image storage using AWS S3.

### 🗂️ Category Management
- Category management APIs.
- Category-related request validation.
- Dedicated category controllers and routes.

### 🛍️ Order Management
- Shopping cart order processing.
- Stock availability verification.
- Order status management.
- Asynchronous order processing using AWS SQS.
- Background order processing through dedicated workers.

### 💳 Payment Integration
- Razorpay payment gateway integration.
- Payment processing APIs.
- Dedicated payment controllers and models.

### ☁️ Cloud Integration
- AWS S3 for image storage.
- AWS SQS for message-based order processing.
- MongoDB for application data persistence.

### 🛡️ Backend Architecture
- Modular MVC-style organization.
- Reusable middleware.
- Request validation.
- Centralized API response helper.
- Separation of routes, controllers, and models.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend JavaScript runtime |
| Express.js | REST API framework |
| MongoDB | NoSQL database |
| AWS S3 | Product image storage |
| AWS SQS | Asynchronous message processing |
| Razorpay | Payment gateway |
| JavaScript | Application development |
| Postman | API testing |

## 🏗️ Project Architecture

```text
E-Commerce-Product-Management-System/
│
├── constants/
│   └── index.js
│
├── controllers/
│   ├── AuthController.js
│   ├── CategoryController.js
│   ├── CommonController.js
│   ├── OrderController.js
│   ├── PaymentController.js
│   └── ProductController.js
│
├── helpers/
│   └── apiResponse.js
│
├── middlewares/
│   ├── auth.js
│   ├── order.js
│   ├── product.js
│   └── user.js
│
├── models/
│   ├── category.js
│   ├── order.js
│   ├── payment.js
│   ├── product.js
│   └── user.js
│
├── readme-files/
│   └── ecommerce-backend-banner.png
│
├── routes/
│   ├── api.js
│   ├── auth.js
│   ├── category.js
│   ├── common.js
│   ├── order.js
│   ├── payment.js
│   └── product.js
│
├── validators/
│   └── CategoryRouteValidations.js
│
├── workers/
│   └── orderWorker.js
│
├── .env.example
├── .gitignore
├── app.js
├── package.json
├── package-lock.json
├── LICENSE
└── README.MD
```

## 🔄 Application Workflow

1. **Client Request:** A frontend application or API client sends an HTTP request.
2. **Routing:** Express.js routes the request to the appropriate module.
3. **Middleware:** Applicable authentication and validation middleware process requests.
4. **Controller:** The controller handles the requested business operation.
5. **Database:** MongoDB stores and retrieves application data.
6. **Cloud Storage:** AWS S3 manages product image storage.
7. **Order Processing:** AWS SQS supports asynchronous order processing through background workers.
8. **Payment:** Razorpay handles payment-related operations.
9. **API Response:** The application returns a response to the client.

## ⚙️ Installation and Setup

### 1️⃣ Prerequisites

Install or configure the following:

- Node.js and npm
- MongoDB (local installation or cloud instance)
- AWS account with configured S3 and SQS resources
- Razorpay account for payment integration
- Postman for API testing

### 2️⃣ Clone the Repository

```bash
git clone https://github.com/pushpakrai/E-Commerce-Product-Management-System.git
```

Navigate to the project directory:

```bash
cd E-Commerce-Product-Management-System
```

### 3️⃣ Install Dependencies

```bash
npm install
```

### 4️⃣ Configure Environment Variables

Create a `.env` file in the project's root directory.

Use the following template and replace the placeholders with your own credentials:

```env
# MongoDB Configuration
DATABASE=mongodb://localhost:27017/ecommerce

# Authentication
SECRET=your_secure_secret

# AWS Configuration
AWS_ACCESS_KEY=your_aws_access_key
AWS_SECRET_KEY=your_aws_secret_key
AWS_REGION=your_aws_region

# Razorpay Configuration
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_SECRET=your_razorpay_secret

# AWS SQS Configuration
ORDER_PROCESSING=your_sqs_queue_url
```

**🔐 Security Notice:** Never commit your actual `.env` file, passwords, API keys, AWS credentials, or payment secrets to GitHub.

### 5️⃣ Run the Application

Check the scripts configured in `package.json`.

If a start script exists:

```bash
npm start
```

Alternatively, start the application using its entry point:

```bash
node app.js
```

## 🧪 API Testing with Postman

Postman can be used to test the application's REST API endpoints.

Testing areas include:

- 👤 Authentication APIs
- 📦 Product management APIs
- 🗂️ Category management APIs
- 🛍️ Order processing APIs
- 💳 Payment integration APIs

### 📬 Postman Collection

Import the Postman collection into your Postman workspace and configure your own environment variables and credentials.

**Security:** Do not publish personal Postman API keys, access tokens, or collection URLs containing embedded access keys.

## 🔐 Security Best Practices

- Store sensitive credentials in environment variables.
- Keep `.env` excluded from Git.
- Never expose AWS secret access keys.
- Never publish Razorpay secret credentials.
- Use secure authentication secrets.
- Validate incoming API requests.
- Keep dependencies updated.
- Avoid committing API keys or private configuration files.
- Rotate credentials immediately if they are accidentally exposed.

## 🚀 Future Improvements

Potential enhancements include:

- Automated unit and integration testing.
- API documentation using Swagger/OpenAPI.
- Docker-based deployment.
- CI/CD pipeline integration.
- Improved application logging and monitoring.
- Caching for frequently accessed products.
- Enhanced API rate limiting.

## 👨‍💻 Author

**Pushpak Rai**

Software Engineer | Backend Developer

📍 Pune, Maharashtra, India

- 💼 LinkedIn: [Pushpak Rai](https://www.linkedin.com/in/pushpak-rai-0ab3a3200/)
- 💻 GitHub: [pushpakrai](https://github.com/pushpakrai)

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file in the root directory for the complete license terms.

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

Feedback, suggestions, and contributions are welcome!

---

<p align="center">
  <b>Built with ❤️ using Node.js, Express.js, MongoDB, and AWS.</b>
</p>
