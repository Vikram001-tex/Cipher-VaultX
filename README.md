# Secure Digital Vault for PII Protection

Secure Digital Vault for PII Protection is a secure web-based application designed to protect Personally Identifiable Information (PII) using modern encryption techniques and secure authentication mechanisms. The application ensures the confidentiality, integrity, and secure management of sensitive user data through industry-standard cybersecurity practices.

---

## Features

- Secure storage of Personally Identifiable Information (PII)
- AES-256-GCM authenticated encryption
- Envelope Encryption for secure key management
- JWT-based authentication and authorization
- Password hashing using BCrypt
- Role-Based Access Control (RBAC)
- Audit logging for user activity monitoring
- Interactive relationship graph for data visualization
- Responsive and user-friendly interface

---

## Tech Stack

| Category | Technologies |
|----------|--------------|
| **Frontend** | React 18, TypeScript |
| **Styling** | Tailwind CSS, shadcn/ui |
| **Backend** | FastAPI (Python) |
| **Database** | MySQL, SQLAlchemy |
| **Authentication** | JWT, BCrypt |
| **Encryption** | AES-256-GCM, Envelope Encryption |
| **Visualization** | SVG, D3-inspired Graph Logic |

---

## Project Structure

```text
secure-digital-vault/
├── frontend/
├── backend/
├── database/
├── assets/
└── README.md
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/cipher-vaultx.git
```

### 2. Navigate to the project directory

```bash
cd cipher-vaultx
```

### 3. Install Dependencies

Install the required dependencies for both the frontend and backend.

### 4. Configure the Database

Update the application configuration with your MySQL database credentials.

### 5. Run the Application

Start the backend server and frontend development server.

---

## Security

- AES-256-GCM provides authenticated encryption for sensitive data.
- Envelope Encryption protects encryption keys separately from stored data.
- JWT enables secure user authentication and session management.
- BCrypt securely hashes user passwords before storage.
- Role-Based Access Control (RBAC) restricts access based on user roles.
- Audit logs maintain records of user activities for accountability and traceability.

## License

This project is developed for educational purposes to demonstrate secure storage and protection of Personally Identifiable Information (PII) using modern cybersecurity principles.
