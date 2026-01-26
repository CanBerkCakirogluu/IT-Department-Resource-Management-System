# IT Department Resource Management System (RMS)

![Status](https://img.shields.io/badge/Status-Archived-lightgrey)
![Language](https://img.shields.io/badge/Language-PHP%208.0%2B-purple)
![Database](https://img.shields.io/badge/Database-MySQL-blue)
![Dependencies](https://img.shields.io/badge/Manager-Composer-orange)

## 📖 Project Overview
**IT-RMS** is a robust web-based application originally **developed for an educational institution's IT department**. It was designed to serve as a central hub for managing physical assets (storage), educational resources (classes/students), and administrative tasks.

> 🎓 **Project Status:** This system was built to meet specific institutional requirements. It is currently archived and serves as a portfolio showcase demonstrating backend architecture and resource management logic.

## 🚀 Key Features

### 🏢 Infrastructure Management
* **Multi-Branch Support:** Manage resources across different physical locations or branches.
* **Class & Lab Management:** Organize IT labs and training rooms efficiently.

### 📦 Inventory & Storage
* **Smart Storage Tracking:** Monitor stock levels of IT equipment.
* **Barcode Integration:** Uses `picqer/php-barcode-generator` to create unique barcodes for assets, enabling fast scanning and identification.

### 👥 User & Student Operations
* **Student Database:** Manage trainee profiles and class assignments.
* **Role-Based Access:** Admin dashboard to add, edit, or remove system users.

### 📊 Reporting & Communication
* **Dynamic PDF Reports:** Generates detailed asset and status reports using `TCPDF`.
* **Automated Emails:** Integrated with `PHPMailer` for sending notifications and alerts.

## 🛠️ Tech Stack & Dependencies

This project relies on a modern PHP ecosystem managed via **Composer**:

* **Core:** PHP 8.0+, MySQL
* **Styling:** Custom CSS & JavaScript
* **Libraries (via Composer):**
    * `tecnickcom/tcpdf`: PDF Generation
    * `phpmailer/phpmailer`: SMTP Email Service
    * `picqer/php-barcode-generator`: Barcode Generation

## 🏗️ System Architecture
```mermaid
graph TD
    User[👤 Admin / Staff] -->|Login| WebUI[💻 Web Interface]
    WebUI -->|Manage| DB[("🗄️ MySQL Database")]
    
    subgraph Core Modules
    WebUI -->|Track Items| Storage[📦 Storage & Inventory]
    WebUI -->|Manage People| Users[👥 Students & Classes]
    end
    
    subgraph External Services
    Storage -->|Generate| Barcode["🏷️ Barcode (Picqer)"]
    WebUI -->|Export| PDF["📄 Report (TCPDF)"]
    WebUI -->|Notify| Email["📧 Email (PHPMailer)"]
    end
```

## 📂 Project Structure
The codebase is organized for scalability and maintainability:

* `database/` - Connection scripts and migration files.
* `features/` - Core business logic (Barcode, Forms, User Ops).
* `vendor/` - Third-party libraries managed by Composer.
* `storages/` - Storage-specific logic and isolated instances.
* `.github/` - CI/CD workflows for automated testing.

## 📸 Gallery
*For privacy reasons no photo is added.*

## 🔮 Future Roadmap (Migration Plan)
I am currently working on migrating this legacy PHP system to a modern **Node.js** architecture to improve scalability and performance.

* [ ] **Backend:** Migration from PHP to Node.js (Express.js or NestJS).
* [ ] **Database:** Transition from SQL to NoSQL (**MongoDB**).

---
## 🔒 Source Code Notice
> **Note:** As this project was developed as part of an academic curriculum, the source code is currently **private** to comply with institutional policies. This repository serves as a technical showcase of the system's capabilities and architecture.
