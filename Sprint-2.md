## Tasks


User Story/Task Title |Story Points| Assignee
-- | -- | --
Page for each listing | 6 | Zineb Alaoui
Display 'Book Appointment' Button  | 3 | Haifaa Janoudi
Implement Filters                 | 8 | Hawa-Afnane Said
Implement Search bar              | 5 | Hawa-Afnane Said
Page with all the listings        | | Hawa-Afnane Said
'New Listing' Button & Form       | 6 | Zineb Alaoui
"Sign up" page       | 4 | Zineb Alaoui
"Login" page       | 4` | Zineb Alaoui
Broker dashboard |  | Haifaa Janoudi


User Story/Task Title | Story Points | Assignee
-- | -- | -- 
BACK-END User Story 1 (Search Functionality)  | 10 | Jainam Shah
BACK-END User Story 3 (Broker's Listings CRUD) | 16 | Khanh Huy Nguyen
BACK-END User Story 2 (Appointment) | 14 | Kaothar Reda

## Backlogs

User Story/Task Title | Story Points | Associated Tasks/Task Description | Priority | Risk | Explanation | Responsible
-- | -- | -- | -- | -- | -- | --
User Story 2: Booking Functionality (Continued) |   |   |   |   |   |  
Implement Visit Request Form | 5 | Form for visit scheduling with date/time & username | High | Medium | New form creation needed | Front-End Team
User Story 3: Broker's Listings Dashboard (Continued) |   |   |   |   |   |  
'View More' & 'Edit' Listing Button | 4 | Toggle details view, edit form display | High | Medium | Integrate with backend for data | Front-End Team
Implement Delete Listing Button | 4 | Delete button with confirmation & success message | High | Low | User needs to confirm deletion | Front-End Team
User Story 4: Admin's Broker Dashboard |   |   |   |   |   |  
Create Broker Dashboard | 8 | Display all brokers | Medium | High | New dashboard creation | Front-End Team
'New Broker' Button & Form | 6 | Button opens new broker form | Medium | Medium | New form creation & validations | Front-End Team
'View More' & 'Edit' Broker Button | 4 | Toggle details view, edit form display | Medium | Medium | Needs integration with backend for data | Front-End Team
Implement Delete Broker Button | 4 | Delete button with confirmation & success message | Medium | Low | User needs to confirm deletion | Front-End Team
User Story 5: Broker Dashboard |   |   |   |   |   |  
His Postings | TBD | Display all listings by the broker | High | Medium | Brokers should be able to view their own listings | Front-End Team
Requested Visits | TBD | Show visit requests with buttons to accept/deny | High | Medium | Brokers need to manage visit requests | Front-End Team
His Information | TBD | Display broker's personal and professional details | Medium | Low | For broker's reference and update | Front-End Team
User Story 6: User Dashboard |   |   |   |   |   |  
Saved Listings | TBD | Display listings saved by the user | High | Low | Users should be able to view saved listings for future reference | Front-End Team
Requested Visits Status | TBD | Display status of visit requests (accepted, denied, waiting) | High | Low | Users need to track their visit request status | Front-End Team
History Page | TBD | Show a history of user actions/activities | Medium | Low | For users to view their past activities | Front-End Team
User Story 7: Home Listing |   |   |   |   |   |  
Broker Listing | TBD | Display listings by brokers | High | Medium | Users need to see available listings by brokers | Front-End Team
User Story 8: Admin Dashboard |   |   |   |   |   |  
Brokers List with CRUD | TBD | Display list of brokers with options to Create, Read, Update, and Delete | High | High | Admins should manage brokers | Front-End Team
Button to Add Broker + Form | TBD | Provide a button that opens a form to add a new broker | High | Medium | New broker addition functionality for admin | Front-End Team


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
  120 minutes    | 29/09/2023       | Coded Highlighted Listings
  240 minutes    | 05/10/2023       | Coded Featured Brokers, fixing bugs in Highlighted listings
  480 minutes    | 26/10/2023       | Coded the button and addlisting form, coded the Page for each listing ( Property Page ), made UI adjustments based on CSS styles, and troubleshooted Parcel build issues encountered during development.                                       
 120 minutes     | 28/10/2023       | Coded the Sign In and Sign Up Button with their forms


### Hawa-Afnane Said
Duration of Task | Date (dd/mm/yy)  | Description of Task
-------------    | -------------    | -------------
  120 minutes    | 30/09/2023       | Coded Search Bar
  240 minutes    | 03/10/2023       | Coded "What sets us apart" page
  240 minutes    | 25/10/2023       | Coded the "All the listing" page
  240 minutes    | 26/10/2023       | Coded the filter button and the form that opens when the button is clicked(doesn't work properly)
  480 minutes    | 27/10/2023       | Fixed the link issue in the home page, styled the property listing page, made two unit tests, added a navbar component 
  240 minutes    | 29/10/2023       | Fixing the Property Listing page issues, trying to make the unit testing for the Property Listing component work


### Haifaa Janoudi
Duration of Task | Date (dd/mm/yy)  | Description of Task
-------------    | -------------    | -------------
  240 minutes    | 24/10/2023       | designed from scratch the design for the booking and appointment button
  180 minutes    | 25/10/2023       | coded the booking an appointment form and make it responsive
  180 minutes    | 26/10/2023       | implementing the 'book an appointment' form in the github and make sure its functioning with the other pages
  240 minutes    | 27/10/2023       | implementing unit tests and make them run 
  240 minutes    | 29/10/2023       | coding from scratch the brokers dashboard and still needs testing to be fully functioning 

## Backend Developers

### Database Design
Database:
Hashtable: Have to implement all functions ourselves.
Mongodb: There are supported methods already.

Log-in 
Hashtable: O(1)
```json
username | password | role (homebuyer, renter, broker, admin)
username and password => if matches => return role
Jainam | 123 | admin
Huy | 123| renter
```

users: `Username | Role (homebuyer, renter, broker, admin) | Appointment-ids (Array of appointment-ids)`
```json
{
	Username: "string",
	Role: "string",
	Appointment-ids: number[]
}
```
Property listings: `address | details: Description, #bedrooms, #bathrooms| Appointment-id (Array of appointment-ids) `
```json
{
	address: "string",
	details: 
	{
		Description: "string",
		Bedrooms: int,
		Bathrooms: int
	}
	Appointment-ids: number[]
}
```


