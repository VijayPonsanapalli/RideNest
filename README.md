# 🚗 RIDENEST – SMART GROUP RIDE-HAILING PLATFORM

A modern, scalable group ride-hailing web application built using **React.js**, **Node.js**, and **MongoDB**, enabling users to book shared large-capacity vehicles such as **vans, tempos, and minibuses** for efficient group travel.  
Powered by the **Google Maps Platform APIs** for **real-time tracking**, **route optimization**, and **geolocation accuracy**, RideNest also features **She Mode** for women’s safety, **cost-sharing**, and **CO₂ footprint tracking** for sustainable travel.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-None-lightgrey)
![Stars](https://img.shields.io/badge/Stars-0-lightgrey?logo=github)
![Forks](https://img.shields.io/badge/Forks-0-lightgrey?logo=github)


## ✨ Features

*   **🚘 Group Ride Booking:** Book vans, minibuses, or tempos for large-group travel — ideal for families, friends, and team events.
*   **🗺️ Google Maps API Integration:** Real-time location tracking, distance calculation, and smart routing powered by:
    * **Directions API** – calculates optimal multi-stop routes.
    * **Distance Matrix API** – provides accurate ETAs and fare estimates.
    * **Geocoding API** – converts user addresses to precise coordinates.
*   **👩‍🦰 She Mode (Women-Only):** A safety-first mode that connects women passengers with verified women drivers.
*   **💸 Smart Cost-Sharing:** Automatically splits fares among passengers for transparent and affordable rides.
*   **🌿 CO₂ Footprint Tracking:** Displays your trip’s environmental impact and estimated carbon savings.
*   **⚙️ MERN Stack Architecture:** Built with MongoDB, Express.js, React.js, and Node.js for speed and scalability.
*   **🔐 Secure Authentication:** Implements JWT-based authentication and encrypted user sessions.
*   **📱 Responsive Design:** Works seamlessly on both desktop and mobile devices.


## 🚀 Installation Guide

Set up and run **RideNest** locally in a few simple steps.

### Prerequisites

Make sure you have the following installed:

* [Node.js](https://nodejs.org/en/download/) (LTS version recommended)
* [npm](https://www.npmjs.com/) or [Yarn](https://yarnpkg.com/)
* [MongoDB](https://www.mongodb.com/try/download/community) (local or cloud)
* A valid **Google Maps API key** (for Directions, Distance Matrix, and Geocoding APIs)

---

### 1. Clone the Repository

```bash
git clone https://github.com/VijayPonsanapalli/RideNest.git
```

### 2. Navigate to the Project Directory

```bash
cd RideNest/VAARMINDS-main
```

### 3. Install Dependencies

Install the required packages:

```bash
npm install
```

Or using Yarn:

```bash
yarn install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and add your credentials:

```
# MongoDB connection
MONGO_URI=your_mongodb_connection_string

# Google Maps API Key
GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# JWT Secret Key
JWT_SECRET=your_secret_key
```

> 💡 **Note:** Ensure that Directions API, Distance Matrix API, and Geocoding API are enabled in your Google Cloud Console.

### 5. Start the Application

Run the development server:

```bash
npm start
```

Then open your browser and go to **http://localhost:3000**.


## 💡 Usage Guide

Once the app is running, explore RideNest’s main features:

### 🚕 Booking a Group Ride

1. **Sign Up / Log In** to your account.  
2. **Enter Pickup & Destination:** Pin locations directly on the map.  
3. **Select Vehicle Type:** Choose from tempos, minibuses, or vans.  
4. **Review Details:** View ETA, optimized route, fare breakdown, and CO₂ insights.  
5. **Confirm Booking:** Start tracking your ride in real time.

### 👩‍🦰 She Mode (Women-Only Rides)

Activate **She Mode** to:
* Match with verified female drivers.
* Enable enhanced privacy and security.
* Access emergency contact options directly from the ride screen.

### 💸 Cost-Sharing & Eco Insights

* The fare is split automatically between passengers.
* Users see their estimated **CO₂ savings** versus solo car travel.

---

## 🏗️ System Architecture Overview

RideNest follows a **MERN full-stack architecture** with integrated Google Maps APIs.

```
┌────────────────────────────────────────────┐
│                  CLIENT                    │
│        React.js Frontend (SPA)             │
│   • User login, ride booking UI            │
│   • Map visualization & live tracking      │
│   • Interacts with backend via REST APIs   │
└────────────────────────────────────────────┘
                     │
                     ▼
┌────────────────────────────────────────────┐
│                  SERVER                    │
│        Node.js + Express.js Backend         │
│   • Handles API requests & authentication   │
│   • Connects to MongoDB for user/ride data  │
│   • Interfaces with Google Maps APIs        │
│     (Directions, Distance Matrix, Geocoding)│
└────────────────────────────────────────────┘
                     │
                     ▼
┌────────────────────────────────────────────┐
│                 DATABASE                   │
│                MongoDB Atlas               │
│   • Stores user profiles, rides, vehicles  │
│   • Maintains real-time trip & location    │
└────────────────────────────────────────────┘
                     │
                     ▼
┌────────────────────────────────────────────┐
│         GOOGLE MAPS PLATFORM APIs          │
│   • Directions API → route optimization    │
│   • Distance Matrix API → ETA/fare calc    │
│   • Geocoding API → address conversion     │
└────────────────────────────────────────────┘
```

This architecture ensures:
- **Scalable performance** for concurrent ride requests.  
- **Efficient routing** through API-driven traffic-aware paths.  
- **Secure data flow** between frontend, backend, and external APIs.  

---

## 🗺️ Project Roadmap

Upcoming improvements for the RideNest platform:

### **v1.1 – Planned Enhancements**
* **Driver Dashboard:** Manage trips, routes, and earnings.  
* **Enhanced Route Optimization:** Smarter clustering for shared rides.  
* **User Ratings & Reviews:** Transparent feedback system.  

### **Future Goals**
* **Scheduled Rides:** Book rides ahead of time.  
* **Parcel Delivery Module:** Expand for logistics.  
* **Native Mobile Apps:** Android/iOS with GPS and notifications.  
* **Carbon Offset Rewards:** Reward eco-friendly users.  

---

## 🤝 Contribution Guidelines

We welcome contributions from the community!  

### Code Style
* Follow ESLint and Prettier rules for consistency.  
* Write modular, well-documented code.  

### Branch Naming Conventions
* **Features:** `feature/feature-name`  
* **Bug Fixes:** `bugfix/issue-description`  
* **Documentation:** `docs/update-readme`  

### Pull Request Process
1. Fork the repository.  
2. Create a new branch for your feature or fix.  
3. Commit your changes with clear messages.  
4. Push to your fork and open a Pull Request.  
5. Provide screenshots or test results where relevant.  

### Testing Requirements
* Add **unit and integration tests** for new modules.  
* Ensure existing tests and builds pass successfully.  

---

## ⚖️ License Information

This project currently has **no formal open-source license**.  
All rights are reserved by the author.

**Copyright (c) 2025 VijayPonsanapalli. All rights reserved.**

The code and documentation are provided *“as is,”* without warranties of any kind.  
For usage, modification, or redistribution permissions, please contact the author directly.
