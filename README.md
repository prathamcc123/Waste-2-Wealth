# ♻️ Waste2Wealth – AI-Powered Smart Waste Management Platform

A full-stack smart waste management platform that connects **Households, Administrators, and Farmers** to create a sustainable ecosystem for organic waste collection, compost production, and distribution.

The project combines **REST APIs, role-based authentication, AI-powered waste classification, geolocation services, and reward management** into a complete end-to-end web application.

---

# 🚀 Overview

Improper disposal of organic waste leads to environmental pollution and loss of valuable resources. Waste2Wealth addresses this problem by providing a digital platform where households can request organic waste pickups, administrators can manage the collection process, and farmers can purchase compost produced from the collected waste.

The platform encourages responsible waste disposal by rewarding household users with redeemable reward points while making affordable compost available to farmers.

---

# ✨ Highlights

- ♻️ Smart organic waste management platform
- 👨‍👩‍👧 Multi-role system (Household, Admin, Farmer)
- 🔐 JWT Authentication & Role-Based Authorization
- 🔒 Secure password hashing using bcrypt
- 🤖 AI-powered waste classification using TensorFlow.js + MobileNet
- 📍 OpenStreetMap integration for location services
- 🎁 Reward points system
- 🚛 Waste pickup request management
- 🌱 Compost inventory management
- 🛒 Compost ordering system
- ⚡ RESTful API architecture

---

# 🏗️ Project Architecture

```text
                Browser
                    │
                    ▼
         HTML / CSS / JavaScript
                    │
             REST API Requests
                    │
                    ▼
             Express.js Server
                    │
      ┌─────────────┴─────────────┐
      │                           │
      ▼                           ▼
   Routes                  JWT Middleware
                                │
                                ▼
                        Role Authorization
                                │
                                ▼
                          Controllers
                                │
                                ▼
                         Mongoose Models
                                │
                                ▼
                            MongoDB
```

---

# 🔄 System Workflow

```text
Household User
        │
        ▼
Register / Login
        │
        ▼
Upload Waste Image
        │
        ▼
TensorFlow.js + MobileNet
        │
        ▼
Compostable / Non-Compostable
        │
        ▼
Submit Pickup Request
        │
        ▼
Admin Reviews Request
        │
        ▼
Pickup Approved
        │
        ▼
Waste Collected
        │
        ▼
Reward Points Added
        │
        ▼
Organic Waste Converted into Compost
        │
        ▼
Inventory Updated
        │
        ▼
Farmer Places Compost Order
        │
        ▼
Admin Processes Order
```

---

# 🤖 AI Waste Classification Pipeline

```text
User Uploads Image
        │
        ▼
Load MobileNet Model
        │
        ▼
Image Classification
        │
        ▼
Top-5 Predictions
        │
        ▼
Keyword Matching
        │
        ▼
Compostable /
Non-Compostable
        │
        ▼
Display Prediction
```

---

# 🔐 Authentication Flow

```text
User Login
        │
        ▼
Verify Email
        │
        ▼
Compare Password (bcrypt)
        │
        ▼
Generate JWT
        │
        ▼
Return Token
        │
        ▼
Frontend Stores Token
        │
        ▼
Protected API Request
        │
        ▼
JWT Middleware Verification
        │
        ▼
Role Authorization
```

---

# 👥 User Roles

## 🏠 Household

- Register/Login
- Upload waste image
- Request waste pickup
- Track pickup status
- Earn reward points
- Redeem rewards

---

## 👨‍💼 Administrator

- Manage users
- Review pickup requests
- Approve or reject pickups
- Manage compost inventory
- Manage reward system
- Process farmer orders

---

## 🌾 Farmer

- Browse compost inventory
- Purchase compost
- Track orders

---

# 📊 Features

### Household Module

- User Registration & Login
- AI Waste Classification
- Pickup Request Submission
- Reward Management

### Admin Module

- Dashboard
- Pickup Management
- Inventory Management
- User Management
- Reward Management

### Farmer Module

- Compost Marketplace
- Order Placement
- Order Tracking

---
## 🌐 Live Demo

| Service | Link |
|---------|------|
| 🚀 Live Application | https://waste2wealth-8rio.onrender.com/ |

> **Note:** Hosted on Render's free tier. The first request may take 30–60 seconds while the server starts.
---

# 🛠️ Tech Stack

## Backend

- Node.js
- Express.js

## Database

- MongoDB
- Mongoose

## Authentication

- JWT
- bcrypt

## AI

- TensorFlow.js
- MobileNet

## Maps

- OpenStreetMap

## Frontend

- HTML
- CSS
- JavaScript

## Development Tools

- Git
- GitHub
- VS Code

---

# 📂 Project Structure

```text
backend/
│
├── config/
├── middleware/
├── models/
├── routes/
├── scripts/
├── server.js
├── package.json
└── .env

frontend/
│
├── html/
├── css/
├── js/
└── assets/
```
---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/Prathamesh185/waste2wealth.git
cd waste2wealth

# Install dependencies
cd backend && npm install
cd ../frontend && npm install

# Configure backend/.env
# MONGODB_URI=
# JWT_SECRET=
# GEMINI_API_KEY=

# Start the application
npm start
```
---

# 🌟 Key Contributions

- Developed secure backend using Express.js and MongoDB.
- Implemented JWT authentication with role-based access control.
- Designed REST APIs for user management, pickup requests, rewards, inventory, and compost orders.
- Integrated TensorFlow.js with MobileNet for AI-based waste classification.
- Added OpenStreetMap integration for location-based services.
- Built a complete reward points and compost ordering workflow.

---

# 🚜 Real-World Applications

The platform can be adopted by:

- Municipal Corporations
- Smart City Projects
- Village Panchayats
- Waste Management Companies
- Compost Production Centers
- NGOs
- Organic Farming Cooperatives
- Sustainable Agriculture Initiatives

---

# 🚀 Future Improvements

- Replace keyword matching with a custom YOLO-based waste detection model.
- Real-time pickup tracking using GPS.
- Push notifications for pickup status.
- Online payment gateway integration.
- Mobile application.
- Cloud deployment using AWS.
- Analytics dashboard for waste collection trends.

---

# 📄 License

This project was developed for academic learning and demonstration purposes.

---
