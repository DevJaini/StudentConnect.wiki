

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