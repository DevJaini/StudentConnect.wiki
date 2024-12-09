## **Use Cases**
Use cases describe how the system interacts with users to achieve a particular goal. Below are the primary use cases for **StudentConnect**:

1. **User Registration and Login**
   - **Use Case**: A new user registers on the platform, providing necessary details like name, email, and password. The user then logs in to access the platform’s features.
   - **Actors**: Students
   - **Precondition**: The user must have a valid .edu email address.
   - **Postcondition**: The user gains access to the platform’s dashboard.
   - **Flow**:
     1. The user fills in the registration form with their details.
     2. The system validates the email address to ensure it ends with .edu, confirming the user is a student.
     3. The system validates the data and creates a new user profile.
     4. The user is redirected to the login page.
     5. The user enters their login credentials.
     6. The system authenticates the user and grants access to the dashboard.

2. **Browse and Search Listings**
   - **Use Case**: A user browses the apartment listings available on the platform, with options to filter based on location, budget, and preferences.
   - **Actors**: Students
   - **Precondition**: The user must be logged into the system.
   - **Postcondition**: The user finds relevant apartment listings that meet their criteria.
   - **Flow**:
     1. The user accesses the "Apartment Listings" section.
     2. The user selects various filters (e.g., school, location, price range).
     3. The system displays listings based on the user's filters.
     4. The user clicks on a listing for more details.

3. **Create a Listing**
   - **Use Case**: A user submits a new apartment listing to be shared with the student community.
   - **Actors**: Students
   - **Precondition**: The user must be logged in and have the authority to create listings.
   - **Postcondition**: The new listing is saved in the system and becomes available for other users to browse.
   - **Flow**:
     1. The user clicks the "Create Listing" button.
     2. The user enters details about the listing (e.g., school, price, location, description).
     3. The system validates the input and saves the new listing in the database.
     4. The user is notified of the successful submission.

4. **Marketplace Post and Browse**
   - **Use Case**: A student posts an item for sale or shares an item in the marketplace and browses other items posted by peers.
   - **Actors**: Students
   - **Precondition**: The user must be logged in.
   - **Postcondition**: The item appears in the marketplace for others to view.
   - **Flow**:
     1. The user selects the "Marketplace" section.
     2. The user clicks on the "Post Item" button and enters the item details.
     3. The system validates and saves the item to the marketplace.
     4. The user can browse the marketplace and interact with items listed by others.

5. **Profile Management**
   - **Use Case**: A user can view and update their personal profile, including their name, contact details, and profile picture.
   - **Actors**: Students
   - **Precondition**: The user must be logged in.
   - **Postcondition**: The profile is updated successfully.
   - **Flow**:
     1. The user navigates to their profile page.
     2. The user updates their profile information (e.g., email, password, profile photo).
     3. The system validates and saves the updated information.
     4. The user is notified of the successful update.

---

## **User Stories**
User stories describe the functionality from the user's perspective and provide a simplified view of how features are used.

1. **As a student**, I want to register for an account so that I can access the platform and start browsing listings.
   - **Acceptance Criteria**:
     - The registration form must capture the user's name, email, and password.
     - Upon successful registration, the user should receive a confirmation email.

2. **As a student**, I want to log in using my credentials so that I can access my dashboard and listings.
   - **Acceptance Criteria**:
     - The system must authenticate the user with their email and password.
     - After successful login, the user is redirected to their dashboard.

3. **As a student**, I want to create an apartment listing so that other students can view and contact me.
   - **Acceptance Criteria**:
     - The user can input details such as location, price, and description.
     - The listing should be visible to other users in the apartment listings section.

4. **As a student**, I want to browse apartment listings and filter by location and budget so that I can find housing that suits my needs.
   - **Acceptance Criteria**:
     - The system must display apartment listings based on selected filters.
     - Users should be able to view the details of each listing.

5. **As a student**, I want to post an item in the marketplace so that I can sell or share items with my peers.
   - **Acceptance Criteria**:
     - The user can provide details such as item name, description, and price.
     - The item will be added to the marketplace where other students can view it.

6. **As a student**, I want to update my profile so that my personal information is always up-to-date.
   - **Acceptance Criteria**:
     - The user can change their profile information, including email, password, and photo.
     - Changes should be saved to the database and reflected in the user's profile.
