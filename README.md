# Library Management & Audit System

A modular, enterprise-style Java backend utility designed to manage book inventory, track active member rentals, and generate formatted, automated audit reports.

This project demonstrates core Java fundamentals, low-level File I/O operations, and clean software architecture patterns.

## 🛠️ Key Architecture & Patterns

* **Dependency Injection (DI):** Uses Constructor Injection to decouple high-level management components (`LibraryManager`) from low-level storage implementation (`InMemoryLibraryDatabase`) and logging mechanisms (`FileAuditService`).
* **Java Collections Framework:**
  * `HashMap<String, Book>`: Ensures $O(1)$ search complexity for book inventory lookup by unique ISBN keys.
  * `HashMap<String, String>`: Pairs rental books to checked-out members while preventing multi-tenant collisions.
* **Java File I/O:** Implements `FileWriter` inside a **Try-With-Resources** block for safe resource disposal during report writing, and `BufferedReader`/`FileReader` for reading and displaying audit logs.

---

## 📂 Project Structure

```text
├── src/
│   ├── Book.java                        # Domain model
│   ├── LibraryDatabase.java             # Interface for storage
│   ├── InMemoryLibraryDatabase.java     # Database implementation (HashMap)
│   ├── AuditService.java                # Interface for file logging
│   ├── FileAuditService.java            # Audit writer & reader (File I/O)
│   ├── LibraryManager.java              # Controller coordinating DI services
│   └── Main.java                        # Application entry point
└── resources/
    └── library_audit.txt                # Generated audit report (output)
