# Multi-Tenant Database Connection with Abstract DataSource Routing and Spring Security
This project demonstrates a multi-tenant database architecture using Abstract DataSource Routing to dynamically route database connections based on tenant-specific contexts. It employs a schema-per-tenant approach for data isolation, ensuring efficient and secure database operations.

## Key Features:

### Abstract DataSource Routing: 
Dynamically resolves tenant-specific database connections at runtime.
### Spring Security Integration:
 Implements robust authentication and authorization mechanisms to ensure tenant data security.
### Customizable Tenant Management: 
Supports easy onboarding of new tenants with schema creation and connection setup.
### Scalable Design: 
Optimized to handle multiple tenants efficiently without compromising system performance.
## Tech Stack:

* Spring Boot (backend framework)
* Spring Security (authentication and authorization)
* Hibernate (JPA implementation for database operations)
* MySQL (multi-tenant database)
