# CampusMart – Student Marketplace

**Islamic Call University College · Mobile Application & Design · Year 3, Semester 1 (Weekend)**

Capstone project · Demo: 23 November 2026

CampusMart is a mobile app where students buy and sell items within and across university communities (*Buy · Sell · Connect*). Students can trade textbooks, phones, laptops, hostel items, clothes, stationery and services such as printing and tutoring.

The app provides one searchable marketplace for students instead of relying on scattered WhatsApp posts and notice boards.

---

## Group Members

| Name | Registration Number | Course | Role |
|---|---|---|---|
| Kamara Yusuf | 241-22302-7631 | BIT Weekend | Backend Lead |
| Muwonge Abbasi | 241-21301-7261 | BCS Weekend | Flutter Lead |
| Waziri Aslam | 241-22302-7521 | BIT Weekend | Analyst and Integration Lead |

All three members contribute to the project through coding, testing, documentation and regular Git commits.

---

## The Problem and Our Solution

Students often trade items through class WhatsApp groups and notice boards. These platforms make it difficult to search for items, compare prices and identify sellers within the student community.

CampusMart provides a central marketplace where students can:

- Register and log in.
- Post items with photos, prices, conditions and pickup information.
- Browse items by category.
- Search using keywords.
- Filter and sort available items.
- Save items to favourites.
- Message sellers.
- Send and manage purchase requests.
- Track orders from request to completion.

Payment and delivery are outside the scope of the project. Buyers and sellers arrange cash or mobile money payments and meet-ups themselves.

---

## Features

| Area | Implemented Features |
|---|---|
| Authentication | Registration, login, JWT authentication, password hashing and logout |
| Profile | View and edit personal information, university and phone number |
| Listings | Create, view, edit and delete listings; update item status; upload photos |
| Discovery | Search, category browsing, filtering, sorting and pagination |
| Favourites | Save, remove and view favourite items |
| Orders | Send purchase requests, accept, reject, cancel and complete orders |
| Messages | View conversations and communicate with sellers |
| Administration | Manage categories and remove inappropriate listings |
| Error Handling | Loading indicators, error messages and retry options when the server is unavailable |

---

## Screenshots

Screenshots are stored in `docs/screenshots/`.

| Home | Sell an Item | Orders |
|---|---|---|
| ![Home](docs/screenshots/home.jpg) | ![Sell](docs/screenshots/sell.jpg) | ![Orders](docs/screenshots/orders.jpg) |

| Inbox | Account |
|---|---|
| ![Inbox](docs/screenshots/inbox.jpg) | ![Account](docs/screenshots/account.jpg) |

---

## Try CampusMart

There are two ways to use CampusMart, depending on whether you want to run the source code or simply install the application.

### Option 1: Download and Install the Android APK

This is the easiest way to try CampusMart without setting up the development environment.

