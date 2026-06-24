![](poster.jpg)

# 🏥 Hospital Management System (HMS)

> An integrated, role-based healthcare management software designed to handle complex clinical workflows, administrative tasks, and patient care tracking.

This project provides a complete software solution encompassing both the **backend database architecture** and a **graphical user interface (GUI)**. Designed for mid-level hospitals and clinics, the system ensures smooth administrative, medical, and financial control.

---

## 🚀 Key Features

The system operates on a role-based access model, providing dedicated interfaces and permissions for four primary user types:

*   **🛡️ Administrators:** Complete oversight of the hospital. Manage employees, oversee patient/doctor statistics, handle global notifications, and view total hospital earnings.
*   **🩺 Doctors:** Receive patient requests, view specialized patient lists, add diagnosis reports, and communicate with administration.
*   **🧑‍⚕️ Employees (Receptionists/Staff):** Appoint doctors to specific patients, manage daily schedules, view assigned doctors, and track salaries.
*   **🤒 Patients:** Book appointments, search for doctors based on medical problems, view diagnosis reports, and monitor healthcare costs.

---

## 🛠️ Technology Stack

*   **Language:** Python 3.11+
*   **GUI Framework:** [Kivy](https://kivy.org/) (Cross-platform Python UI framework)
*   **Database:** PostgreSQL (Compatible with local installations or cloud-hosted solutions like [Supabase](https://supabase.com/))
*   **Database Driver:** `psycopg2-binary`

---

## ⚙️ Prerequisites

Before running the application, ensure you have the following installed:
1. **Python 3.11 or 3.12** (Kivy has specific compilation requirements; Python 3.11 is highly recommended).
2. **A PostgreSQL Database**: You can install PostgreSQL locally, or spin up a free cloud database using **Supabase**.

---

## 💻 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Gautam7252-Develop/hospital-management-system.git
cd hospital-management-system
```

### 2. Set up a Virtual Environment
It is heavily recommended to use a virtual environment to prevent dependency conflicts.
```bash
# Windows
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1

# Linux/macOS
python3.11 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Database Configuration
Open `backup_&_restore_folder/constant.csv` and update the first 6 lines with your PostgreSQL credentials. 

**If using a Cloud Database (e.g., Supabase):**
```csv
HOST,db.your-project.supabase.co
PORT,5432
ADMIN_DATABASE,postgres
DATABASE,postgres
USER,postgres
PASSWORD,your_secure_password
```
*(Note: If using Supabase, ensure `setup_engine.py` skips the `CREATE DATABASE` commands, as Supabase does not permit dropping the default database).*

### 5. Initialize the Database
Before the first run, the database tables must be generated:
```bash
python -c "import setup_engine; setup_engine.start_program()"
```

### 6. Run the Application
```bash
python frontend.py
```

---

## 🏗️ System Architecture & Modules

The project is modularized into focused Python files handling specific concerns:

*   **`frontend.py` & `frontend.kv`:** The core GUI application. Contains the screen manager, routing logic, and visual layout definitions.
*   **`setup_engine.py`:** Database initialization engine. Handles executing SQL schemas, creating tables, and enforcing database constraints (e.g., salary limits, unique emails).
*   **`DB_config.py` & `constant.py`:** Securely parses configuration variables and returns database connection dictionaries used by `psycopg2`.
*   **`login.py`:** Handles user authentication, hashing/verification, and sign-up flows.
*   **`backup_restore.py`:** Utility to export database tables into `.csv` files for cold storage, or restore the database state from previous backups.
*   **`admin.py`, `doctor.py`, `patient.py`, `employee.py`:** Role-specific business logic layers. These files execute raw SQL queries tailored to the permissions of each role.

---

## 📸 Screenshots

### Login Dashboard
![ss1](resources/ss1.png)

### User Portals & Workflows
![ss2](resources/ss2.png)
<br>
![ss3](resources/ss3.png)
<br>
![ss4](resources/ss4.png)
<br>
![ss5](resources/ss5.png)
<br>
![ss6](resources/ss6.png)

---

## 📝 License & Contact

*   **License:** Details can be found in the [LICENSE](LICENSE) file.
*   **Contact / Feature Requests:** For project integration queries or feature requests, please reach out to the project maintainer directly or open an issue on the project's repository.
