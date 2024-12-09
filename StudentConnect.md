## 1. Project Overview 

Find shared spaces, explore student deals, and discover what's around you, all in one place.

---

- **Project Name:** StudentConnect  
- **Developer:** Jaini Shah  
- **Institution:** Loyola Marymount University (LMU)  
- **Program:** Master’s in Computer Science  
- **Course:** Enterprise App and Implementation  
- **Supervisor/Professor:** Ray Toal
- **Date:** 9 December, 2024
- **Version:** 1.0  

---

**StudentConnect** is an innovative web application designed to simplify student life by connecting them through apartment listings and a marketplace for sharing items. The platform fosters collaboration, sustainability, and community engagement, offering students a streamlined way to find housing, share resources, and thrive academically and personally.  

---

**Core Features**  
- **Student Dashboard:** Personalized dashboards for students to manage activities.  
- **Apartment Listings:** Discover and share apartment listings with filters for school, budget, and preferences, and connect with peers for student housing opportunities.  
- **Marketplace:** Virtual space for students to share or sell items like books and electronics, browse listings with advanced filters, and promote sustainable reuse within the community.

---

**Mission and Vision**  
- **Mission:** Empower students by connecting them through apartment listings and a marketplace for sharing items, fostering collaboration and sustainability.  
- **Vision:** A future where students easily find housing, share resources, and build meaningful connections to thrive academically and personally.
---

**Contact Information**  
- **GitHub Repository:** github.com/DevJaini/StudentConnect
- **Email:** jainishah1641@gmail.com
- **LinkedIn:** linkedin.com/in/shah-jaini/

---

## 2. Table of Contents
### 1. [Project Overview](#project-overview)
### 2. [Short Paper: Setting Up StudentConnect from Scratch](#short-paper-setting-up-studentconnect-from-scratch)
### 3. [Project Architecture Overview](#project-architecture-overview)

---

## 3. Short Paper: Setting Up StudentConnect from Scratch

### **1. Introduction**
Setting up a project from scratch involves a series of organized steps to create a well-structured, maintainable, and scalable application. In this paper, we will explore how to build **StudentConnect**, a web application that connects students through apartment listings and a marketplace for sharing items. This guide will provide detailed steps on setting up the project, from environment setup to deployment.

### **2. Define the Project Scope and Requirements**
Before diving into code, it is essential to clearly define the scope and goals of the project. **StudentConnect** aims to:
- Provide a **Student Dashboard** for easy access to features.
- Allow students to **post and browse apartment listings**.
- Facilitate a **Marketplace** for students to share or sell items.

### **3. Choose the Technology Stack**
Selecting the right technology stack is crucial for the success of the project. For **StudentConnect**, the following tools and technologies will be used:
- **Frontend**: React.js for creating an interactive and dynamic user interface.
- **Backend**: Node.js with Express.js for building a scalable backend.
- **Database**: Supabase (PostgreSQL) for storing user data, listings, and marketplace information.
- **Authentication**: JWT (JSON Web Token) for secure user authentication and management.
- **Joi Validation**: Ensures data integrity by validating formats, required fields, and constraints for secure backend processing.
- **Axios**: To handle HTTP requests between the frontend and backend.
- **Deployment**: Netlify for frontend deployment, Heroku for backend deployment.
- **Version Control**: Git and GitHub to track changes and collaborate on the project.

### **4. Set Up the Development Environment**
To begin setting up the project, ensure the following development tools are installed:
- **Node.js** (includes npm) - for running the server and managing dependencies.
- **Git** - for version control.
- **Text Editor/IDE** like **VS Code** for writing code.

**Initialize the Project**

### **5. Frontend Setup (React.js)**
1. Open your terminal and create a new React app using **Create React App**.
   ```bash
   npx create-react-app studentconnect
   cd studentconnect
   ```
2. Install necessary dependencies such as **React Router** for navigation:
   ```bash
   npm install react-router-dom
   ```
