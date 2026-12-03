# E-Commerce Microservices Project Requirements

## 1. Project Overview

Build a learning-focused E-Commerce Microservices Backend using Python, Django REST Framework (DRF), PostgreSQL, and Docker..,

The application must follow a Microservices Architecture where each business domain operates as an independent service with its own Django application and dedicated PostgreSQL database.

The primary goal is to understand real-world microservices architecture, service isolation, API Gateway, JWT authentication, inter-service communication, Docker networking, and distributed system fundamentals.

This project will have two user roles:

- Admin
- User

## 2. Technology Stack

### Backend

- Python 3.12+
- Django
- Django REST Framework
- Django REST Framework SimpleJWT

### Database

- PostgreSQL
- Separate database for each microservice

### Infrastructure

- Docker
- Docker Compose
- Nginx (optional reverse proxy)

### Development Tools

- Postman
- Swagger / OpenAPI
- Git

### Future Technologies

- Redis
- Celery
- Event-driven communication

Do not introduce unnecessary technologies in the initial implementation.

## 3. Microservices Architecture

Create the following independent services:

1. API Gateway Service
2. Authentication Service
3. Product Service
4. Cart Service
5. Order Service
6. Payment Service

Each service must have:

- Its own Django project.
- Its own PostgreSQL database.
- Its own Docker container.
- Its own environment configuration.
- Its own API endpoints.
- Independent business logic.
- Independent database migrations.

Services must never directly access another service's database.

All external client requests must go through the API Gateway.

## 4. API Gateway Service

The API Gateway will act as the single entry point for all client requests.

### Responsibilities

- Receive all incoming HTTP requests.
- Route requests to the appropriate microservice.
- Validate JWT access tokens.
- Extract user ID and role from verified JWT claims.
- Forward authenticated user information to internal services.
- Apply basic request validation.
- Handle unauthorized and forbidden requests.
- Implement basic rate limiting.
- Provide centralized error handling.

### Routing

- `/api/auth/` → Authentication Service
- `/api/products/` → Product Service
- `/api/cart/` → Cart Service
- `/api/orders/` → Order Service
- `/api/payments/` → Payment Service

### Authentication

- Public endpoints must be accessible without authentication.
- Protected endpoints must require a valid access token.
- The gateway must reject invalid or expired tokens.
- The gateway must forward the original Authorization header to downstream services.

## 5. Authentication Service

This service will manage users, authentication, and authorization.

### Responsibilities

- User registration.
- User login.
- User logout / token blacklist.
- Access token generation.
- Refresh token generation.
- Token refresh.
- User profile management.
- Password change.
- User role management.

### User Roles

**Admin**

- Manage users.
- Change user roles.
- Access administrative endpoints.

**User**

- Register an account.
- Login and logout.
- Manage their own profile.
- Access customer-related functionality.

### Authentication Rules

- Use JWT authentication with SimpleJWT.
- Use access and refresh tokens.
- Store passwords using Django's secure password hashing.
- Only Admin users can create or promote other Admin users.
- Public registration must always create a normal User account.
- Never allow users to assign themselves the Admin role.

### Database

Database: `auth_db`

Suggested models:

- CustomUser
- UserProfile

## 6. Product Service

This service will manage product-related operations.

### Responsibilities

- Create products.
- Update products.
- Delete products.
- List products.
- Retrieve product details.
- Search products.
- Filter products by category.
- Manage product stock.

### Product Fields

- id
- name
- description
- price
- stock_quantity
- category
- image
- is_active
- created_at
- updated_at

### Authorization

Admin:

- Create products.
- Update products.
- Delete products.
- Manage product inventory.

User:

- View products.
- Search products.
- Filter products.
- View product details.

### Database

Database: `product_db`

Only the Product Service can modify product data.

## 7. Cart Service

This service will manage shopping carts.

### Responsibilities

- Create a cart for a user.
- Add products to cart.
- Remove products from cart.
- Update product quantities.
- Retrieve cart details.
- Calculate cart subtotal.
- Clear cart.

### Cart Rules

- Each user must have their own cart.
- Users can only access their own carts.
- Product availability must be checked through the Product Service.
- The cart must not trust prices submitted by the client.
- Product information must be retrieved from the Product Service.
- Cart quantity must not exceed available stock.

