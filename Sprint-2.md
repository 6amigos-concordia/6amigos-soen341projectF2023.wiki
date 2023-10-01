## Tasks
User Story/Task Title | Story Points | Assignee
-- | -- | -- 
BACK-END User Story 1 (Search Functionality)  | 10 | Jainam Shah

## Backlogs
## User stories
## Frontend Developers
### Zineb Alaoui Aziz (UI Lead)
### Hawa-Afnane Said
### Haifaa Janoudi

## Backend Developers

### Database Design
Database:
Hashtable: Have to implement all functions ourselves/
Mongodb: There are supported methods already.

hashtable: O(1)
username | password | role (homebuyer, renter, broker, admin)
username and password => if matches => return role

Jainam | 123 | admin
Huy | 123| renter

users:
Username | Role (homebuyer, renter, broker, admin) | Appointment-ids (Array of appointment-ids)

{
	Username: "string",
	Role: "string",
	Appointment-ids: number[]
}

Property listings:
address | details: Description, #bedrooms, #bathrooms| Appointment-id (Array of appointment-ids) 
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

### Jainam Shah

User Story/Task Title | Story Points | Associated Tasks/Task Description | Priority | Risk | Explanation | Responsible
-- | -- | -- | -- | -- | -- | --
User Story 1: Search Functionality |   |   |   |   |   |  
Implement search POST API | 5 | API Should accept: number of bedrooms, bathrooms, price range, districts. This endpoint should return a list of all the houses that matches the search params. | High | Medium | Needed to provide frontend with data from searches | Back-End Team
Implement search GET API | 5 | Returns all house listings. | High | Medium| Needed to provide frontend with data from searches, might be difficult since we are handling string querries | Back-End Team
### Khanh Huy Nguyen
### Kaothar Reda