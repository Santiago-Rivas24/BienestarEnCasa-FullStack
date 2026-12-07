# 🌿 BienestarEnCasa

Full-stack web platform for booking and managing at-home wellness and aesthetic services. It connects clients with verified service providers through a complete workflow featuring a service catalog, schedule availability, appointment negotiation, and service completion.

Built with **Python**, **Django**, **Django REST Framework**, **SimpleJWT** (`HttpOnly` cookie authentication), and **MySQL** (with automatic **SQLite** fallback for instant local development).

---

## ✨ Key Features

* **Role-Based Authentication & Security:** Separate registration and login flows for **Clients**, **Providers**, and **Administrators**, secured with JWT tokens stored in `HttpOnly` cookies, `CSRF` protection, single-session enforcement, and email password recovery.
* **Provider Management:** Professional profile setup, service coverage zones, custom service catalog with multimedia and required supplies, weekly availability schedules, and date-specific unavailability blocks.
* **Client Experience:** Catalog browsing and filtering, public provider profile views, multiple address management, and appointment booking with automatic availability validation, overlap prevention, and daily active request limits (up to 3 active requests/day).
* **Booking Lifecycle & Negotiation:**
  * Request acceptance or mandatory-reason rejection by the provider (`POST /api/solicitudes/{id}/aceptar|rechazar/`).
  * **Date/time counter-proposal** system by providers (`POST /api/solicitudes/{id}/contraproponer/`) with direct client acceptance or rejection (`POST /api/solicitudes/{id}/aceptar-contrapropuesta|rechazar-contrapropuesta/`).
  * Controlled cancellation with mandatory reasons by either party and automatic time-slot release (`POST /api/solicitudes/{id}/cancelar/`).
  * Service completion workflow by the provider with optional closing notes and post-completion record immutability (`POST /api/solicitudes/{id}/finalizar/`).

---

## 🏗️ Project Structure

The system follows a **Modular Monolith** architecture, separating business logic into decoupled Django apps while exposing a REST API consumed by the frontend:

```text
BienestarEnCasa/
├── README.md
├── .gitignore
├── docs/                                         # Project specifications and technical documentation
│   ├── Project_Overview.pdf                      # General scope, architecture, and system design
│   └── System_Requirements.pdf                   # Functional and non-functional requirements
├── Backend/
│   ├── .env.example                              # Environment variables template for MySQL
│   ├── manage.py
│   ├── requirements.txt
│   ├── BienestarEnCasa/                          # Global configuration (settings, urls, paginas_urls)
│   ├── usuarios/                                 # JWT auth, profiles, addresses, coverage zones & availability
│   │   ├── migrations/
│   │   ├── urls/
│   │   └── tests/
│   │       ├── test_autenticacion.py
│   │       ├── test_perfil_cliente.py
│   │       └── test_perfil_proveedor.py
│   ├── catalogo/                                 # Categories, services, multimedia & required supplies
│   │   ├── migrations/
│   │   └── tests/
│   │       ├── test_catalogo_api.py
│   │       └── test_paginas_y_regresion.py
│   └── solicitudes/                              # Request creation, limits, negotiation, cancellation & closure
│       ├── migrations/
│       └── tests/
│           ├── test_creacion_y_limites.py
│           └── test_sprint3_negociacion_cierre.py
└── frontend/
    ├── static/                                   # Stylesheets (estilos.css) and graphic assets (logo.png)
    └── templates/                                # HTML templates organized by module (users, catalogo, solicitudes)

```

---

## 🚀 Installation & Local Setup

### 1. Clone the repository and create a virtual environment

```powershell
git clone https://github.com/Santiago-Rivas24/BienestarEnCasa-FullStack.git (https://github.com/santiagorivas-svg/BienestarEnCasa-FullStack.git)
cd BienestarEnCasa-FullStack

python -m venv env
.\env\Scripts\Activate.ps1
pip install -r Backend\requirements.txt

```

### 2. Configure the database

The application supports two database modes out of the box without requiring code changes:

* **Quick SQLite mode (zero config):** If `Backend/.env` does not exist (or `USE_SQLITE=true` is set), Django automatically creates and uses `Backend/db.sqlite3`.
* **MySQL / MariaDB mode:** Copy `Backend/.env.example` to `Backend/.env` and configure `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, and `DB_PORT`.

### 3. Apply migrations and start the server

```powershell
python Backend\manage.py migrate
python Backend\manage.py createsuperuser
python Backend\manage.py runserver

```

> **Note:** Migrations include automatic seeding of initial catalog categories (`catalogo.0005_seed_categorias_iniciales`) and negotiation/closure fields (`solicitudes.0005_sprint3_negociacion_cierre`), leaving the platform ready to test immediately.

* **Web Application:** `http://127.0.0.1:8000/`
* **Admin Panel:** `http://127.0.0.1:8000/admin/`

---

## 🧪 Automated Testing

The backend includes a suite of **86 automated tests** (unit, integration, and end-to-end flows) covering authentication, role permissions, availability rules, booking limits, and negotiation states:

```powershell
# Run the full test suite
python Backend\manage.py test usuarios catalogo solicitudes

# Run tests by module
python Backend\manage.py test usuarios
python Backend\manage.py test catalogo
python Backend\manage.py test solicitudes

```

---

## 📄 Project Documentation

Detailed documentation outlining the business logic, architecture, and system specifications is available in the `docs/` directory:

* **[Project Overview & Architecture (PDF)](./docs/Project_Overview.pdf):** Covers the problem statement, system scope, architectural decisions, database design, and core workflows.
* **[System Requirements & Specifications (PDF)](./docs/System_Requirements.pdf):** Details the functional and non-functional requirements, user roles, acceptance criteria, and business rules implemented across the platform.

```