3. The frontend will consist of various components like the **Dashboard**, **Apartment Listings**, and **Marketplace**.

1. **Dashboard Component**: Display user-specific information and navigation.
2. **Apartment Listing**: Show apartments, with filters to search by location and price.
3. **Marketplace**: Display items that can be shared or sold, with features to upload photos, descriptions, and set prices.

Example code for **Apartment Listing** component:
```jsx
// frontend/src/components/ApartmentListing.js
import React, { useState, useEffect } from 'react';
import axios from 'axios';

const ApartmentListing = () => {
    const [apartments, setApartments] = useState([]);

    useEffect(() => {
        axios.get('/api/apartments').then(response => {
            setApartments(response.data);
        });
    }, []);

    return (
        <div>
            <h2>Apartment Listings</h2>
            {apartments.map(apartment => (
                <div key={apartment.id}>
                    <h3>{apartment.location}</h3>
                    <p>{apartment.description}</p>
                    <p>${apartment.price}</p>
                </div>
            ))}
        </div>
    );
};

export default ApartmentListing;
```

### **6. Backend Setup (Node.js and Express)**
1. Create a new directory for your backend and initialize it.
   ```bash
   mkdir backend
   cd backend
   npm init -y
   npm install express
   ```

2. Set up a basic Express server:
   ```javascript
   // backend/server.js
   const express = require('express');
   const app = express();
   const PORT = process.env.PORT || 5000;

   app.get('/', (req, res) => {
       res.send('Welcome to StudentConnect API');
   });

   app.listen(PORT, () => {
       console.log(`Server is running on port ${PORT}`);
   });
   ```

### **7. Project Structure**
A well-organized folder structure is key to a clean and maintainable project. Below is a structure for **StudentConnect**:

```
/studentconnect
    /frontend
        /src
            /components
                /Dashboard
                /ApartmentListing
                /Marketplace
            /assets
            /utils
            App.js
        /public
            index.html
    /backend
        /controllers
            apartmentController.js
            marketplaceController.js
        /routes
            apartmentRoutes.js
            marketplaceRoutes.js
        server.js
    /shared
        /utils
            authMiddleware.js
```

### **8. Database Setup**
**Supabase** will be used for both database and authentication services. 

