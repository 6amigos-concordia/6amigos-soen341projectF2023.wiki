## Tasks
User Story/Task Title |Story Points| Assignee
-- | -- | --
Link backend and frontend for the search bar for the properties        |  | Hawa-Afnane Said
Link backend and frontend for the book appointment feature |  | Haifaa Janoudi
Link backend and frontend for the offer feature & broker search bar    |  | Zineb Alaoui Aziz

# Acceptance Tests
# Acceptance Test for User Story 5: Search for Brokers

## User Story Link
- User Story 5 - Search for Brokers

## Task
- Implement a search function on the homepage to find brokers by name.

### AT-1: Successful Broker Search
1. **Given** that I am a homebuyer on the website's homepage,
2. **When** I locate the search tool and enter the full name (last name, first name) of a broker,
3. **And** click on the 'Search' button,
4. **Then** I should see profiles that match the entered criteria.

### AT-2: No Results Found Handling
1. **Given** that I am a homebuyer on the website's homepage,
2. **When** I enter a name in the search tool that does not match any brokers,
3. **And** click on the 'Search' button,
4. **Then** I should see a message indicating that no matching profiles were found.

---

# Acceptance Test for User Story 6: Submitting an Offer to Buy a Property

## User Story Link
- User Story 6 - Submitting an Offer to Buy a Property

## Task
- Create a feature for submitting offers on property listings.

### AT-3: Offer Submission Workflow
1. **Given** that I am a homebuyer viewing a property's details page,
2. **When** I locate and click on the "Submit Offer" button
3. **And** fill out the required offer details,
4. **And** submit the offer,
5. **Then** the broker managing the property should receive my offer.

### AT-4: Validation of Offer Details
1. **Given** that I am on the offer submission form,
2. **When** I submit the form with incomplete or invalid information,
3. **Then** I should be prompted to correct the errors before the offer can be successfully submitted.

---

# Acceptance Test for User Story 7: Offers Management (View, Accept, Reject)

## User Story Link
- User Story 7 - Offers Management

## Task
- Implement a system for brokers to manage offers from homebuyers.

### AT-5: Notification and Management of offers
1. **Given** a homebuyer favourites a property by clicking the heart icon,
2. **When** this action occurs,
3. **Then** the property should be saved,
4. **And** the user should be able to access the property details, make an offer or book an appointment.

### AT-6: Decision Feedback
1. **Given** that I am a broker reviewing an offer,
2. **When** I choose to accept or reject the offer,
3. **Then** the system should update the offer status accordingly,
4. **And** send a notification to the homebuyer about the decision.


## Backlogs
## User stories
**User Story 8: Mortgage Calculator**
  - User Type: Homebuyer
  - Description: Home buyers should be able to calculate their mortgage
  - Acceptance Criteria: 
1. The calculator should be easily accessible from the website's homepage.
2. Users must be able to enter key parameters: Property Price, Down Payment, Interest Rate, and Loan Period.
3. Upon clicking the 'Calculate' button, the calculator should compute the monthly mortgage payment.
4. The results should be displayed clearly and be easy to understand.
  - Acceptance Flow: 
      1. Navigate to the website's homepage. 
      2. Locate the mortgage calculator link on the homepage. 
      3. Press the link to be redirected to the calculator
      4. Enter parameters: Property Price, Down Payment, Interest Rate, Loan Period
      5. Click on the 'Calculate' button. 
      6. Results should be automatically displayed.

**User Story 9: Offer Management (Broker Profile)**
  - User Type: Broker
  - Description: As a Broker, I need a system to efficiently manage, view, and respond to offers on properties I am representing. This will enable me to handle transactions more effectively and maintain clear communication with potential buyers.
- Acceptance Criteria: 
1. Brokers should have access to an 'Offer Management' system within their profile.
2. The system should allow brokers to view all current and past offers made on properties they manage.
3. Brokers should be able to respond to offers (accept, or reject) directly through the system.
4. Brokers should receive real-time notifications in their profiles for any new offers on their properties.
  - Acceptance Flow: 
1. Navigate to and log into the broker profile.
2. Access the 'Offer Management' section within the profile dashboard.
3. View and manage incoming and past offers.
4. Respond to offers and communicate decisions to homebuyers.


## Frontend Developers
### Zineb Alaoui Aziz (UI Lead)

Duration of Task | Date (dd/mm/yy)  | Description of Task
-------------    | -------------    | -------------
  120 minutes    | 15/11/2023       | BrokersList and Broker Profile Linked to back end
  30 minutes     | 15/11/2023       | BrokersList and Broker Profile Linked to back end
  30 minutes     | 16/11/2023       | Connected PropertyListing to backend getAllProperties
  30 minutes     | 25/11/2023       | Add broker buttons
  100 minutes    | 26/11/2023       | Updated Wiki and Meeting minutes


### Hawa-Afnane Said
Duration of Task | Date (dd/mm/yy)  | Description of Task
-------------    | -------------    | -------------
  120 minutes    | 24/11/2023       | Switch up the design of the search bar to match the backend
  240 minutes    | 25/11/2023       | Coding the code to link the frontend and backend of the search bar (Still not done cause the backend is not done)

### Haifaa Janoudi
Duration of Task | Date (dd/mm/yy)  | Description of Task
-------------    | -------------    | -------------
  240 minutes    | 25/11/2023       | Merging fronted with backend for sending an email for appointments booked
  
## Backend Developers
### Jainam Shah
### Khanh Huy Nguyen
User Story/Task Title | Points/Time | Associated Tasks/Task Description | Priority | Risk | Explanation | Status (Not-started, In-progress, Completed) | Time spent so far
-- | -- | -- | -- | -- | -- | -- | --
Wrote user story and tasks breakdown for sprint 4 | 30 minutes | -- | -- | -- | -- | Completed | 30 minutes
Search Broker with ID | 5 | Get Broker profile using id | High | Medium | Core features | Completed | 3h
Search Property with ID | 5 | Get Property listing using id | High | Medium | Core features | Completed | 3h
Integrate Appointment submission with backend | 5 | Connect frontend component with backend endpoint | High | Medium | Core features | Completed | 4h
Code Review for `addBroker` folder | 30 minutes | -- | -- | -- | -- | Completed | 30 minutes
Search Property with address | 5 | Get Property listing using user inputs | High | Medium | Core features | Completed | 2.5h
### Kaothar Reda
User Story/Task Title | Points/Time | Associated Tasks/Task Description | Priority | Risk | Explanation | Status (Not-started, In-progress, Completed) | Time spent so far
-- | -- | -- | -- | -- | -- | -- | --
Implement Sign in | 5 |  | High | Low| Implement sign-in that autenticath, for buyer or Listing broker renter or admin | Completed | 4h
Implement Sign up | 5 |  | High | Low| Implement sign-up depending on the user type, that register their information | Completed | 3h

