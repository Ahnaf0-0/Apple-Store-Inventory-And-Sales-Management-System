# Apple Store Inventory and Sales Management System

A Java Swing desktop application that simulates an Apple Store. Customers can register, log in and browse Apple products, and administrators can manage product information. All data is stored in text files using Java File I/O (no database).

> **Course project:** OOP 1 (Java) Final Project, American International University-Bangladesh (AIUB)  
> **Instructor:** Mir Md. Kawsur  
> **Goal:** apply what we learned in the course: classes and objects, inheritance, abstraction, encapsulation, polymorphism, interfaces, Swing GUI and File I/O  
> **Build time:** 7 days  
> **Status:** Prototype. The core flow works; some features are still unfinished (see [Project Status](#-project-status)).

## 📑 Table of Contents

- [Screenshots](#-screenshots)
- [Features](#-features)
- [Technology](#-technology)
- [OOP Concepts Applied](#-oop-concepts-applied)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Project Status](#-project-status)
- [Future Improvements](#-future-improvements)
- [Team](#-team)
- [Acknowledgements](#-acknowledgements)

## 📸 Screenshots

| Login | Store | Admin Panel |
|---|---|---|
| ![Login screen](screenshots/login.png) | ![Store home](screenshots/store.png) | ![Admin panel](screenshots/admin.png) |

## ✨ Features

### Customer
- Account registration (name, phone, Apple ID, password) and login
- Forgot-password screen (interface only)
- Store home page with categories: Mac, iPad, iPhone, Apple Watch, Vision and AirPods
- Individual product pages with images, plus "Buy" and "Add To Cart" buttons. Models include MacBook Air/Pro, iMac, Mac mini, Mac Studio, iPad Air/Pro/mini, iPhone SE through iPhone 15 Pro Max, Apple Watch Series/Ultra/SE/Hermès, AirPods, Studio Display, Pro Display XDR and Vision Pro

### Administrator
- Separate admin login
- Admin panel with Products Info, Manager Info, Sells Info and Sign out
- Products Info: add products to a table and save or load them from a text file

## 🛠️ Technology

| Item | Details |
|---|---|
| Language | Java (JDK 8 or newer) |
| GUI | Java Swing / AWT |
| Storage | Plain text files via Java File I/O (`File`, `FileReader`, `FileWriter`, `BufferedReader`) |
| IDE | IntelliJ IDEA (any Java IDE works) |

## 🧩 OOP Concepts Applied

| Concept | Where it is used |
|---|---|
| Inheritance | All screens extend `JFrame`. `Login`, `Register` and `ForgotPassFrame` extend `MainFrame`; the 40+ product pages extend `Products`; the store pages extend `ShopFrame`. |
| Abstraction | Abstract classes `MainFrame`, `ShopFrame`, `Products` and `CartFrame` hold shared layout and behavior. |
| Encapsulation | `CustomerAccount` keeps its fields `protected` and exposes them through getters and setters. |
| Polymorphism | Screens are referenced through their parent types, for example `MainFrame r = new Register();`. |
| Interfaces | Screens implement `ActionListener` to handle button events. |
| File I/O | Customer accounts and products are saved to and read from text files. |

## 📁 Project Structure

```
project/
├── Start.java            # Entry point (opens the Login screen)
├── entity/               # Logic and data classes
│   ├── CustomerAccount   # Register and log in users (file based)
│   ├── AdminPanel        # Admin dashboard
│   └── AddManager        # Add-manager form (unfinished)
├── mainFrames/           # Abstract base screens: MainFrame, ShopFrame, Products
├── subFrames/            # Login, Register, Store, category frames,
│                         #   ProductInfo and one page per product
├── data/
│   ├── data.txt          # Registered customers
│   └── products.txt      # Admin-added products
└── picture/              # Product and UI images
```

## 🚀 Getting Started

**Requirement:** JDK 8 or newer.

1. Clone the repository.
2. Open the project in IntelliJ IDEA and run `project/Start.java`, or compile from a terminal.
3. Run from the **repository root**. The code uses relative paths such as `project/data/data.txt` and `project/picture/...`.

```bash
javac -d out project/*.java project/*/*.java
java -cp out project.Start
```

## 🚧 Project Status

This was our first OOP course project and we built it in 7 days, so we focused on the core flow first.

**Working**
- Customer registration and login, and admin login
- Browsing the store and all product pages
- Admin Products Info (add, save and load products)

**Not finished / known limitations**
- **Cart and checkout:** the cart screen is a placeholder with sample data. "Buy" and "Add To Cart" only return to the store.
- **Sells Info and Manager Info:** not fully connected. Sells Info opens the unfinished Add Manager form, whose Add button does nothing yet.
- **Forgot password:** the screen exists but does not reset passwords.
- **Inventory:** stock is not tracked and does not change when a product is bought.
- **Security:** admin credentials are hard-coded and customer passwords are stored as plain text. This is acceptable for a course demo only and must not be used in production.
- **File format:** login reads values from fixed columns in `data.txt`, so the file layout must not be changed by hand.
- **Compile fix needed:** in `CustomerAccount.java` the `package project.entity;` line is commented out, so the committed source does not compile. Remove the leading `//` on the first line.
- **Cleanup:** some commented-out code, test data in the data files, and possibly missing image files.

## 🔮 Future Improvements

- Working cart, checkout and order history
- Inventory tracking (stock counts, low-stock alerts) and sales reports
- Hashed passwords and a proper admin account system
- One reusable product class loaded from data, replacing the many near-identical product classes
- A cleaner file format with input validation and safer reading and writing

## 👥 Team

- Ahnaf Hasan
- Sabekun Naher
- Hasan Rubayet Ratul

## 🙏 Acknowledgements

We are grateful to **Mir Md. Kawsur**, Lecturer, Department of Computer Science, Faculty of Science and Technology, American International University-Bangladesh (AIUB), who taught us Java in OOP 1. His teaching and encouragement gave us the foundation to build this project.
