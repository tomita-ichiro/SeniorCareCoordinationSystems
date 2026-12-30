# Senior Care Coordination System (CSC584)

[![Java Servlet Compilation CI](https://github.com/tomita-ichiro/SeniorCareCoordinationSystems/actions/workflows/java-build.yml/badge.svg)](https://github.com/tomita-ichiro/SeniorCareCoordinationSystems/actions/workflows/java-build.yml)
![Java EE Servlets & JSP](https://img.shields.io/badge/Java%20EE-Servlets%20%2B%20JSP-ED8B00?logo=openjdk&logoColor=white)
![Apache Derby JDBC](https://img.shields.io/badge/Database-Apache%20Derby%20JDBC-2563EB)
![BCrypt Auth](https://img.shields.io/badge/Security-jBCrypt%20Hashing-10B981)

A multi-role **Java EE web application** (Servlets, JSP, JDBC, Apache Derby, and `jBCrypt`) built for **CSC584 Enterprise Programming (UiTM)** to coordinate elderly care operations — managing seniors, guardians, caretakers, daily activity schedules, and medical vitals/BMI history.

## Application Screenshots

*Captured from the running Java EE application (`User Manual (1).pdf`):*

| Medical Report Vitals & BMI History | Activity Schedule Management |
| :---: | :---: |
| ![Senior Care Medical Report History](docs/screenshots/medical-report-history.png) | ![Senior Care Manage Activities](docs/screenshots/manage-activities.png) |

<details>
<summary>View Login & Medical Report Entry screenshots</summary>

| Role-Based Login (Admin / Caretaker) | Daily Medical Vitals Entry |
| :---: | :---: |
| ![Senior Care Login](docs/screenshots/login.png) | ![Senior Care Fill Medical Report](docs/screenshots/fill-medical-report.png) |

</details>

---

## Team Context & My Contributions

This repository is a fork of our original CSC584 group project (`syiqi/SeniorCareCoordinationSystems`) built with teammates **`syiqi`**, **`Alikedah`**, and **`mate-kudasai`**, preserving the complete team commit history.

**Ichiro Tomita's Contributions (10 commits across backend, validation, and UI):**
- **Caretaker Management Module:** Implemented and refined `EditCaretakerServlet.java`, `addCaretaker.jsp`, `searchCaretaker.jsp`, and caretaker update workflows.
- **Account Validation & Authentication UI:** Added duplicate-username validation during registration, refined `login.jsp`, and implemented session-based Admin/Caretaker login flows backed by `jBCrypt` password verification.
- **JavaBeans, Dashboard & Frontend Styling:** Contributed to core JavaBean models, dashboard views, and CSS stylesheets for login and admin portals, plus final GlassFish deployment preparation.
- **Fork Cleanup & CI Verification:** Removed duplicate extracted Derby folder clutter (`SeniorCareCoordination/`, keeping `SeniorCareCoordination.zip` intact), tightened `.gitignore`, documented the full ER model & setup guide, and added automated JDK 11 `javac` compilation CI across all 32 Java source files.

---

## Core Modules & Architecture

| Layer | Components | Responsibility |
| :--- | :--- | :--- |
| **Controllers (`src/java/com/scc/controller/`)** | 25 `HttpServlet` classes | Role-based auth (`LoginServlet`, `LogoutServlet`, `RegistrationServlet`) plus Add/Edit/Delete/Search controllers for Seniors, Caretakers, Guardians, Activities, Schedules, and Medical Reports. |
| **Models (`src/java/com/scc/model/`)** | 7 `Serializable` JavaBeans | `Admins`, `Caretakers`, `Guardians`, `Seniors`, `Activities`, `Schedules`, `Medicals` with JDBC query helpers. |
| **Views (`web/`)** | 29 JSP pages + CSS | Role dashboards (`adminhome.jsp`, `dashboard.jsp`, `home.jsp`), CRUD forms, search screens, medical history log, and senior activity schedules. |
| **Security & Persistence** | `jbcrypt-0.4.jar` + Apache Derby | Salted BCrypt password hashing (`BCrypt.checkpw`) and parameterized JDBC `PreparedStatement` queries against `jdbc:derby://localhost:1527/SeniorCareCoordination`. |

---

## Entity-Relationship Model

```mermaid
erDiagram
    ADMINS {
        int ID PK
        string username
        string email
        string password
        string role
    }
    CARETAKERS {
        int id PK
        string name
        string email
        int phone
        string username
        string password
        string role
        boolean status
    }
    GUARDIANS {
        int ID PK
        string name
        string phone
        string gender
        string address
        string dateOfBirth
    }
    SENIORS {
        int ID PK
        string name
        string gender
        string dateOfBirth
        int guardianID FK
    }
    ACTIVITIES {
        int id PK
        string name
        string type
        string description
        string location
    }
    SCHEDULES {
        int activityid FK
        int seniorid FK
        int caretakerid FK
        date date
        timestamp start_time
        timestamp end_time
        boolean status
    }
    MEDICALS {
        int id PK
        date dateTime
        double height
        double weight
        double bmiIndex
        double heartRate
        double bloodPressure
        double bodyTemperature
        int seniorID FK
        int caretakerID FK
    }

    GUARDIANS ||--o{ SENIORS : cares_for
    SENIORS ||--o{ MEDICALS : has_reports
    CARETAKERS ||--o{ MEDICALS : records
    ACTIVITIES ||--o{ SCHEDULES : scheduled_in
    SENIORS ||--o{ SCHEDULES : participates_in
    CARETAKERS ||--o{ SCHEDULES : supervises
```

---

## Local Setup (NetBeans + GlassFish + Apache Derby)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/tomita-ichiro/SeniorCareCoordinationSystems.git
   ```
2. **Restore the Apache Derby database:**
   - Extract `SeniorCareCoordination.zip` into your local Derby data directory (on Windows: `%APPDATA%\Derby\SeniorCareCoordination`).
   - Start JavaDB / Apache Derby Network Server on `localhost:1527` (`database`: `SeniorCareCoordination`, `user`: `scc`, `password`: `scc`).
3. **Attach `jBCrypt` in NetBeans:**
   - Open the project in Apache NetBeans with **GlassFish / Payara** (Java EE / `javax.servlet`) and **JDK 11**.
   - Right-click the project → **Properties → Libraries → Add JAR/Folder** → select `jbcrypt-0.4.jar` from the repository root.
4. **Run & Explore:**
   - Deploy to GlassFish (`Run Project`) and open `login.jsp`.
   - For detailed walkthrough screenshots of every screen, refer to [`User Manual (1).pdf`](./User%20Manual%20(1).pdf).

---

## Automated Verification

Every push runs [`.github/workflows/java-build.yml`](.github/workflows/java-build.yml) to compile all 32 servlet and JavaBean source files cleanly under **JDK 11** against `javax.servlet-api-4.0.1` and `jbcrypt-0.4.jar`.

---

## License

**All Rights Reserved.** This repository is a public portfolio fork of a UiTM CSC584 team project whose upstream repository carries no open-source license; all contributions remain under their respective authors' copyright.

