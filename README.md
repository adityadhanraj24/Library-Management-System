# Library Management System (LMS)

A comprehensive, full-stack Library Management System built with the MERN stack (MongoDB, Express.js, React.js, Node.js). This system provides distinct portals and tailored functionalities for Students, Librarians, and Administrators, ensuring smooth library operations, inventory management, and user engagement.

---

## 🚀 Features by Role

### 🎓 Student Portal
*   **Personal Dashboard:** View active book issues, overdue alerts, and pending fines.
*   **Library Telemetry:** Check real-time seat availability across different library branches and view a GitHub-style activity heatmap.
*   **Book Catalog:** Browse the library's collection, search by title/author/ISBN, filter by categories, and add books to a personal wishlist.
*   **History & Transactions:** View a detailed history of borrowed books and current fines.
*   **System Notices:** Receive important announcements and event alerts from the library administration.
*   **Facility Complaints:** Submit and track maintenance or facility complaints (e.g., broken AC, lighting issues) directly to the admin.

### 📚 Librarian Portal
*   **Point of Sale (POS):** Quickly issue and return books using student IDs and book ISBNs.
*   **Inventory Management:** Add new books (single entry or bulk CSV upload), update existing records, and track available vs. total copies.
*   **Student Management:** Register new students, update their details, and monitor their borrowing history.
*   **Defaulters List:** Easily identify and manage students with overdue books or unpaid fines.

### ⚙️ Admin Portal
*   **Global Dashboard:** Overview of system health, total users, and active transactions.
*   **Staff Management:** Add, edit, and remove Librarian accounts, and manage their assigned shifts.
*   **Complaints Inbox:** Review and resolve facility complaints submitted by students.
*   **Notice Board:** Draft and publish global announcements (Alerts, Events, Updates) that appear on student dashboards.
*   **System Settings & Finance:** Configure business rules like maximum book limits for UG/PG students and view lifetime fine revenue.

---

## 🛠️ Technology Stack

*   **Frontend:** React.js, Tailwind CSS, React Router DOM, React Hot Toast (for notifications), React Icons
*   **Backend:** Node.js, Express.js
*   **Database:** MongoDB (via Mongoose)
*   **Authentication:** JSON Web Tokens (JWT) & bcrypt for password hashing
*   **File Uploads:** Multer & Cloudinary (for book covers, profile pictures, and complaint attachments)

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### Prerequisites
*   Node.js installed on your machine.
*   A MongoDB database (local or MongoDB Atlas).
*   A Cloudinary account (for image uploads).

### 1. Clone the Repository
```bash
git clone https://github.com/adityadhanraj24/Library-Management-System.git
cd Library-Management-System
```

### 2. Backend Setup
```bash
cd Backend
npm install
```

Create a `.env` file in the `Backend` directory with the following variables:
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key

# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Start the backend server:
```bash
npm run dev
# or
node index.js
```

### 3. Frontend Setup
Open a new terminal window/tab:
```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend` directory (if needed for API URLs) or ensure the Axios base URL points to your backend (default is `http://localhost:5000/api`).

Start the frontend development server:
```bash
npm run dev
```

---

## 📝 Seed Data (Optional)
If you want to populate the database with sample data for testing, you can use the provided seed scripts in the `Backend` folder:
```bash
cd Backend
node seed_students.js
node seed_complaints.js
# ... execute other seed scripts as needed
```
