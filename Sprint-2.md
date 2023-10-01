## Tasks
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
### Khanh Huy Nguyen
### Kaothar Reda