# RateHub
RATEHUB

RateHub is a Full Stack Store Rating Management System developed using React, Node.js, Express.js and Supabase PostgreSQL.

The system allows administrators to manage users and stores, users to browse stores and submit ratings, and store owners to view ratings and performance of their assigned stores.

------------------------------------------------------------

TECHNOLOGY STACK

Frontend
- React JS
- Vite
- Bootstrap
- React Router DOM

Backend
- Node JS
- Express JS
- JWT Authentication
- Bcrypt Password Hashing

Database
- Supabase PostgreSQL

------------------------------------------------------------

SYSTEM ROLES

1. Admin
2. User
3. Owner

------------------------------------------------------------

ADMIN FEATURES

- Login
- Manage Users
- Add Users
- Edit Users
- Delete Users
- Search Users
- Filter Users by Role

- Manage Stores
- Add Stores
- Edit Stores
- Delete Stores
- Search Stores
- Sort Stores

- View Dashboard Analytics
- Total Users
- Total Stores
- Total Ratings
- Highest Rated Store
- Lowest Rated Store
- Rating Distribution

------------------------------------------------------------

USER FEATURES

- Register
- Login
- Browse Stores
- Search Stores
- View Store Details
- Give Rating
- Update Rating
- View Personal Ratings

------------------------------------------------------------

OWNER FEATURES

- Login
- View Assigned Store
- View Store Ratings
- View Average Rating
- View Total Ratings

------------------------------------------------------------

DATABASE TABLES

users

- id
- name
- email
- password
- address
- role

stores

- id
- name
- email
- address
- owner_id

ratings

- id
- user_id
- store_id
- rating
- created_at

------------------------------------------------------------

PROJECT STRUCTURE

Backend

backend/

config/
- supabase.js

controllers/
- authController.js
- userController.js
- storeController.js
- ratingController.js
- ownerController.js
- adminController.js

middleware/
- authMiddleware.js
- roleMiddleware.js

routes/
- authRoutes.js
- userRoutes.js
- storeRoutes.js
- ratingRoutes.js
- ownerRoutes.js
- adminRoutes.js

server.js
package.json
.env

------------------------------------------------------------

Frontend

frontend/

src/

components/
- UserForm.jsx
- UserCard.jsx
- StoreForm.jsx
- StoreCard.jsx
- RatingForm.jsx

pages/
- Login.jsx
- Register.jsx
- Dashboard.jsx
- Users.jsx
- Stores.jsx
- BrowseStores.jsx
- MyRatings.jsx
- OwnerStore.jsx
- OwnerRatings.jsx
- AdminDashboard.jsx

services/
- api.js

App.jsx
main.jsx

------------------------------------------------------------

AUTHENTICATION

- JWT Token Based Authentication
- Protected Routes
- Role Based Access Control
- Password Hashing Using Bcrypt

------------------------------------------------------------

PROJECT FLOW

User Registration

↓

User Login

↓

Role Verification

↓

Admin Creates Users and Stores

↓

Users Browse Stores

↓

Users Submit Ratings

↓

Store Ratings Are Stored

↓

Owners Monitor Ratings

↓

Admin Monitors System Analytics

------------------------------------------------------------

RUN PROJECT

BACKEND

cd backend

npm install

npm run dev

Backend URL

http://localhost:5000

------------------------------------------------------------

FRONTEND

cd frontend

npm install

npm run dev

Frontend URL

http://localhost:5173

------------------------------------------------------------

PROJECT OBJECTIVE

The purpose of RateHub is to provide a centralized platform where users can rate stores, owners can monitor customer feedback, and administrators can manage and analyze the overall system.

The project demonstrates Full Stack Development concepts including Authentication, Authorization, CRUD Operations, API Development, Database Integration, Role Management and Analytics Dashboard.

------------------------------------------------------------

PROJECT STATUS

RateHub Project Successfully Completed.
