# URL Shortener – Spring Boot

A simple **URL Shortener web application** built using **Spring Boot** that generates short URLs and redirects users to the original links using proper HTTP semantics. The project is intentionally kept lightweight and focuses on **clean architecture, correct request flow, and core backend concepts** rather than production-scale persistence.

---

## 🚀 Features

* Generate short URLs for long links
* Redirect short URLs to original URLs using **HTTP 302 (Found)**
* **Idempotent URL creation** – same long URL always returns the same short URL during runtime
* **Collision handling** while generating short codes
* **Server-side validation** for input URLs
* Dynamic short URL generation (no hardcoded base URL)
* Clean **MVC architecture**

---

## 🧠 Design Decisions

### 1. MVC Architecture

The application follows the **Model–View–Controller** pattern:

* **Controller**: Handles HTTP requests and responses
* **Service**: Contains all business logic (short code generation, validation, collision handling)
* **View**: Thymeleaf templates used for rendering UI

This separation keeps the codebase modular, testable, and easy to extend.

---

### 2. Redirect Handling (HTTP 302)

The application uses **HTTP 302 (Found)** for redirection instead of 301:

* Avoids aggressive browser caching
* Allows tracking and analytics at the server level
* Keeps redirect behavior flexible

---

### 3. In-Memory Storage (Intentional)

This version of the project uses **in-memory data structures** to store:

* `shortCode → originalUrl` mappings

This choice was made deliberately to:

* Focus on request handling and business logic
* Avoid unnecessary persistence complexity
* Keep the project simple and educational

⚠️ **Note:** All mappings are lost when the application restarts. Persistence would be required for production use.

---

### 4. Idempotent URL Creation

If the same long URL is submitted multiple times during runtime:

* The service returns the **same short URL**
* Duplicate mappings are avoided

This improves consistency and prevents unnecessary growth of mappings.

---

### 5. Collision Handling

Short codes are generated dynamically. If a generated code already exists:

* If it maps to the same original URL → reuse it
* If it maps to a different URL → generate a new code

This ensures uniqueness and correctness of redirects.

---

## 🛠 Tech Stack

* **Java**
* **Spring Boot**
* **Spring MVC**
* **Thymeleaf** (HTML templates)

---

## ▶️ How to Run the Project

### Prerequisites

* Java 8 or above
* Gradle

### Steps

```bash
git clone <repository-url>
cd url-shortener
./gradlew bootRun
```

Open your browser and navigate to:

```
http://localhost:8080
```

---

## 📌 Limitations

* No database integration (in-memory only)
* Not suitable for production use as-is
* No authentication or rate limiting

---

## 🔮 Possible Enhancements

* Add database persistence (JPA + MySQL/PostgreSQL)
* Add expiration time for short URLs
* Add analytics (click count, timestamps)
* Add REST APIs
* Improve collision handling using Base62 encoding
* Deploy behind reverse proxy

---

## 🎯 Purpose of This Project

This project was built to demonstrate:

* Understanding of Spring Boot request flow
* Proper use of HTTP status codes
* Clean service-layer design
* Handling real-world problems like idempotency and collisions

It serves as a **learning-focused backend project** rather than a production-grade system.

---

## 👤 Author

**Mohammed Kaif Tungekar**

---

If you are reviewing this project as an interviewer, feel free to ask about scalability, persistence, or architectural extensions — all design trade-offs were made consciously.