### Jainam Shah

User Story/Task Title | Points/Time | Associated Tasks/Task Description | Priority | Risk | Explanation | Status (Not-started, In-progress, Completed)| Time spent so far
-- | -- | -- | -- | -- | -- | -- | --
User Story 1: Search Functionality |   |   |   |   |   |  
Implement search POST API | 5 | API Should accept: number of bedrooms, bathrooms, price range, districts. This endpoint should return a list of all the houses that matches the search params. | High | Medium | Needed to provide frontend with data from searches | Completed | 2 hours
Implement search GET API | 5 | Returns all house listings. | High | Medium| Needed to provide frontend with data from searches, might be difficult since we are handling string querries | Completed | 2 hours
### Khanh Huy Nguyen

User Story/Task Title | Points/Time | Associated Tasks/Task Description | Priority | Risk | Explanation | Status (Not-started, In-progress, Completed) | Time spent so far
-- | -- | -- | -- | -- | -- | -- | --
Database and HashTable Design | 40 minutes | -- | -- | -- | -- | Completed
Backend Code Review | 30 minutes | -- | -- | -- | -- | Completed
Project housekeeping | 120 minutes | Created milestones for both sprints. Linked past PRs to milestone "Sprint 1", linked current issues to "Sprint 2". Assign team members to the correct PRs/issues. Created AT for Brokers' CRUD. | -- | -- | -- | Completed
User Story 3: Broker's Listings Dashboard |   |   |   |   |   |  
Implement CREATE POST API | 5 | Creates a new property listing. This endpoint should check to make sure the property does not exist already. | Medium | Medium | Straight forward addition to database | Completed | 3 hours
Implement READ GET API that returns all house listings. | 3 | Returns all house listings. | Medium | Medium | Straight forward data return from database | Completed | 2 hours
Implement UPDATE PUT API | 5 | Updates an existing property listing. This endpoint should check to see if the property exist then update. | Medium | Medium | Straight forward update endpoint | Completed | 4 hours
Implement DELETE DELETE API | 3 | Delete existing listing, if successfully return success message, if not return error. | Medium | Medium | Straight forward delete from database | Completed | 3 hours
### Kaothar Reda
User Story/Task Title | Points/Time | Associated Tasks/Task Description | Priority | Risk | Explanation | Status (Not-started, In-progress, Completed)| Time spent so far
-- | -- | -- | -- | -- | -- | -- | --
User Story 2: Booking Functionality |   |   |   |   |   |  
Implement appointments' POST API | 5 | API to make an appointment with a particular house. It should accept: date/time of visit, username. It returns the appointment-id if successfully. | High | Medium| Need to be able to send an email by using info from this API | Completed | 3 hours
Implement appointments' cancel | 3 | POST API to cancel appointment with a particular house. It should accept: appointment id, username.  | Medium | Medium | Straight forward API that just deletes existing appointment id | Not-started
Find out how to send email reminders to users | 6 | Find out how to send emails to remind users of their appointment 24 hours before hand  | Medium | High | There are unknown about how to implement this feature | Not-started
## Tasks breakdown
User Story 5:
* Frontend:
  1. Implement a search bar that let users search for brokers.
  2. Results page where the profiles of brokers are shown. Each result should have a clickable profile link.

* Backend:
  1. Implement API endpoint that accepts broker's name (last name and first name). The API should return broker's profile.

User Story 6:
* Frontend:
  1. Design 'Submit Offer' Button
  2. Develop Offer Form: Implement a form that pops up when the 'Submit Offer' button is clicked. The form should contain fields for: Offered price and Personal messages or notes
  3. Form Validation and Confirmation Message

* Backend:
  1. Implement API endpoint that accepts `offer` and save it in the database. Offer should be linked to a property and a broker profile.
  2. Notify the broker who is responsible for the property about the offer.

User Story 7:
* Frontend:
  1. Implement a 'favorite' button which has a 'heart' icon.
  2. Create a dedicated page/layout for brokers where they can see all the offers submitted for their properties.
  3. Accept/Reject Buttons

* Backend:
  1. Property details should now contain offers that are linked to the property.
  2. Implement endpoint to handle broker decision on the property (accept/reject)