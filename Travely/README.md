# Travely - Tourism & Travel Management System (MERN Stack)

A web application designed to streamline operations between **Travelers**, **Staff/Operators**, and **Administrators** in a tourism and travel booking network. The platform features travel package queries, hotel room bookings, vehicle rentals, train tickets layout, real-time user-staff chat, and administrator-level finance accounting tools.

---

## 🌟 Key Features

### 👤 Traveler Portal
*   **Accommodations & Transit:** Browse regional hotels and rent transit vehicles (cars/vans) for custom trip durations.
*   **Excursions Directory:** Discover sightseeing packages categorized by theme (Cultural, Safari, Hiking, Beaches).
*   **Train Seating:** Check timetables, select passenger seat layouts, and manage digitized transit tickets.
*   **Support Chat:** Connect directly to helpdesk staff in real time via instant message routing.
*   **Account Settings**: Manage user credentials, trigger SMTP password reset links, and submit booking cancellation refund tickets.

### 🏪 Operations & Staff Portal
*   **Hotel Configurations:** Add hotel records and manage room rates, capacities, and numbers.
*   **Vehicle Fleet Management:** Append or update rental vehicles, descriptions, and catalog items.
*   **Train Scheduling:** Maintain train routes list and monitor overall seat reservation logs.
*   **Helpdesk Panel:** Coordinate communications with active client chats.

### 🛡️ Admin / Management Dashboard
*   **Staff Registry:** Keep database profiles for back-office employees and control payroll structures.
*   **Payroll Auditor:** Calculate monthly payroll sheets and download statements as printable PDF summaries.
*   **Finance Auditor:** Track balance metrics (income vs expenses) and approve/adjust customer refunds.
*   **Security Control:** Token-based authorization barriers restricting route permissions based on roles.

---

## 🖼️ Screenshots

<details>
<summary><b>View Application Screenshots (Click to expand)</b></summary>

| Home Page | Sign Up |
| :---: | :---: |
| ![Home](screenshots/home.png) | ![Sign Up](screenshots/signup.png) |

| Vehicle Rental | Train Booking |
| :---: | :---: |
| ![Vehicle Rental](screenshots/vehiclerental.png) | ![Train Booking](screenshots/trainbooking.png) |

| Contact Us |
| :---: |
| ![Contact Us](screenshots/contactus.png) |

</details>

---

## 🛠️ Technology Stack

| Layer | Technologies Used |
|---|---|
| **Frontend** | React, React Router Dom, Axios, Formik, TailwindCSS, Sass, SweetAlert2 |
| **Backend** | Node.js, Express.js, JSON Web Tokens (JWT), Cookie Parser, WebSocket Socket.io, Nodemailer |
| **Database** | MongoDB & Mongoose Object Data Modeling (ODM) |
| **Tooling** | Nodemon, JSPDF, Multer |

---

## 📂 Project Structure

```
Travely/
├── backend/
│   ├── config/           # Database and core token configurations
│   ├── controllers/      # REST request handlers (Auth, Hotel, Vehicle, Salary)
│   ├── models/           # Mongoose schemas (User, Vehicle, Hotel, Train, Refund)
│   ├── routes/           # Express router mappings
│   ├── middleware/       # JWT verifications, role checks, and exception catchers
│   ├── server.js         # Backend server bootstrapping configurations
│   └── package.json
└── frontend/
    ├── public/           # Layout assets templates configurations
    ├── src/
    │   ├── components/   # Shared React modules (Navbar, Datatable summaries)
    │   ├── context/      # Context authentication contexts (AuthContext.js)
    │   ├── pages/        # View portals (Admin dashboard, Finance panels, Hotel bookings)
    │   ├── router/       # Frontend routes directory mapper (RouteTour.js)
    │   ├── App.js
    │   └── index.js
    └── package.json
```

---

## 🚀 Getting Started

### Prerequisites
*   Node.js (v18+ recommended)
*   MongoDB Instance running locally

---

### Step 1: Clone the Repository
```bash
git clone https://github.com/Kartikey-111/ToursTravels.git
cd ToursTravels/Travely
```

---

### Step 2: Configure Environment Variables

Create a `.env` file inside the `backend` folder:
```env
MONGO_URI=mongodb://localhost:27017/ToursAndTravels
PORT=5000
JWT=your_cookie_encryption_key
JWT_SECRET=your_security_jwt_signing_key
```

---

### Step 3: Install & Start backend
Navigate to `backend` directory, install packages, and start the development server:
```bash
cd backend
npm install
npm run dev
```

*The backend server will run on `http://localhost:5000`.*

---

### Step 4: Install & Start frontend
Navigate to `frontend` directory, install packages, and start the development client:
```bash
cd ../frontend
npm install
npm run dev
```

*The frontend development server will run on `http://localhost:3000` (or `3001` if occupied).*

---

## 🔌 API Reference

### User & Auth Endpoints (`/api/auth`)
*   `POST /register` - Client registration
*   `POST /login` - Login, registers session token cookie, returns user details
*   `POST /logout` - Logout profile and clear cookies
*   `POST /forgot-password` - Request SMTP token mailer password reset link
*   `POST /reset-password` - Update account password credentials

### Resource Directories (`/api/...`)
*   `POST /tours` - Append a tour package
*   `GET /tours` - Get excursions list
*   `POST /vehicle` - Register a rental vehicle
*   `POST /vehiclereservation` - Book a rental vehicle
*   `POST /hotels` - Add a hotel template
*   `POST /rooms/:hotelid` - Attach room profiles list inside target hotel
*   `POST /hotelreservation` - Create room lodging booking
*   `POST /train` - Append a train trip record
*   `POST /seatBookings` - Buy train passenger seats

### Admin & Auditor Operations (`/api/...`)
*   `GET /users` - View system users registry (Admin only)
*   `POST /employee` - Store new employee detail (Admin/Finance Manager only)
*   `POST /salary` - Input payroll metric details (Finance Manager only)
*   `POST /record` - Add accounting income details ledger (Finance Manager only)
*   `POST /refund` - Request booking refund approval (Auth required)

---

## 🔒 Security & Best Practices
1.  **Cookie Session Authorization:** JWT authorization tokens are passed down securely using script-inaccessible HTTPOnly cookie sessions.
2.  **Access Guarding:** Route access layers verify payload parameters and user role categorizations (`isAdmin` gates).
3.  **Password Hashing:** Passwords for all accounts are hashed using salt rounds in `bcryptjs` before persisting in MongoDB.
4.  **CORS Protection:** Cross-origin accesses are restricted inside `server.js` matching verified client origins.
