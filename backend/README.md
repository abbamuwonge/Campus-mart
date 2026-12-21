# CampusMart Backend (FastAPI)

The CampusMart backend is a REST API built with **FastAPI and Python**. It connects the Flutter mobile application to the database and handles authentication, user accounts, marketplace listings, categories, favourites, purchase requests and messaging.

The API returns JSON over HTTP, uses SQLAlchemy for database operations, stores passwords as bcrypt hashes and protects restricted endpoints using JWT authentication.

It supports SQLite for local development and PostgreSQL for production deployment.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| FastAPI | Building REST API endpoints |
| SQLAlchemy | Database operations and relationships |
| SQLite | Local development database |
| PostgreSQL | Production database |
| bcrypt | Password hashing |
| JWT | User authentication |
| Uvicorn | Running the FastAPI server |
| Pytest | Automated backend testing |
| Postman | API testing |

## Requirements

You need:

- Python 3.10 or newer.
- pip (Python package installer).
- Git.

For optional API testing, install Postman. Node.js is required only if you want to run the Postman collection using Newman.

## 1. Get the Project

Clone the repository if you have not already downloaded it:

```bash
git clone https://github.com/abbamuwonge/Campus-mart.git
```

Open the project directory and navigate into the backend folder:

```bash
cd Campus-mart/backend
```

If you have already cloned the repository, simply navigate to its `backend` directory.

## 2. Create a Virtual Environment

A virtual environment keeps the backend dependencies separate from other Python projects.

```bash
python -m venv venv
```

## 3. Activate the Virtual Environment

**Windows (PowerShell):**

```powershell
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**

```cmd
venv\Scripts\activate.bat
```

**macOS and Linux:**

```bash
source venv/bin/activate
```

When activated, the terminal normally displays `(venv)` before the current directory.

## 4. Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

## 5. Start the Backend Server

Run the following command from inside the `backend/` directory:

```bash
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

When the server starts successfully, the API will be available at:

- **Local API:** http://127.0.0.1:8000
- **Swagger API Documentation:** http://127.0.0.1:8000/docs
- **Alternative API Documentation:** http://127.0.0.1:8000/redoc

The `--reload` option automatically restarts the server when code changes are detected. It is useful during development.

## 6. Database Configuration

CampusMart supports two database environments.

| Environment | Database |
|---|---|
| Local development | SQLite |
| Production deployment | PostgreSQL hosted on Supabase |

For local development, the default database configuration is:

```text
sqlite:///./campusmart.db
```

The database file `campusmart.db` and its tables are created automatically on the first start.

The application also creates the nine marketplace categories and an administrator account automatically when needed.

Configure `ADMIN_EMAIL` and `ADMIN_PASSWORD` through environment variables before the first start if you want to set the administrator credentials yourself.

The production backend is hosted on Render and connects to the PostgreSQL database hosted on Supabase.

**Important:** Local development and production use separate database configurations. The local SQLite database is not the same database used by the deployed application.

## 7. Calling the API from the Flutter Application

The Flutter application must use the correct API address depending on where it is running.

| Where the application runs | API Base URL |
|---|---|
| Android emulator | `http://10.0.2.2:8000` |
| iOS simulator or Flutter web | `http://127.0.0.1:8000` |
| Real Android phone on the same Wi-Fi | `http://YOUR_LAPTOP_IP:8000` |

For a physical Android phone, replace `YOUR_LAPTOP_IP` with your computer's local network IP address.

The backend must be started with `--host 0.0.0.0` to allow other devices on the network to access it.

### Image Uploads

Uploaded photos are stored locally in the `uploads/` directory during local development.

Photos are served through:

```text
/uploads/<file>
```

The complete image address is:

```text
API_BASE_URL + image_url
```

For example, if the API returns an image URL of `/uploads/example.jpg`, the Flutter application combines it with the API base URL to display the image.

## 8. Using the Swagger API Documentation

FastAPI provides an interactive API testing interface through Swagger.

Open:

http://127.0.0.1:8000/docs

Follow these steps to test authentication:

1. Open `POST /auth/register`, click **Try it out** and register a new user.
2. Open `POST /auth/login`, enter the login details and copy the returned `access_token`.
3. Click **Authorize** at the top of the Swagger page.
4. Paste the access token and authorize.
5. You can now test protected endpoints.

