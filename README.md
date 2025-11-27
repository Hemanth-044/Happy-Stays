# HappyStays 🏨

HappyStays is a modern, full-stack travel booking application designed to provide a seamless experience for travelers and hosts. Built with the **MERN Stack**, it offers a robust platform for discovering unique accommodations, managing bookings, and hosting properties.

![HappyStays Banner](https://images.unsplash.com/photo-1501785888041-af3ef285b470?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80)

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [Environment Variables](#-environment-variables)
- [Running the Application](#-running-the-application)
- [Project Structure](#-project-structure)
- [Author](#-author)

---

## ✨ Features

### **User Experience**
*   **Authentication:** Secure Sign Up & Login using JWT (JSON Web Tokens) and Google OAuth.
*   **Responsive Design:** Fully optimized for Desktop, Tablet, and Mobile devices using Tailwind CSS.
*   **Modern UI:** Clean, intuitive interface with smooth animations and a travel-themed background.
*   **About Page:** Dedicated page showcasing the mission and team behind HappyStays.

### **Booking & Discovery**
*   **Search & Explore:** Browse a wide variety of listings with high-quality images.
*   **Place Details:** View comprehensive details including amenities, location, and host info.
*   **Booking System:** Interactive calendar for selecting check-in/check-out dates with automatic price calculation.
*   **Booking Management:** View upcoming and past trips in the "My Bookings" section.

### **Hosting**
*   **Manage Listings:** Hosts can easily add, edit, and remove their properties.
*   **Image Uploads:** Seamless image uploading via URL or local file (powered by Cloudinary).
*   **Detailed Forms:** Add perks, descriptions, extra info, and check-in/out times.

---

## 🛠 Tech Stack

### **Frontend (Client)**
*   **React.js (Vite):** Fast, component-based UI library.
*   **Tailwind CSS:** Utility-first CSS framework for rapid styling.
*   **Shadcn UI:** Reusable, accessible UI components.
*   **Axios:** Promise-based HTTP client for API requests.
*   **React Router DOM:** Client-side routing.
*   **Context API:** State management for User and Place data.

### **Backend (Server)**
*   **Node.js:** JavaScript runtime environment.
*   **Express.js:** Web application framework.
*   **MongoDB (Atlas):** NoSQL database for flexible data storage.
*   **Mongoose:** ODM for MongoDB validation and schema definition.
*   **JWT & Bcrypt:** Security for authentication and password hashing.
*   **Cloudinary:** Cloud storage for managing image uploads.

---

## ⚙ Prerequisites

Before you begin, ensure you have the following installed:
*   **Node.js** (v14 or higher)
*   **npm** or **yarn**
*   **MongoDB Atlas Account** (or local MongoDB instance)
*   **Cloudinary Account** (for image hosting)
*   **Google Cloud Console Project** (for OAuth)

---

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/happy-stays.git
cd happy-stays
```

### 2. Backend Setup
Navigate to the `api` directory and install dependencies:
```bash
cd api
yarn install  # or npm install
```

### 3. Frontend Setup
Navigate to the `client` directory and install dependencies:
```bash
cd ../client
yarn install  # or npm install
```

---

## 🔐 Environment Variables

Create a `.env` file in the **`api`** directory and add the following:

```env
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key
CLIENT_URL=http://localhost:5173
CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Create a `.env` file in the **`client`** directory and add the following:

```env
VITE_API_BASE_URL=http://localhost:4000
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```

---

## ▶ Running the Application

### Start the Backend Server
In the `api` directory:
```bash
yarn start
# Server runs on http://localhost:4000
```

### Start the Frontend Client
In the `client` directory:
```bash
yarn dev
# Client runs on http://localhost:5173
```

Open [http://localhost:5173](http://localhost:5173) to view it in your browser.

---

## 📂 Project Structure

```
happy-stays/
├── api/                 # Backend (Node/Express)
│   ├── controllers/     # Route logic
│   ├── models/          # Mongoose Schemas (User, Place, Booking)
│   ├── routes/          # API Endpoints
│   └── index.js         # Server entry point
│
└── client/              # Frontend (React/Vite)
    ├── src/
    │   ├── components/  # Reusable UI components (Header, Footer, etc.)
    │   ├── pages/       # Page components (Index, Login, Account, etc.)
    │   ├── context/     # React Context providers
    │   └── App.jsx      # Main application component
    └── index.html
```

---