**[Download CampusMart Android APK](https://drive.google.com/file/d/1UNqMibCedSQ_nBwl8uzeSffPv7b-AsNn/view?usp=sharing)**

The distributed APK is connected to the deployed system:

| Component | Deployment |
|---|---|
| Mobile Application | Android APK |
| Backend API | FastAPI hosted on Render |
| Database | PostgreSQL hosted on Supabase |

**How it works:**

1. Open the APK download link.
2. Download the APK to your Android phone.
3. Install the application. Your phone may ask you to allow installation from that source.
4. Open CampusMart and register or log in.
5. Start using the marketplace.

The APK communicates with the deployed Render API, which stores and retrieves information from the Supabase PostgreSQL database.

**Important:** You need an internet connection to use this deployed version. You do not need to install Python, Flutter, run a local server or configure a local database.

### Option 2: Run the Source Code Locally

This option is for developers, lecturers or anyone who wants to inspect the source code and run the project on their own computer.

The local development version uses:

| Component | Local Development |
|---|---|
| Mobile Application | Flutter |
| Backend API | FastAPI running on the computer |
| Database | SQLite |
| API Address | `http://localhost:8000` |

In this version, the backend runs locally and the Flutter application communicates with that local backend.

Follow the instructions below to run it.

---

## Changes from the Design Document

The final application follows the design document with these changes:

| Design Document | Final Application |
|---|---|
| Home, Favourites, Sell, Orders, Profile | Home, Saved, Sell, Orders, Inbox, Account |
| Students identified by campus | Students identified by university |
| Orders screen with two tabs | One Orders screen showing buying and selling activities |
| Teal colour scheme | Orange and white, with light and dark mode |

---

## Technology

| Layer | Technology |
|---|---|
| Mobile Application | Flutter and Dart |
| State Management | Provider |
| API Communication | HTTP |
| Secure Token Storage | Flutter Secure Storage |
| Image Selection | Image Picker |
| Backend | FastAPI and Python |
| Database | SQLite for local development; PostgreSQL for deployment |
| Production Database Hosting | Supabase |
| Backend Hosting | Render |
| Authentication | bcrypt password hashing and JWT |
| API Documentation | Swagger / OpenAPI |
| Development Tools | Postman, dbdiagram.io, Figma and GitHub |

---

## Repository Structure

The repository is organised as follows:

```text
Campus-mart/
│
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── files.py
│   │   ├── main.py
│   │   ├── models.py
│   │   └── schemas.py
│   │
│   ├── requirements.txt
│   └── README.md
│
├── campusmart-flutter-app/
│   ├── lib/
│   │   ├── models/
│   │   ├── services/
│   │   ├── screens/
│   │   └── widgets/
│   │
│   ├── assets/
│   ├── android/
│   ├── pubspec.yaml
│   └── setup.md
│
├── docs/
│   ├── screenshots/
│   ├── CampusMart_System_Analysis_and_Design_Document.pdf
│   ├── ERD.png
│   └── API documentation
│
├── .gitignore
└── README.md
```

**Note:** The Flutter project is stored in `campusmart-flutter-app/`, not `app/`. Its setup instructions are in `campusmart-flutter-app/setup.md`.

---

## Database Design

CampusMart uses six main database tables:

1. `users`
2. `categories`
3. `items`
4. `orders`
5. `favorites`
6. `messages`

### Main Relationships

- One user can post many items.
- One category can contain many items.
- One user can place many orders.
- One item can receive many purchase requests.
- The `favorites` table connects users and items.
- The `messages` table connects senders and receivers and can reference an item.

The complete Entity Relationship Diagram (ERD), data dictionary and database design are available in the `docs/` directory.

---

## How to Run the Project Locally

### Requirements

Install the following before running the source code:

- Python 3.10 or newer.
- Flutter SDK.
- Android Studio or an Android phone with USB debugging enabled.
- Git.

### Step 1: Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/abbamuwonge/Campus-mart.git
cd Campus-mart
```

### Step 2: Run the Backend

Open the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

On macOS or Linux:

```bash
source venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The local backend will be available at:

- API: `http://localhost:8000`
- Swagger documentation: `http://localhost:8000/docs`

The local database is created and initial categories are seeded when the backend starts, according to the local backend configuration.

For additional backend instructions, see `backend/README.md`.

### Step 3: Run the Flutter Application

Open a second terminal window. From the repository root, enter:

```bash
cd campusmart-flutter-app
```

Get the Flutter dependencies:

```bash
flutter pub get
```

Before running the application, make sure its API base URL is configured to point to your local backend.

Use the appropriate address:

| Device | Local API Base URL |
|---|---|
| Android Emulator | `http://10.0.2.2:8000` |
| Physical Android Phone on the Same Wi-Fi | `http://YOUR_LAPTOP_IP:8000` |

For a physical phone, replace `YOUR_LAPTOP_IP` with your computer's local network IP address.

For more information about the Flutter setup and configuration, read:

`campusmart-flutter-app/setup.md`

Run the application:

```bash
flutter run
```

### Step 4: Build Your Own APK (Optional)

If you want to generate an APK from the local source code, run:

```bash
flutter build apk --release
```

The generated APK will be available at:

```text
campusmart-flutter-app/build/app/outputs/flutter-apk/app-release.apk
```

Remember that an APK built using the local development configuration may point to your local backend. It will not automatically use the deployed Render API unless its API configuration is changed accordingly.

---

## Deployed System Architecture

The deployed version uses a hosted backend and database.

```text
Android Phone
     |
     | CampusMart APK
     |
     v
FastAPI Backend
Hosted on Render
     |
     |
     v
PostgreSQL Database
Hosted on Supabase
```

The Flutter application sends requests to the Render backend. The backend processes the requests and communicates with the Supabase PostgreSQL database.

This means users installing the distributed APK do not need to run the backend or database on their own computers.

---

## API Overview

All protected endpoints require an authentication header:

```http
Authorization: Bearer <token>
```

| Group | Endpoints |
|---|---|
| Authentication and Profile | `POST /auth/register`, `POST /auth/login`, `GET /auth/me`, `PUT /users/me`, `DELETE /users/me` |
| Categories | `GET /categories`, `POST /categories`, `PUT /categories/{id}`, `DELETE /categories/{id}` |
| Items | `GET /items`, `GET /items/{id}`, `POST /items`, `PUT /items/{id}`, `PATCH /items/{id}/status`, `DELETE /items/{id}` |
| Favourites | `GET /favorites`, `POST /favorites`, `DELETE /favorites/{item_id}` |
| Orders | `POST /orders`, `GET /orders/mine`, `GET /orders/received`, `PATCH /orders/{id}/status` |
| Messages | `POST /messages`, `GET /messages/conversations`, `GET /messages/thread` |

Common response codes include:

- `200` – Successful request.
- `201` – Resource created.
- `400` – Validation error.
- `401` – Unauthorised.
- `403` – Forbidden.
- `404` – Resource not found.

### Live API Documentation

The deployed API documentation can be accessed here:

**[CampusMart Live API Documentation – Swagger](https://campus-mart-1-blcn.onrender.com/docs)**

---

## Business Rules

- A buyer cannot send a purchase request for their own item.
- Accepting a purchase request changes the item status to reserved.
- Completing a purchase changes the item status to sold.
- Rejecting or cancelling a pending request makes the item available again.
- A seller's phone number is visible only to logged-in users.
- Password hashes are never returned by the API.

---

## Documentation

| Resource | Description |
|---|---|
| [System Analysis and Design Document](docs/CampusMart_System_Analysis_and_Design_Document.pdf) | System analysis and design document |
| [Entity Relationship Diagram](docs/ERD.png) | Entity Relationship Diagram |
[API Documentation](docs/API_Documentation.md) | API endpoints and documentation |
| [Application Screenshots](docs/screenshots/) | Application screenshots |
| [Backend Setup Guide](backend/README.md) | Backend setup and running instructions |
| [Flutter Setup Guide](campusmart-flutter-app/SETUP.md) | Flutter setup and configuration instructions |
---

## Teamwork

The project was developed collaboratively using Git and GitHub.

Each group member has a defined responsibility, but all members contribute to coding, testing, integration and documentation.

The GitHub repository contains the project source code and development history.

---

## Acknowledgements

Islamic Call University College, Mobile Application & Design course.

Reference platforms for the project idea: Jiji Uganda and ZiBuy Uganda.

**CampusMart – Buy · Sell · Connect.**