# e-commerce

Headless e-commerce REST API platform built with Java and Spring Boot, customized and maintained by **srimanoj-007** (`srimanoj104@gmail.com`).

> Based on [Shopizer](https://github.com/shopizer-ecommerce/shopizer) 3.2.7, licensed under the [Apache License 2.0](LICENSE.md).

## Features

- **Catalog**: Products, categories, brands, attributes, pricing, and inventory
- **Shopping Cart**: Persistent and guest cart operations
- **Checkout & Orders**: Order creation, calculation, payment integration, and order management
- **Merchant Management**: Multi-store configuration and store administration
- **Customer & User**: Registration, authentication (JWT bearer token), roles, and permissions
- **REST API & Swagger**: Interactive API documentation at `/swagger-ui.html`

## Project Structure

- `sm-core-model`: JPA domain entities and core data models
- `sm-core-modules`: Integration modules (payment, shipping, CMS, search)
- `sm-core`: Business services, repositories, and persistence configuration
- `sm-shop-model`: REST API request/response DTOs and facades
- `sm-shop`: Spring Boot web application, REST controllers, security, and configuration

## Getting Started

### Prerequisites

- Java 11 or Java 17
- Maven (or use the included `./mvnw` / `mvnw.cmd` wrapper)

### Clone the Repository

```bash
git clone https://github.com/srimanoj-007/e-commerce_project.git
cd e-commerce_project
```

### Build and Run

```bash
# Build all modules
./mvnw clean install

# Run the application
cd sm-shop
../mvnw spring-boot:run
```

On Windows PowerShell / CMD:

```powershell
.\mvnw.cmd clean install
cd sm-shop
..\mvnw.cmd spring-boot:run
```

### Access the Application

- **Swagger UI**: `http://localhost:8080/swagger-ui.html`
- **API Docs (JSON)**: `http://localhost:8080/v2/api-docs`

## Author & Maintainer

- **srimanoj-007** — [GitHub](https://github.com/srimanoj-007) | `srimanoj104@gmail.com`

## License & Attribution

This project is distributed under the **Apache License, Version 2.0**. See [LICENSE.md](LICENSE.md) for the full license text.

Original upstream project: [Shopizer](https://github.com/shopizer-ecommerce/shopizer) (v3.2.7). Modifications and customizations in this repository are by `srimanoj-007`.
