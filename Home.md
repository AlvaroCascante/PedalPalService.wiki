# PedalPal Service - Wiki

## Overview

**PedalPal** is a comprehensive bicycle maintenance tracking service designed to help cyclists manage their bike maintenance history, schedule appointments, and track service records. The application provides a complete solution for bicycle shops and their customers to maintain detailed records of all maintenance activities, parts replacements, and service appointments.

## Service Purpose

The primary purpose of PedalPalService is to:

- **Track bicycle maintenance history** across multiple bikes and owners
- **Manage service appointments** from scheduling to completion
- **Maintain detailed records** of components, products, and pricing
- **Facilitate communication** between customers, technicians, and administrators
- **Provide transparency** in service history and costs

## User Roles

PedalPalService supports three distinct user roles, each with specific responsibilities and capabilities:

### 1. Administrator (Admin)

The **Admin** role is responsible for maintaining the core data and business operations of the service. 

**Responsibilities:**
- Manage bicycle components catalog (types, brands, models)
- Maintain appointments and scheduling system
- Set and update pricing for services and products
- Manage product inventory
- Configure service types and maintenance categories
- Oversee user accounts and technician assignments
- Generate reports and analytics

**Key Capabilities:**
- Full CRUD operations on components, products, and services
- Price management and updates
- System configuration and settings
- User and role management

---

### 2. Customer (User)

The **Customer** role represents bicycle owners who use the service to maintain their bikes.

**Responsibilities:**
- Register and maintain personal profile
- Add and manage bicycles under their profile
- Schedule new maintenance appointments
- View appointment history and details
- Track maintenance records for each bicycle

**Key Capabilities:**
- Add multiple bicycles with details (brand, model, serial number, etc.)
- Schedule appointments for specific bikes
- Query appointment history and status
- View past maintenance records and recommendations
- Receive notifications about upcoming or completed services

---

### 3. Technician

The **Technician** role is for service professionals who perform the actual maintenance work.

**Responsibilities:**
- Review assigned appointments
- Fill in appointment work details
- Document tasks performed during service
- Update component replacements and repairs
- Change appointment status (in-progress, completed, etc.)
- Add service notes and recommendations

**Key Capabilities:**
- View assigned work orders and appointments
- Update appointment status throughout the service lifecycle
- Record detailed work logs (parts replaced, time spent, observations)
- Mark tasks as completed
- Add technical notes and future maintenance recommendations
- Generate service reports for customers

---

## Technical Stack

PedalPalService is built using:

- **Spring Boot** - Core framework
- **Spring Data JPA** - Database access and ORM
- **Spring Security** - Authentication and authorization
- **PostgreSQL** - Primary database
- **Flyway** - Database migrations
- **Spring HATEOAS** - RESTful API design
- **Docker Compose** - Development environment

## Getting Started

For setup instructions, please refer to the [main README. md](https://github.com/AlvaroCascante/PedalPalService/blob/main/README. md).

## Features

### Current Features
- User authentication and role-based access control
- RESTful API endpoints
- Database schema management with Flyway migrations
- Internationalization support (English and Spanish)

### Planned Features
- Appointment scheduling system
- Bicycle registry management
- Component and product catalog
- Service history tracking
- Reporting and analytics
- Email notifications
- Mobile-responsive interface

## API Documentation

For API endpoint documentation and testing, please refer to the Postman collections available in the `/postman` directory of the repository. 

## Contributing

Contributions are welcome! Please ensure that:
- Code follows existing patterns and conventions
- Tests are included for new features
- Database migrations are properly versioned
- Security best practices are maintained

## Support

For issues, questions, or suggestions, please open an issue in the [GitHub repository](https://github.com/AlvaroCascante/PedalPalService/issues).

---

**Last Updated:** 2025-12-28  
**Project Repository:** [AlvaroCascante/PedalPalService](https://github.com/AlvaroCascante/PedalPalService)