### Suggested Models

- Cart
- CartItem

### Database

Database: `cart_db`

## 8. Order Service

This service will manage customer orders.

### Responsibilities

- Create an order from the user's cart.
- Retrieve user order history.
- Retrieve individual order details.
- Update order status.
- Cancel eligible orders.
- Manage order items.
- Calculate order totals.

### Order Status

- PENDING
- CONFIRMED
- PROCESSING
- SHIPPED
- DELIVERED
- CANCELLED
- FAILED

### Order Rules

- Users can only view their own orders.
- Admin can view and manage all orders.
- Order creation must validate product availability.
- Order items must store product name and price snapshots.
- The order must not depend on the Cart Service database.
- An order must not be marked as paid until payment confirmation is received.
- Handle failures during communication with other services.

### Suggested Models

- Order
- OrderItem

### Database

Database: `order_db`

## 9. Payment Service

This service will manage payment-related operations.

For the initial learning version, implement a mock payment provider instead of integrating a real payment gateway.

### Responsibilities

- Create payment requests.
- Process mock payments.
- Retrieve payment details.
- Verify payment status.
- Handle payment failures.
- Maintain payment transaction history.
- Support payment status updates.

### Payment Status

- PENDING
- SUCCESS
- FAILED
- REFUNDED

### Payment Rules

- Each payment must be associated with an order.
- Users can only access their own payment information.
- Admin can view all payment transactions.
- Never trust payment status received directly from the client.
- Payment confirmation must be verified by the Payment Service.
- Prevent duplicate payment processing through idempotency.

### Suggested Models

- Payment
- PaymentTransaction

### Database

Database: `payment_db`

## 10. JWT Verification at Two Levels

JWT verification must happen at two different architectural levels.

### Level 1: API Gateway

The API Gateway must:

- Verify JWT signature.
- Verify token expiration.
- Verify token validity.
- Extract user ID and role.
- Reject unauthorized requests.
- Forward authentication information to the appropriate service.

### Level 2: Individual Microservices

Every protected microservice must independently verify JWT tokens.

The individual service must:

- Verify the JWT signature.
- Verify token expiration.
- Validate user identity.
- Enforce its own permissions.
- Enforce Admin/User role restrictions.

The services must never blindly trust user ID or role headers received from the Gateway.

For internal service communication, use a secure service-to-service authentication mechanism. Do not expose internal service endpoints publicly.

Use a shared JWT verification configuration based on a secure signing key or public-key verification.

## 11. Database Architecture

Each microservice must own a completely separate PostgreSQL database.

| Service        | Database   |
| -------------- | ---------- |
| Authentication | auth_db    |
| Product        | product_db |
| Cart           | cart_db    |
| Order          | order_db   |
| Payment        | payment_db |

### Database Rules

- No shared database between services.
- No cross-service foreign keys.
- No direct database queries across services.
- Each service manages its own migrations.
- Database credentials must be configured through environment variables.
- Use persistent Docker volumes.
- Database access must remain internal to the Docker network.

## 12. Docker Architecture

Use Docker Compose to manage all services and databases.

Each Django microservice must have its own Dockerfile.

### Required Containers

- api_gateway
- auth_service
- product_service
- cart_service
- order_service
- payment_service
- auth_db
- product_db
- cart_db
- order_db
- payment_db

### Docker Requirements

- Use Docker Compose.
- Create a dedicated internal Docker network.
- Configure service-to-service communication using Docker service names.
- Configure PostgreSQL health checks.
- Add service dependencies where necessary.
- Use environment variables.
- Use persistent database volumes.
- Expose only the API Gateway to the host machine.
- Keep internal microservice ports private.
- Provide separate development configuration where useful.

## 13. Inter-Service Communication

Initially, use synchronous HTTP REST communication between microservices.

Examples:

- Cart Service → Product Service: Validate product and stock.
- Order Service → Cart Service: Retrieve cart information.
- Order Service → Product Service: Validate product information.
- Order Service → Payment Service: Initiate payment.
- Payment Service → Order Service: Notify payment result.

### Communication Rules

- Set request timeouts.
- Handle connection failures.
- Handle unavailable services.
- Use consistent error responses.
- Avoid infinite request loops.
- Implement basic retry handling where appropriate.
- Prevent duplicate operations through idempotency.

