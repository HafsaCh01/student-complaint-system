# Student Complaint Management System

A C++ console-based complaint management system that allows students to register, submit complaints, track their status, and provide feedback — with persistent file-based data storage.

> Developed by **Hafsa Shahzad** & **Noor-Ul-Huda Imran**

---

##  About the Project

This system was built as an academic C++ project demonstrating core OOP principles including inheritance, polymorphism, and templates. Students can register accounts, log in, submit categorized complaints, view their complaint history, and give feedback on resolved issues.

---

##  Features

-  **Student Registration** — with input validation (empty fields, duplicate username, email format, alpha-only names)
-  **Login System** — username & password authentication with unique user IDs
-  **Submit Complaints** — categorized as Staff, Hostel, Faculty, or Other with description validation
-  **View Complaint History** — filter complaints by logged-in user
- 💬 **Feedback System** — students can rate resolution and explain dissatisfaction
- **File Persistence** — all users and complaints saved to `.txt` files and reloaded on next run
- **Auto-incrementing Complaint Numbers** — tracked via static counter

---

##  Tech Stack

| Category | Details |
|----------|---------|
| Language | C++ |
| Paradigm | Object-Oriented Programming (OOP) |
| Storage | File I/O (`fstream`) |
| Templates | Generic `readItems`, `writeItems`, `addItem` functions |
| Concepts | Inheritance, Polymorphism, Static members, Templates |

---



##  How to Run

### Compile

```bash
g++ opp final project code.cpp -o complaint_system
```

### Run

```bash
./complaint_system        # Linux/Mac
complaint_system.exe      # Windows
```

### Menu Options

```
=============================================
|           Student Complaint System        |
=============================================
| 1. Register                               |
| 2. Login and Submit a Complaint           |
| 3. View Your Complaints                   |
| 4. Provide Feedback                       |
| 5. Exit                                   |
=============================================
```

---

##  OOP Design

```
User (Abstract Base Class)
 └── Student (Derived)
          ↓
    readFromFile() / writeToFile()

Complaint (Standalone Class)
 - Static complaint counter
 - File serialization support

Template Functions
 - readItems<T>()
 - writeItems<T>()
 - addItem<T>()
```

---

##  Input Validations

| Field | Validation |
|-------|-----------|
| Username | Non-empty, alphabetic only, no duplicates |
| Password | Non-empty |
| Full Name | Non-empty, alphabetic only |
| Email | Must contain `@` and `.` |
| Department | Non-empty |
| Description | Non-empty, minimum 10 characters |
| Category | Must select from valid options (1–4) |

---

##  Team Members

| Name | Role |
|------|------|
| Hafsa Shahzad | Developer |
| Noor-Ul-Huda Imran | Developer |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
