Contacts Management Application (Frontend)

This repository contains the frontend for the Contacts Management application, built with vanilla JavaScript, and connected to a Node.js + Express backend using JWT authentication.

The application allows users to securely manage personal contacts with full CRUD functionality.

✨ Features

User registration

User login (JWT authentication)

Create contacts

View contacts

Edit contacts

Delete contacts

User isolation (each user sees only their own contacts)

🧱 Project Structure
contacts-api-frontend/
├── index.html      # Main HTML structure
├── styles.css      # Application styling
├── app.js          # Frontend logic & API calls
└── README.md


The frontend is intentionally kept framework-free for simplicity and clarity.

🛠 Tech Stack

Frontend

HTML

CSS

Vanilla JavaScript

Backend (separate repository)

Node.js

Express

SQLite

JWT authentication

📋 Prerequisites

Node.js (v18+ recommended)

Backend server running locally

🔗 Backend Setup (Required)

Before starting the frontend, make sure the backend is running.

cd contacts-api-backend
node server.js


Backend should be available at:

http://localhost:3000


Verify by opening in browser:

http://localhost:3000/


Expected response:

Contacts API running ✅

🚀 Frontend Setup
Option 1: Using serve (recommended)
cd contacts-api-frontend
npx serve . -l 5173


Then open in browser:

http://localhost:5173


If port 5173 is unavailable, use another port (e.g. 5174).

Option 2: Using Python (alternative)
cd contacts-api-frontend
python3 -m http.server 5173


Then open:

http://localhost:5173

⚙️ Configuration

The frontend connects to the backend via this constant in app.js:

const API_BASE = "http://localhost:3000";


If the backend runs on a different host or port, update this value accordingly.

🔐 Authentication Flow

User registers via /auth/register

User logs in via /auth/login

Backend returns a JWT token

Token is stored in localStorage

Token is sent in every protected request using:

Authorization: Bearer <token>


Logout clears the token from storage

📡 API Endpoints Used
Method	Endpoint	Description
POST	/auth/register	Register user
POST	/auth/login	Login user
GET	/contacts	List contacts
POST	/contacts	Create contact
PUT	/contacts/:id	Update contact
DELETE	/contacts/:id	Delete contact

All /contacts endpoints require authentication.

🧪 Usage Flow

Register a new account

Log in to receive a JWT token

Create contacts

View your contact list

Edit existing contacts

Delete contacts

Log out when finished

🔒 Security Notes

Passwords are hashed on the backend

JWT tokens are validated on every request

Contacts are strictly scoped to the authenticated user

Unauthorized access returns proper HTTP errors

👩‍💻 Author

Mariam Barseghyan