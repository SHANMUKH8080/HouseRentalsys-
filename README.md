# 🏠 RentEasy — House Rental System

A full-stack web application for renting and listing houses, built with **Flask** on the backend and a responsive **HTML/CSS/JS** frontend. Features include user authentication, property listings, booking management, and an AI-powered recommendation engine.

---

## 📁 Project Structure

```
rental_app/
├── app.py                  # Main Flask application (routes, models, AI engine)
├── requirements.txt        # Python dependencies
├── static/
│   ├── css/               # Custom stylesheets
│   └── js/                # Client-side scripts
└── templates/
    ├── base.html           # Shared layout / navigation
    ├── home.html           # Landing page with featured listings
    ├── listings.html       # Searchable property listings
    ├── house_detail.html   # Individual property detail page
    ├── ai_suggest.html     # AI recommendation form & results
    ├── dashboard.html      # User dashboard (bookings & listings)
    ├── post_house.html     # Owner: post a new house
    ├── login.html          # Login page
    └── register.html       # Registration page

house_rental.html           # Standalone frontend prototype (single-file UI)
```

---

## ✨ Features

### For Tenants
- Browse and search property listings by location, BHK, and price
- View detailed house information (amenities, deposit, contact)
- Book a house with one click
- Cancel active bookings from the dashboard
- AI-powered house recommendations based on preferences

### For Owners
- Post new house listings with photos, description, and amenities
- Manage (view / delete) all posted properties from the dashboard
- View bookings made on your properties

### General
- User registration and login with role selection (Tenant / Owner)
- Session-based authentication with secure password hashing
- Stats overview on the home page (total houses, bookings, owners)
- Responsive UI with a green-accented design system

---

## 🤖 AI Recommendation Engine

Located in `app.py` under `ai_recommend()`, the engine uses **content-based filtering with cosine similarity** (via `scikit-learn`) to match user preferences to available listings.

**Inputs:** preferred location, max price, BHK count, WiFi needed, parking needed  
**Output:** top 3 matching houses with a percentage match score

Each house is converted to a feature vector covering location encoding, normalized price, BHK match, and amenity scores. The user's preference is converted to the same vector space, and cosine similarity determines the best matches.

---

## 🗄️ Database Models

| Model     | Key Fields                                                        |
|-----------|-------------------------------------------------------------------|
| `User`    | id, name, email, password (hashed), role (`tenant` / `owner`)   |
| `House`   | id, owner_id, title, location, price, bhk, deposit, has_wifi, has_parking, description, contact |
| `Booking` | id, user_id, house_id, status (`active` / `cancelled`), booked_on |

Database: **SQLite** via Flask-SQLAlchemy (`renteasy.db` created on first run).  
Sample data is seeded automatically on startup if the database is empty.

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- pip

### Installation

1. **Clone or extract the project**
   ```bash
   cd rental_app
   ```

2. **Create and activate a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate        # macOS/Linux
   venv\Scripts\activate           # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python app.py
   ```

5. **Open in your browser**
   ```
   http://127.0.0.1:5000
   ```

The database (`renteasy.db`) is created automatically on first run, and sample house listings are seeded for immediate testing.

---

## 🔑 Demo Credentials

A demo owner account is seeded automatically:

| Field    | Value             |
|----------|-------------------|
| Email    | demo@owner.com    |
| Password | demo123           |

You can register new tenant or owner accounts from the `/register` page.

---

## 🌐 Routes

| Route                     | Method     | Description                          |
|---------------------------|------------|--------------------------------------|
| `/`                       | GET        | Home page with featured listings     |
| `/listings`               | GET        | Browse & filter all listings         |
| `/house/<id>`             | GET        | House detail page                    |
| `/book/<house_id>`        | POST       | Book a house (tenant)                |
| `/cancel/<booking_id>`    | POST       | Cancel a booking (tenant)            |
| `/post-house`             | GET / POST | Post a new listing (owner)           |
| `/delete-house/<id>`      | POST       | Delete a listing (owner)             |
| `/ai-suggest`             | GET / POST | AI recommendation page               |
| `/dashboard`              | GET        | User dashboard                       |
| `/register`               | GET / POST | Register a new account               |
| `/login`                  | GET / POST | Log in                               |
| `/logout`                 | GET        | Log out                              |

---

## 🛠️ Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Backend    | Python, Flask, Flask-SQLAlchemy     |
| Database   | SQLite                              |
| Auth       | Werkzeug (password hashing), Flask sessions |
| AI Engine  | scikit-learn (cosine similarity), NumPy |
| Frontend   | HTML5, CSS3, Vanilla JS             |
| Icons      | Tabler Icons (CDN)                  |

---

## ⚙️ Configuration

In `app.py`, update these before deploying to production:

```python
app.secret_key = 'your-secret-key-change-this'   # ← Change to a strong random key
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///renteasy.db'  # ← Switch to PostgreSQL/MySQL for production
```

---

## 📌 Notes

- The `house_rental.html` file is a standalone single-page prototype of the frontend UI. It does not require the Flask backend and can be opened directly in a browser for design reference.
- The AI engine uses only in-memory feature vectors; no external ML model or API is required.
- All uploaded images in listings are currently represented by emoji/color placeholders. Image upload support can be added with Flask's `werkzeug.utils.secure_filename`.

---

## 📄 License

This project is for educational/demo purposes. Feel free to extend and adapt it for your own use.
<img width="951" height="437" alt="Screenshot 2026-06-25 123426" src="https://github.com/user-attachments/assets/c4dd0157-f90f-4b09-ad9a-77ca84824cdb" />
<img width="693" height="373" alt="Screenshot 2026-06-25 123446" src="https://github.com/user-attachments/assets/79168bcb-00b6-4fa9-90cc-3df956d10924" />
<img width="411" height="248" alt="image" src="https://github.com/user-attachments/assets/9018a5b8-bb57-4007-8f9b-baab26c5c60f" />
<img width="416" height="226" alt="image" src="https://github.com/user-attachments/assets/414309b4-abf1-4162-98a0-4cc399fef54d" />
<img width="419" height="220" alt="image" src="https://github.com/user-attachments/assets/0e481b24-613b-4b03-8997-48879f861a11" />





