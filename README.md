# AutoCare Pro 🚗
### Garage Management System

A full-stack garage management system designed for car and two-wheeler workshops. AutoCare Pro helps manage day-to-day workshop operations, including customers, vehicles, mechanics, appointments, repair orders, parts inventory, invoices, payments, refunds, and audit history.

---

## 📌 Project Overview

AutoCare Pro brings essential workshop operations into one application. It provides role-based access for garage administrators, service advisors, and mechanics, while enforcing business rules across appointments, repairs, inventory, and financial transactions.

The project was built with a React web application, a Node.js and Express API, and a MySQL relational database.

## ✨ Key Features

- **Dashboard:** Garage overview with operational information.
- **Customer & Vehicle Management:** Maintain customer records, vehicle details, and service history.
- **Appointment Management:** Book, reschedule, and update appointments.
- **Repair Order Management:** Create job cards, manage diagnosis, tasks, repair status, and parts used.
- **Inventory Management:** Maintain parts, stock levels, and stock movements.
- **Invoices & Payments:** Generate invoices, record payments, and process refunds.
- **Role-Based Access Control:** Separate permissions for Admin, Service Advisor, and Mechanic.
- **Authentication:** JWT-based authentication and bcrypt password hashing.
- **Audit Trail:** Record important actions such as logins, updates, status changes, stock movements, and payments.

## 🧰 Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, React Router 6, Vite 5 |
| Backend | Node.js, Express 4 |
| Database | MySQL 8.0.16+ |
| Data access | mysql2 |
| Validation | Zod |
| Authentication | JWT, bcrypt |
| Testing | Node.js unit tests; QA documentation |
| Version control | Git, GitHub |

## 👥 User Roles

| Feature | Admin | Service Advisor | Mechanic |
|---|---|---|---|
| Dashboard | Garage overview | Garage overview | Own jobs and today's bookings |
| Customers & vehicles | Full access | Create and edit | Vehicle read-only |
| Appointments | Full access | Book, reschedule, update status | View own appointments |
| Repair orders | Full access | Full access | Manage assigned jobs |
| Inventory | Full access | Read-only | Read-only |
| Invoices & payments | Full access, including refunds | Create invoices and record payments | No access |
| Mechanics | Create, edit, deactivate | Read-only | No access |
| Users, settings & audit logs | Full access | No access | No access |

## ⚙️ Business Rules & Data Integrity

The API enforces important workshop rules, including:

- Appointments cannot overlap for the same mechanic or vehicle and must fall within business hours.
- Repair orders follow defined status workflows. Completed jobs are locked, and completing a job requires all tasks to be finished.
- Parts added to a repair order are deducted from inventory within a database transaction; removing parts or cancelling a job restores stock.
- Inventory quantities cannot become negative.
- Labour charges are calculated from repair tasks.
- Invoice calculations use exact paise-based arithmetic, with configured tax and discount limits.
- Payments cannot exceed the outstanding balance unless overpayment is enabled; refunds cannot exceed the amount paid.
- Invoice payment totals and status are recalculated when payment records change.
- Document numbers are generated through a counter mechanism to avoid duplicate numbers.
- Failed login attempts can trigger account lockout; disabled accounts are denied access.
- Important operations are written to the audit log within the related transaction.
- Database connections use strict SQL mode and the configured IST time zone.

## 🧪 Quality Assurance

The repository includes a `QA-Documentation/` area for test cases mapped to application requirements.

Quality checks should cover:

- Authentication and role-based access control.
- Customer, vehicle, and appointment workflows.
- Repair-order status transitions and task completion rules.
- Inventory deductions, returns, and low-stock behaviour.
- Invoice calculations, payment limits, and refund validation.
- API input validation and error responses.
- Audit-log creation and data consistency.

**Note:** This section describes relevant QA coverage areas. Test execution results should be added only after the corresponding tests have been run and recorded.

## 📁 Project Structure

```text
autocare-pro/
├── database/
│   ├── schema.sql
│   ├── migrations/
│   ├── seed.sql
│   └── verification and constraint tests
├── backend/
│   ├── src/
│   ├── scripts/
│   └── test/
├── frontend/
│   └── src/
└── QA-Documentation/
    └── requirement-mapped test cases
```

## 🚀 Getting Started

### Prerequisites

- Node.js 20+
- npm
- MySQL 8.0.16 or newer
- Git

MariaDB is not supported by this project.

### 1. Clone the repository

```bash
git clone https://github.com/AKOLA01/autocare-pro.git
cd autocare-pro
```

### 2. Configure the database

The baseline `database/schema.sql` is intended for a fresh installation and drops and recreates the `autocare_pro` database. **Do not run it against an existing database containing data you need to preserve.**

For a fresh local development installation:

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p autocare_pro < database/seed.sql
```

Use a dedicated least-privilege MySQL application account rather than the root account for normal application use. See the SQL grants in the database setup documentation or configure permissions appropriate to your environment.

### 3. Configure and run the backend

Open a terminal in the backend directory:

```bash
cd backend
```

Create a local environment file from the example:

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and set your local database credentials and a strong, private JWT secret. Do not commit `.env` or share its values.

Install dependencies, apply migrations, run the unit tests, and start the development server:

```bash
npm install
npm run migrate
npm test
npm run dev
```

The API health endpoint is available at:

```text
http://localhost:4000/api/health
```

### 4. Configure and run the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite normally serves the application at:

```text
http://localhost:5173
```

The frontend development server is configured to proxy `/api` requests to the backend. If you use a different backend port, update the Vite proxy configuration accordingly.

To create a production frontend build:

```bash
npm run build
```

## 🔐 Security & Development Notes

- Keep `.env`, credentials, JWT secrets, and private tokens out of Git.
- Use strong, unique local secrets and a least-privilege database account.
- Seed data is for local development only. Never load `seed.sql` into a production database.
- Change or remove any demo credentials before sharing a deployed instance.
- The password reset flow does not send email because no mail service is configured. In development, a reset token may be returned for testing; production configuration must not expose that token.
- JWT sessions are stateless and expire according to the configured token lifetime.

## 🗺️ Future Improvements

Potential next steps include:

- Expand automated API and end-to-end test coverage.
- Add CI checks for tests and production builds.
- Integrate a configured email service for password reset.
- Improve automated regression reporting.
- Add deployment documentation and environment-specific configuration guidance.

## 👨‍💻 About

I'm a Computer Science Engineering student interested in Software Quality Assurance, full-stack development, and building reliable software.

Working on AutoCare Pro has given me practical exposure to application workflows, REST API development, relational database design, authentication, role-based permissions, and business-rule validation. I am especially interested in understanding edge cases, validating data integrity, and improving the quality and reliability of software.

---

**Repository:** [AKOLA01/autocare-pro](https://github.com/AKOLA01/autocare-pro)