The authentication token allows the API to identify the logged-in user and check access permissions.

## 9. Application Settings

The backend supports the following optional environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `SECRET_KEY` | Development value | Secret key used to sign JWT tokens. |
| `DATABASE_URL` | `sqlite:///./campusmart.db` | Database connection URL. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `1440` | Token lifetime (24 hours). |
| `UPLOAD_DIR` | `./uploads` | Directory where uploaded photos are stored. |
| `ADMIN_EMAIL` | Application default | Email address for the seeded administrator account. |
| `ADMIN_PASSWORD` | Application default | Password for the seeded administrator account. |

### Security Notes

- Set a strong, private `SECRET_KEY` for production.
- Set secure administrator credentials using environment variables.
- Never commit database passwords, JWT secrets or administrator passwords to GitHub.
- Do not use development credentials in a production environment.

## 10. API Endpoints

The backend provides the following API endpoints:

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/auth/register` | Public | Create account (201) |
| POST | `/auth/login` | Public | Log in and return `access_token` |
| GET | `/auth/me` | Token | Get current user |
| PUT | `/users/me` | Token | Edit profile |
| DELETE | `/users/me` | Token | Delete account with its data |
| GET | `/users/me/items` | Token | View personal listings |
| GET | `/categories` | Public | List categories |
| POST, PUT, DELETE | `/categories`, `/categories/{id}` | Admin | Manage categories |
| GET | `/items` | Public | Search, filter, sort and paginate items |
| GET | `/items/{id}` | Public | View item details |
| POST | `/items` | Token | Post an item |
| PUT | `/items/{id}` | Owner | Edit item |
| PATCH | `/items/{id}/status` | Owner | Update item status |
| DELETE | `/items/{id}` | Owner or admin | Delete item |
| POST | `/items/{id}/image` | Owner | Upload item photo |
| GET, POST | `/favorites` | Token | List or add favourites |
| DELETE | `/favorites/{item_id}` | Token | Remove a favourite |
| POST | `/orders` | Token | Send a purchase request |
| GET | `/orders/mine` | Token | View requests sent |
| GET | `/orders/received` | Token | View requests received |
| PATCH | `/orders/{id}/status` | Buyer or seller | Update order status |
| POST | `/messages` | Token | Send a message |
| GET | `/messages/conversations` | Token | View inbox |
| GET | `/messages/thread?with_user=&item_id=` | Token | View a conversation |

### Item Search and Filtering

The `GET /items` endpoint supports the following query parameters:

- `q` – Search using keywords.
- `category_id` – Filter by category.
- `min_price` – Minimum price.
- `max_price` – Maximum price.
- `condition` – Filter by item condition.
- `campus` – Filter by university.
- `sort` – Sort available results.
- `page` – Select the results page.

### API Response Status Codes

| Status Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource successfully created |
| 400 | Invalid input or validation error |
| 401 | Missing or invalid authentication token |
| 403 | User is not allowed to perform the action |
| 404 | Requested resource not found |

Validation errors return a structured response similar to:

```json
{
  "detail": "Validation failed",
  "errors": [
    {
      "field": "field_name",
      "message": "Error description"
    }
  ]
}
```

## 11. Rules Built into the API

The backend enforces the following application rules:

- Passwords are stored only as bcrypt hashes, and the API never returns password hashes.
- A buyer cannot send a purchase request for their own item.
- A buyer cannot create a second open request for the same item.
- Accepting a purchase request changes the item status to `reserved`.
- Completing a purchase changes the item status to `sold` and rejects other pending requests.
- Rejecting an accepted request or cancelling a pending request makes the item available again.
- The buyer and seller can see each other's phone numbers only after a request is accepted.
- Every user sees only their own favourites, orders and messages.
- Only authorised administrators can manage marketplace categories.

## 12. Testing the Backend

The project includes database verification, automated tests and a Postman collection.

### 12.1 Database Check

The `check_database.py` script checks whether the actual database matches the ERD and data dictionary in the system design document.

Run:

```bash
python check_database.py
```

To display the database tables and their columns:

```bash
python check_database.py --show
```

Start the API at least once before running the check so that the local database exists.

The script checks:

- Database tables and columns.
- Data types and constraints.
- Primary keys and foreign keys.
- Unique fields.
- Orphan records.
- Password hashing.
- Duplicate email addresses.
- Invalid purchase requests.
- Messages sent to oneself.
- Invalid item prices.

The script returns an exit code of 1 when a check fails, making it suitable for automated testing.

If the ERD changes, update the `SPEC` section in `check_database.py` together with `app/models.py`.

### 12.2 Automated Tests (Pytest)

Run:

```bash
pytest
```

The automated tests use a temporary database so that your actual development data is not affected.

They cover:

- Login and registration rules.
- Validation and authentication responses.
- User ownership and permissions.
- Searching and filtering.
- Favourites.
- Purchase request and order management.
- Messaging.
- Administrator permissions.
- Account deletion.
- Database verification.

### 12.3 Postman API Testing

The project includes a Postman collection:

```text
postman/CampusMart.postman_collection.json
```

The collection contains 79 requests covering positive and negative API test cases.

To run it:

1. Start the backend API.
2. Open Postman.
3. Select **Import** and choose the collection file.
4. Open the collection and check the variables:
   - `baseUrl`
   - `adminEmail`
   - `adminPassword`
5. Open the Collection Runner.
6. Run all requests in order.

The collection registers two new test users, stores their tokens and IDs in variables, tests the API endpoints and deletes the test users at the end.

**Photo upload test:** The Upload Photo request requires a real JPG or PNG file in its Body tab. Without a file, the API correctly returns a 400 response, which the collection accepts.

#### Running Postman Tests from the Command Line

If Node.js is installed, Newman can run the collection from the terminal:

```bash
npx newman run postman/CampusMart.postman_collection.json
```

Each request description identifies the requirement it checks, such as FR1 or NFR5. The results can be used in the testing section of the project report.

## 13. Project Structure

The backend source code is organised as follows:

```text
backend/
│
├── app/
│   ├── routers/
│   │   ├── auth.py
│   │   ├── users.py
│   │   ├── categories.py
│   │   ├── items.py
│   │   ├── favorites.py
│   │   ├── orders.py
│   │   └── messages.py
│   │
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   ├── security.py
│   ├── serializers.py
│   ├── files.py
│   └── seed.py
│
├── tests/
├── postman/
│   └── CampusMart.postman_collection.json
│
├── check_database.py
├── uploads/
├── requirements.txt
└── README.md
```

### Main File Descriptions

| File or Folder | Description |
|---|---|
| `main.py` | Creates the FastAPI application, configures CORS, error handling and routers. |
| `config.py` | Manages application settings and environment variables. |
| `database.py` | Handles database connections and sessions. |
| `models.py` | Defines the six database tables and their relationships. |
| `schemas.py` | Validates API requests and responses. |
| `security.py` | Handles password hashing, JWT tokens and authentication dependencies. |
| `serializers.py` | Controls how data is returned, including phone number visibility. |
| `files.py` | Handles photo uploads, storage and deletion. |
| `seed.py` | Creates the initial categories and administrator account. |
| `routers/` | Contains the API endpoints for the different application modules. |
| `tests/` | Contains automated backend tests. |
| `postman/` | Contains the Postman API testing collection. |
| `check_database.py` | Compares the actual database with the ERD and data dictionary. |
| `requirements.txt` | Lists the Python packages required by the backend. |

The `uploads/` folder stores uploaded photos during local development and is not committed to GitHub.

## 14. Stopping the Backend Server

To stop the running server, return to the terminal and press:

```text
CTRL + C
```

To leave the Python virtual environment, run:

```bash
deactivate
```

## 15. Deployed Backend

The production version of the CampusMart backend is hosted on Render.

**Live API Documentation:**

https://campus-mart-1-blcn.onrender.com/docs

The deployed FastAPI backend connects to the production PostgreSQL database hosted on Supabase.

The distributed Android APK communicates with this deployed backend. Users installing the APK do not need to install Python, create a local database or run the backend on their computers. An internet connection is required.

---

**CampusMart – Student Marketplace**

*Buy · Sell · Connect*

Islamic Call University College  
Mobile Application & Design  
Year 3, Semester 1 (Weekend)