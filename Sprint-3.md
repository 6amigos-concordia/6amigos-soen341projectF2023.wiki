## Tasks
### User Story 5:

* Frontend:
  1. Search Bar Implementation: Develop a user-friendly search bar on the main page or a dedicated search page.
  2. Broker Profile Results Page: Design a results page to display the profiles of brokers matching the search criteria. 
  3. Each broker's profile should be presented with essential information and a clickable link for detailed view.
  4. Ensure the search functionality and results display are responsive across various devices.
* Backend:
  1. Implement API endpoint that accepts broker's unique id. The API should return broker's profile.

### User Story 6:
* Frontend:
  1. Submit Offer' Button Design
  2. Broker Submission Form: Develop an interactive form that opens upon clicking the 'Submit Offer' button. Form fields should include: Offered price, personal messages or notes. Implement real-time validation for the form inputs.

* Backend:
  1. Implement API endpoint that accepts `offer` and save it in the database. Offer should be linked to a property and a broker profile.
  2. Notify the broker who is responsible for the property about the offer.
### User Story 7:

* Frontend:
  1. Favorite' Button Implementation: Add a 'favorite' button with a heart icon on each property listing.
  2. Broker Offer Management Interface: Create a specialized interface for brokers to view and manage offers received. Implement Accept/Reject options for each offer and ensure these actions are easily performed.

* Backend:
  1. Property details should now contain offers that are linked to the property.
  2. Implement endpoint to handle broker decision on the property (accept/reject)
### User Story 4:
User Story/Task Title | Points/Time| Status (Not-started, In-progress, Completed)| Assignee
-- | -- | -- | --
Managing Brokers | | |
Create a New Broker Profile | 5 |  | Khanh Huy Nguyen
View Broker Information | 5 |  | Khanh Huy Nguyen
Update Broker Details | 5 |  | Khanh Huy Nguyen
Delete a Broker | 3 |  | Khanh Huy Nguyen
## Backlogs
User Story/Task Title | Points/Time| Status (Not-started, In-progress, Completed)| Assignee
-- | -- | -- | --
User Story 2: Booking Functionality |   |   |   | 
Implement appointments' cancel | 3 | Completed | Kaothar Reda
Find out how to send email reminders to users | 6 | Completed | Kaothar Reda
User Story 1: Search Functionality |   |   |   |  
Implement search POST API | 5 | PR submitted | Jainam Shah

## User stories
**User Story 5: Search for brokers**
  - User Type: Homebuyer
  - Description: Home buyers should be able to search for the brokers based on the first and last name.
  - Acceptance Criteria: typing broker's last name and first name shall let the user see broker's profile.
  - Acceptance Flow: 
      1. Navigate to the website's homepage. 
      2. Locate the search tool on the homepage. 
      3. Enter broker's name (last name, first name)
      4. Click on the 'Search' button. 
      5. View profiles that match the entered criteria.

**User Story 6: Submitting an offer to buy a property**
- User Type: Homebuyer 
- Description: As a Homebuyer, I want to seamlessly submit offers on properties of interest. This functionality will allow me to express my interest towards a property that I would like to buy.
-Acceptance Criteria: When viewing a property, there should be a clear option to submit an offer. Once an offer is submitted, the broker managing the property should receive a real-time notification of my proposal. 
-Acceptance Flow:
   1. Navigate to the property details page.
   2. Locate and click on the "Submit Offer" button.
   3. Fill out the required offer details such as offered price and any personal messages or attachments.
   4. Submit the offer. The broker receives an instant notification regarding the new offer.

**User Story 7: Offers management (view, accept, reject)**
  - User Type: Broker
  - Description: As a Broker, I want to efficiently manage offers submitted by potential buyers or tenants. This functionality will enable me to 
    review, accept, or reject offers, ensuring a seamless transaction process.
  - Acceptance Criteria: When a homebuyer favorites a property by clicking on the heart icon, the broker should receive a real-time notification. The 
    broker can then access the property details, review the offer, and choose to either accept or reject it, ensuring a prompt response to the 
    homebuyer's interest.
  - Acceptance Flow:
     1. Navigate to the website's homepage.
     2. The homebuyer favorites a property by clicking on the heart icon.
     3. The broker receives an instant notification indicating the homebuyer's interest.
     4. The broker accesses the property details and reviews the offer.
     5. The broker can choose to accept or reject the offer, initiating the transaction process accordingly.
