## **Project Overview**  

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
- **Marketplace:** A virtual space for students to share or sell items like books and electronics, browse listings with advanced filters, and promote sustainable reuse within the community.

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

## Table of Contents
1. [Project Overview](#project-overview)
2. [Short Paper]


To write the detailed guide for **StudentConnect** in a GitHub Wiki, you will need to structure the pages using **Markdown** syntax. GitHub Wiki allows you to create and organize documentation for your project in a structured, readable format. Here’s how to break down and write your **Short Paper** for the project setup into the Wiki.

### Steps to Create the Wiki Page in GitHub:

1. **Navigate to the Wiki:**
   - Go to your **GitHub repository** for **StudentConnect**.
   - On the main repository page, click on the **Wiki** tab (next to Issues, Pull Requests, etc.).

2. **Create a New Wiki Page:**
   - Once in the Wiki section, click **Create the first page** or **New Page** if a page already exists.
   - Name the page something like **"Setting Up StudentConnect from Scratch"**.

3. **Write Your Content Using Markdown:**
   GitHub Wiki uses **Markdown** language to format text. You can add headings, subheadings, bullet points, images, links, and code snippets easily. Here’s how you can translate your short paper into a well-organized Wiki page.

---

### **Wiki Page Template: "Setting Up StudentConnect from Scratch"**

```markdown
# Short Paper: Setting Up StudentConnect from Scratch

## 1. Introduction
Setting up a project from scratch involves a series of organized steps to create a well-structured, maintainable, and scalable application. In this paper, we will explore how to build **StudentConnect**, a web application that connects students through apartment listings and a marketplace for sharing items. This guide will provide detailed steps on setting up the project, from environment setup to deployment.

## 2. Define the Project Scope and Requirements
Before diving into code, it is essential to clearly define the scope and goals of the project. **StudentConnect** aims to:
- Provide a **Student Dashboard** for easy access to features.
- Allow students to **post and browse apartment listings**.
- Facilitate a **Marketplace** for students to share or sell items.
- Foster community engagement and sustainability through resource sharing.

## 3. Choose the Technology Stack
Selecting the right technology stack is crucial for the success of the project. For **StudentConnect**, the following tools and technologies will be used:
- **Frontend**: React.js for creating an interactive and dynamic user interface.
- **Backend**: Node.js with Express.js for building a scalable backend.
- **Database**: Supabase (PostgreSQL) for storing user data, listings, and marketplace information.
- **Authentication**: Supabase Authentication for secure user management.
- **Deployment**: Netlify for frontend deployment, Heroku for backend deployment.
- **Version Control**: Git and GitHub to track changes and collaborate on the project.

## 4. Set Up the Development Environment
To begin setting up the project, ensure the following development tools are installed:
- **Node.js** (includes npm) - for running the server and managing dependencies.
- **Git** - for version control.
- **Text Editor/IDE** like **VS Code** for writing code.

## 5. Initialize the Project

### Frontend Setup (React.js)
1. Open your terminal and create a new React app using **Create React App**.
   ```bash
   npx create-react-app studentconnect
   cd studentconnect
   ```
2. Install necessary dependencies such as **React Router** for navigation:
   ```bash
   npm install react-router-dom
   ```

### Backend Setup (Node.js and Express)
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

## 6. Project Structure
A well-organized folder structure is key to a clean and maintainable project. Below is a suggested structure for **StudentConnect**:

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
        /models
            apartmentModel.js
            marketplaceModel.js
        /routes
            apartmentRoutes.js
            marketplaceRoutes.js
        server.js
    /shared
        /utils
            authMiddleware.js
```

## 7. Database Setup
**Supabase** will be used for both database and authentication services. 

1. Create an account on [Supabase](https://supabase.io/) and create a new project.
2. Create necessary tables for **apartment listings** and **marketplace** in the Supabase dashboard.

3. Set up the database connection in the backend:
   ```javascript
   // backend/database.js
   const { createClient } = require('@supabase/supabase-js');
   const supabase = createClient('SUPABASE_URL', 'SUPABASE_API_KEY');
   
   module.exports = supabase;
   ```

## 8. User Authentication
Set up user authentication using **Supabase Authentication** to allow users to sign up, log in, and manage their profiles.

1. Use **Supabase Auth** to enable user login and registration:
   ```javascript
   // backend/authController.js
   const supabase = require('./database');

   const registerUser = async (req, res) => {
       const { email, password } = req.body;
       const { user, error } = await supabase.auth.signUp({
           email,
           password,
       });

       if (error) return res.status(400).json(error);
       res.status(200).json(user);
   };
   ```

## 9. Frontend Development
The frontend will consist of various components like the **Dashboard**, **Apartment Listings**, and **Marketplace**.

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

## 10. Testing the Application
Testing is crucial to ensure everything works as expected. Use **Jest** or **Mocha** for backend testing and **React Testing Library** for frontend testing.

- **Backend Testing**: Write tests for API endpoints (e.g., POST requests for creating listings).
- **Frontend Testing**: Write tests for React components and user interactions.

## 11. Deployment
Once the project is ready, deploy both frontend and backend:
- **Frontend**: Deploy the React app to **Netlify** or **Vercel**.
- **Backend**: Deploy the Express server to **Heroku** or **Render**.

## 12. Conclusion
Setting up a project from scratch involves careful planning, selecting the right technologies, and structuring the project for scalability and maintainability. **StudentConnect** provides a useful platform for students to connect, share resources, and foster community engagement, and following these steps will help you successfully set up and deploy the application.

```

### **Final Steps**:
- Save the page in the Wiki.
- Organize your Wiki pages by adding links to other sections (e.g., **Database Setup**, **Authentication**, etc.) within the **Table of Contents**.
- Use **Markdown** syntax for bold, italics, headings, and code blocks to keep everything clean and readable.

Once this is done, you'll have a structured and easy-to-navigate Wiki page for your project!