Do not implement RabbitMQ or complex event-driven architecture in the initial version. Keep the design ready for future integration.

## 14. API Documentation

Every service must provide API documentation using Swagger / OpenAPI.

The API Gateway should expose a centralized API entry point for the client.

Document:

- Authentication requirements.
- Request parameters.
- Request body.
- Response format.
- HTTP status codes.
- Error responses.

## 15. Security Requirements

- Never commit `.env` files.
- Use environment variables for secrets.
- Use Django password hashing.
- Validate all incoming requests.
- Apply role-based access control.
- Prevent unauthorized database access.
- Use internal Docker networking.
- Do not trust client-submitted prices or payment statuses.
- Protect internal service endpoints.
- Prevent users from accessing other users' resources.
- Never expose database credentials or signing secrets in API responses.

## 16. Testing Requirements

Implement tests for:

- User registration.
- User login.
- JWT verification.
- Token expiration.
- Admin permissions.
- User permissions.
- Product CRUD.
- Cart operations.
- Order creation.
- Payment processing.
- Inter-service communication.
- Unauthorized access.
- Service failure handling.

Provide sample API requests for Postman.

## 17. Project Folder Structure

Use a clean monorepo structure.

```text
ecommerce-microservices/
│
├── api-gateway/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── config/
│
├── services/
│   ├── auth-service/
│   │   ├── Dockerfile
│   │   ├── requirements.txt
│   │   └── config/
│   │
│   ├── product-service/
│   ├── cart-service/
│   ├── order-service/
│   └── payment-service/
│
├── infrastructure/
│   └── docker/
│
├── docs/
│
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

Each service must have its own independent Django project structure and application modules.

## 18. Implementation Phases

Implement the project incrementally.

### Phase 1: Architecture and Infrastructure

- Create the monorepo.
- Create Dockerfiles.
- Configure Docker Compose.
- Configure PostgreSQL databases.
- Configure Docker networking.
- Verify that all containers start successfully.

### Phase 2: Authentication

- Implement Auth Service.
- Implement custom user model.
- Implement Admin and User roles.
- Implement JWT authentication.
- Implement token verification.

### Phase 3: API Gateway

- Implement request routing.
- Implement JWT verification.
- Implement authentication forwarding.
- Implement basic rate limiting.
- Connect all services.

### Phase 4: Product Service

- Implement product CRUD.
- Implement Admin/User permissions.
- Connect Product Service database.

### Phase 5: Cart Service

- Implement cart functionality.
- Connect Cart Service with Product Service.
- Implement cart ownership validation.

### Phase 6: Order Service

- Implement order creation.
- Integrate Cart and Product Services.
- Implement order status management.

### Phase 7: Payment Service

- Implement mock payment processing.
- Integrate Payment Service with Order Service.
- Implement payment status management.

### Phase 8: Testing and Documentation

- Test all services.
- Test JWT verification at both levels.
- Test inter-service communication.
- Test failure scenarios.
- Complete Swagger documentation.
- Complete README.

## 19. Important Development Instructions

Follow these rules throughout development:

1. Build one service at a time.
2. Keep every microservice independent.
3. Follow clean code principles.
4. Use reusable utility modules where appropriate.
5. Use Django REST Framework serializers and permissions.
6. Follow REST API conventions.
7. Keep business logic separate from views.
8. Use environment-based configuration.
9. Avoid unnecessary abstractions.
10. Do not implement the entire project in one step.
11. Explain important architectural decisions.
12. Write tests for each completed service.
13. Update project documentation after each phase.
14. Ensure the project can run using Docker Compose.

Before implementing anything, analyze the complete requirements and create:

- A detailed system architecture.
- A service responsibility document.
- A database ownership diagram.
- An API communication diagram.
- A Docker architecture diagram.
- An implementation roadmap.

Wait for approval before starting the implementation.

## 20. Learning Objectives

By completing this project, I should understand:

- What microservices architecture is.
- How an API Gateway works.
- How independent Django services communicate.
- How JWT authentication works across services.
- Why each microservice needs its own database.
- How Docker networking works.
- How to handle service failures.
- How distributed transactions differ from normal database transactions.
- How to manage order and payment consistency.
- How to structure and deploy a microservices application.