## Frontend Developers
### Zineb Alaoui Aziz (UI Lead)

Duration of Task | Date (dd/mm/yy)  | Description of Task
-------------    | -------------    | -------------
  200 minutes    | 01/11/2023       | The page displays property brokers in a grid layout, featuring a navigation bar and a search bar at the top. Each broker listing includes a photo, name, number of listings, and a brief bio.
  300 minutes    | 02/11/2023       | I coded a React component to represent a broker's profile.This component display a broker's profile, including personal details, contact information, general information, and properties associated with the broker. 
 130 minutes     | 7/11/2023       | I created a full-page 'Submit Offer' form with state management, form-handling, and conditional rendering, similar to 'Request a Visit'. I then set up unit tests with Jest and React Testing Library, resolving issues related to Jest configuration and setting the test environment to jsdom.
240 minutes     | 10/11/2023       | Fixing Parcel,Pull Request Failing and Linking backend to Frontend for Listing prop
 40 minutes     | 10/11/2023       | Update Wiki and Meeting minutes



### Hawa-Afnane Said

Duration of Task | Date (dd/mm/yy)  | Description of Task
-------------    | -------------    | -------------
  120 minutes    | 08/11/2023       | Design the property offer page on Figma
  300 minutes    | 08/11/2023       | Code from scratch the property offer page 
  30 minutes     | 10/11/2023       | Linking Dashboard through link on navbar 


### Haifaa Janoudi
Duration of Task | Date (dd/mm/yy)  | Description of Task
-------------    | -------------    | -------------
  300 minutes    | 07/11/2023       | code from scratch the broker dashboard 
  240 minutes    | 08/11/2023       | make the page responsive and make appear a notification updating the status

## Backend Developers
### Jainam Shah
User Story 5:
* Backend:
  1. Implement API endpoint that accepts broker's unique id. The API should return broker's profile.
### Khanh Huy Nguyen
User Story/Task Title | Points/Time | Associated Tasks/Task Description | Priority | Risk | Explanation | Status (Not-started, In-progress, Completed) | Time spent so far
-- | -- | -- | -- | -- | -- | -- | --
Wrote user story and tasks breakdown for sprint 3 | 30 minutes | -- | -- | -- | -- | Completed | 30 minutes
Project housekeeping | 60 minutes | Created milestones sprint 3. Linked uncompleted issues to milestone "Sprint 3", linked current issues to "Sprint 3".  | -- | -- | -- | Completed | 1h
Unit testing for frontend and backend | 3h  | Implemented first frontend and backend unit tests as a template for future unit tests|   |   |   | Completed | 3h  
Continuous Integration | 1h  | Created a CI pipeline that automatically builds and run project's tests for every PR and push |   |   |   |  Completed |1h  
User Story 4: Managing brokers |   |   |   |   |   |  
Create a New Broker Profile | 5 | Broker profile with the following details (including name, date of birth, education information, and real estate experience) | High | Medium | Core features | Completed | 
View Broker Information | 5 | Returns all broker profiles | High | Medium | Core features | Completed | 3h
Update Broker Details | 5 | Update broker details (including name, date of birth, education information, and real estate experience) | High | Medium | Core features | Not-started | 2h
Delete a Broker | 3 | Delete broker profile | High | Medium | Core features | Completed | 2h

### Kaothar Reda
User Story/Task Title | Points/Time | Associated Tasks/Task Description | Priority | Risk | Explanation | Status (Not-started, In-progress, Completed) | Time spent so far
-- | -- | -- | -- | -- | -- | -- | --
Implement appointments' cancel | 3 |  | High | |  | Completed | 3 hours 
Find out how to send email reminders to users | 6 | send out email confirmation to the user when they book an appointment including their name, the address and date of the appointment | High | |  | Completed| 5 hours
User Story 6: Submitting an offer to buy a property |   |   |   |   |   |  
Implement API endpoint that accepts `offer` and save it in the database. Offer should be linked to a property and a broker profile. Buyer is notified when the offer is submit through email| 5 | -- | -- | -- | -- | Completed | 4 hours
Notify the broker who is responsible for the property about the offer.| |  | -- | -- | -- | | 
Unit testing for AppointmentRepository | 2  | Implemented unit test for the Appointment Repository|   |   |   | Completed | 30min  
Meeting Minutes backend |  | |   |   |   |  Completed | 15min  