1. Create an account on [Supabase](https://supabase.io/) and create a new project.
2. Create necessary tables for **apartment listings** and **marketplace** in the Supabase dashboard.
3. Install Dependencies:
   ```javascript
   npm install --save-dev jest supertest pg
   ```
4. Set up the database connection in the backend:
   ```javascript
   // backend/database.js
   const { createClient } = require('@supabase/supabase-js');
   const supabase = createClient('SUPABASE_URL', 'SUPABASE_API_KEY');
   
   module.exports = supabase;
   ```

### **9. User Authentication**
Set up user authentication using **JWT (JSON Web Token)** to securely manage user sign-up, login, and profile management.

1. **JWT Authentication**: Use JWT to authenticate users by issuing a token upon login or registration and verifying it on each request.
   
   Example of **User Registration** and **Login** using JWT:

   ```javascript
   // backend/authController.js
   const jwt = require('jsonwebtoken');
   const bcrypt = require('bcrypt');
   const User = require('../models/userModel'); // Assuming user model is defined

   // Secret key for JWT (should be stored in environment variables)
   const JWT_SECRET = 'your_secret_key';

   // Register User
   const registerUser = async (req, res) => {
       const { email, password } = req.body;

       // Check if user exists
       const existingUser = await User.findOne({ email });
       if (existingUser) return res.status(400).json({ error: 'User already exists' });

       // Hash the password
       const hashedPassword = await bcrypt.hash(password, 10);

       // Save new user to database
       const newUser = new User({ email, password: hashedPassword });
       await newUser.save();

       res.status(201).json({ message: 'User registered successfully' });
   };

   // Login User
   const loginUser = async (req, res) => {
       const { email, password } = req.body;

       // Check if user exists
       const user = await User.findOne({ email });
       if (!user) return res.status(400).json({ error: 'User not found' });

       // Compare passwords
       

Here's an example of how you can set up **Testing** and **Deployment** for your **StudentConnect** project.

### **10. Input Validation Using Joi**

**Joi** is used in the backend to validate incoming requests, ensuring the data structure and types are correct. Below is an example of validating a **new listing** request.

**Code Example: JOI Validation for Apartment Listings**

```javascript
const express = require('express');
const Joi = require('joi');
const router = express.Router();

// Joi Schema for Validation
const listingSchema = Joi.object({
  title: Joi.string().min(3).max(100).required(),
  location: Joi.string().min(3).max(100).required(),
  price: Joi.number().min(0).required(),
  description: Joi.string().min(10).max(500).required(),
});

// Endpoint for Creating a New Listing
router.post('/api/listings', async (req, res) => {
  // Validate the request body
  const { error } = listingSchema.validate(req.body);

  if (error) {
    return res.status(400).json({ message: error.details[0].message });
  }

  try {
    // Assuming we have a Supabase function to handle the insertion
    const { data, error: dbError } = await supabase
      .from('listings')
      .insert(req.body);

    if (dbError) {
      return res.status(500).json({ message: 'Database Error', error: dbError });
    }

    res.status(201).json({ message: 'Listing created successfully', data });
  } catch (err) {
    res.status(500).json({ message: 'Server Error', error: err.message });
  }
});

module.exports = router;
```

---

**How JOI Validation Works**
1. **Define the Schema**: Use Joi to define a schema that matches the structure of the data you expect. For instance, the `title` field is required and must be a string with a length between 3 and 100 characters.
2. **Validate Incoming Data**: Pass the request body through the schema using `schema.validate(req.body)`.
3. **Handle Errors**: If validation fails, the `error` object contains details about what went wrong, which can be returned as a response.

### **11. Axios Integration in React**

Axios is a promise-based HTTP client that simplifies communication between the frontend and backend. It helps send requests (e.g., GET, POST, PUT, DELETE) to the backend and process the responses efficiently.

1. Set Up Axios Instance for Reusable Requests

```javascript
import axios from 'axios';

// Create an Axios instance
const api = axios.create({
  baseURL: 'https://your-backend-url.com/api',
  timeout: 5000, // 5 seconds timeout
});

// Add an interceptor to include JWT in headers
api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('token'); // Assuming token is stored in localStorage
    if (token) {
      config.headers['Authorization'] = `Bearer ${token}`;
    }
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

export default api;
```

### **12. Testing the Application**

Backend Testing with Jest and Supertest

First, install necessary dependencies for testing:
```bash
npm install --save-dev jest supertest
```

In your `package.json`, add the test script:
```json
"scripts": {
  "test": "jest"
}
```

Example of Backend Testing for API Endpoints (using Jest and Supertest):

```javascript
// tests/listing.test.js
const request = require('supertest');
const app = require('../app'); // Your Express app
const { createClient } = require('@supabase/supabase-js');

// Set up the Supabase client
const supabase = createClient('your-supabase-url', 'your-supabase-anon-key');

// Clear Supabase database before tests (optional)
beforeAll(async () => {
  // Clear listings table if needed
  await supabase.from('listings').delete();
});

// Clean up Supabase database after tests (optional)
afterAll(async () => {
  await supabase.from('listings').delete();
});

// Test for creating a listing (POST request)
describe('POST /api/listings', () => {
  it('should create a new listing and return a success message', async () => {
    const newListing = {
      title: 'Apartment for Rent',
      location: 'Los Angeles',
      price: 1200,
      description: 'A great place to live!',
    };

    // Make the POST request to create a listing
    const response = await request(app).post('/api/listings').send(newListing);

    expect(response.status).toBe(201);
    expect(response.body.message).toBe('Listing created successfully');

    // Verify that the listing was added to the database
    const { data, error } = await supabase
      .from('listings')
      .select()
      .eq('title', 'Apartment for Rent');

    expect(error).toBeNull();
    expect(data.length).toBeGreaterThan(0); // Ensure the listing exists in the database
  });
});
```

Frontend Testing with React Testing Library

Install the necessary testing libraries:
```bash
npm install --save-dev @testing-library/react @testing-library/jest-dom
```

Example of Frontend Testing for React Component:

```javascript
// src/components/Listing.test.js
import { render, screen, fireEvent } from '@testing-library/react';
import Listing from './Listing'; // Your Listing component

describe('Listing Component', () => {
  it('should display the listing title and description', () => {
    const mockListing = {
      title: 'Apartment for Rent',
      location: 'Los Angeles',
      price: 1200,
      description: 'A great place to live!',
    };

    render(<Listing listing={mockListing} />);
    
    expect(screen.getByText('Apartment for Rent')).toBeInTheDocument();
    expect(screen.getByText('A great place to live!')).toBeInTheDocument();
  });

  it('should trigger a button click event', () => {
    render(<Listing />);
    const button = screen.getByText('Show Details');
    fireEvent.click(button);
    expect(screen.getByText('Details shown')).toBeInTheDocument();
  });
});
```

### **13. Deployment**

Frontend Deployment to Netlify or Vercel

1. **Vercel**:
   - Push your code to GitHub (if you haven't already).
   - Go to [Vercel](https://vercel.com/) and create a new project.
   - Link your GitHub repository.
   - Vercel will automatically detect your React app and deploy it.

2. **Netlify**:
   - Push your code to GitHub (if you haven't already).
   - Go to [Netlify](https://www.netlify.com/) and create a new site from Git.
   - Link your GitHub repository.
   - Set the build command as `npm run build` and the publish directory as `build`.
   - Click "Deploy" to start the deployment process.

Backend Deployment to Heroku or Render

1. **Heroku**:
   - Install the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli).
   - In your project root, run:
     ```bash
     heroku create your-app-name
     git push heroku master
     ```
   - Set environment variables (e.g., database credentials) in the Heroku dashboard or using the CLI:
     ```bash
     heroku config:set DATABASE_URL=your-database-url
     ```
   - Visit your Heroku app URL to see your backend in action.

2. **Render**:
   - Push your code to GitHub (if you haven't already).
   - Go to [Render](https://render.com/) and create a new web service.
   - Link your GitHub repository and choose the appropriate settings (Node.js environment).
   - Render will automatically deploy your app from GitHub.

---

Example of Deployment Script for Heroku:
If you want to automate deployment via `npm` or `yarn`, you can add a script in your `package.json`:

```json
"scripts": {
  "start": "node server.js", // or your entry point
  "deploy": "git push heroku master"
}
```

This makes it easy to deploy to Heroku by simply running:
```bash
npm run deploy
```

---

## 4. Project Architecture Overview

A structure for **StudentConnect**:

```
/studentconnect
    /frontend
        /src
            /api
                apiService.js
            /components
                /SignUp
                /SignIn
                /ForgotPassword
                /ResetPassword
                /Profile
                /Home
                /ApartmentListing
                /Marketplace
                /Chat
            /context
                userContext.js
                chatContext.js
            /supabase
                supabaseClient.js
            App.js
            App.css
        /public
            index.html
        .env
    /backend
        /controllers
            listing.controller.js
            marketplace.controller.js
            user.controller.js
        /database
            supabase.config.js
        /middleware
            jwt.middleware.js
            validate.middleware.js
        /routes
            listing.route.js
            marketplace.route.js
            user.route.js
        /services
            multer.service.js
            otp.service.js
            transporter.service.js
        /validations
            listing.validation.js
            marketplace.validation.js
            user.validation.js
        server.js
        .env
```

Here's how you can structure and write the provided content for a GitHub Wiki page in Markdown format:

---

### **Frontend Structure**

The frontend of **StudentConnect** is built with React.js, focusing on modularity and reusability of components.

**Key Folders and Files**

**`/src/api/apiService.js`**
- Contains reusable API calls.
- Abstracts HTTP requests using Axios, ensuring code remains DRY and maintainable.
- Common Api Request for the API call in frontend.

---

**`/src/components`**
This folder houses the React components categorized by functionality:

**`/SignUp`**
- Handles the user registration process.
- **Files**: `SignUp.jsx`, `SignUp.css`

**`/SignIn`**
- Handles the login process for users.
- **Files**: `SignIn.jsx`, `SignIn.css`

**`/ForgotPassword` & `/ResetPassword`**
- Enables users to recover and reset their passwords.
- **Files**: `ForgotPassword.jsx`, `ForgotPassword.css`, `ResetPassword.jsx`, `ResetPassword.css`

**`/Profile`**
- Displays and updates user profile information.

**`/Home`**
- Serves as the landing page after login.
- Features the dashboard showing apartment and marketplace listings.
- **Files**: `Featured`, `Hero`, `Marketplace`, `Recent`

**`/ApartmentListing`**
- Allows users to view, filter, and create apartment listings.

**`/Marketplace`**
- Enables students to browse and post marketplace items.

**`/Chat`**
- Implements peer-to-peer communication between students.
- **Files**: `Chat`, `ChatHistory`, `ChatMessage`

---

**`/src/context`**
Handles global state management using the React Context API.

- **`userContext.js`**:  
  Stores user-related data (e.g., authentication state).
- **`chatContext.js`**:  
  Manages the chat functionality between users.

---

**`/src/supabase/supabaseClient.js`**
- Sets up the connection to the Supabase database for frontend operations.

---

**`App.js` and `App.css`**
- **`App.js`**: Root of the React app. Handles routing between components using React Router.
- **`App.css`**: Centralized styling for application-wide UI consistency.

---

**`/public/index.html`**
- Main HTML file for rendering the React application.

---

**`.env`**
- Stores frontend-specific environment variables like the API base URL.

---

### **Backend Structure**

The backend of **StudentConnect** is built with Node.js and Express.js. It features a RESTful API to handle business logic, authentication, and database operations.

**Key Folders and Files**

**`/controllers`**
Handles the main logic for each route.

- **`listing.controller.js`**:  
  Manages CRUD operations for apartment listings.

- **`marketplace.controller.js`**:  
  Handles operations for the student marketplace.

- **`user.controller.js`**:  
  Manages user operations like registration, login, and profile updates.

---

**`/database/supabase.config.js`**
- Establishes the connection to the Supabase database.

---

**`/middleware`**
Contains reusable middleware for backend operations.

- **`jwt.middleware.js`**:  
  Verifies JWT tokens for secure API access.
- **`validate.middleware.js`**:  
  Validates incoming requests using schemas (e.g., Joi validation).

---

**`/routes`**
Defines API endpoints and maps them to their respective controllers.

- **`listing.route.js`**:  
  Routes for apartment listing features.
- **`marketplace.route.js`**:  
  Routes for marketplace features.
- **`user.route.js`**:  
  Routes for user operations.

---

**`/services`**
Contains reusable backend services.

- **`multer.service.js`**:  
  Configures file uploads (e.g., images for marketplace items).
- **`otp.service.js`**:  
  Manages the generation and validation of one-time passwords (OTP) for email verification.
- **`transporter.service.js`**:  
  Configures email sending using Nodemailer.

---

**`/validations`**
Contains Joi schemas for validating API request payloads.

- **`listing.validation.js`**, **`marketplace.validation.js`**, **`user.validation.js`**:  
  Validates payloads for apartment listing, marketplace, user operations (e.g., registration, login) operations.

---

**`server.js`**
- Entry point for the backend application.  
- Configures middleware, routes, and error handling.

---

**`.env`**
Stores sensitive backend environment variables like:
- JWT secret.
- Supabase credentials.

---