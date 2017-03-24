Gadfly API Documentation

## GET /services/v1/representatives

Description: Gets information on senators and representatives given an address. There are many formats of addresses that a user can input. We won't bother with the complications of various inputted addresses. Thus, this API will give a best estimate with a given address.

**Parameters:**
- address: Required,
	`address	{ address: string }`

**Returns:**
 - representatives 
	 ```{
	 	representatives: [
		 	{
		 		name: string,
		 		phone: integer,
		 		photo: string,
		 		email: string,
		 		party: string,
		 		federal: boolean,
		 		state: boolean,
		 		house: string
		 	},
	 	]
	 }

	
## GET /services/v1//script/{ID}

Description: Gets a specific call script given a script ID. 

**Parameters:**
- ID: Required,
	`ID: integer` 

**Returns:**
 - script
	 ```{ 
            title: string,
	        content: string
                scope information (to be debated)
	    }

## GET /services/v1//ID/{ticket}

Description: Gets the ID of a call script given a ticket

**Parameters:**
- ticket: Required,
	`ticket: string`

**Returns:**
 - ID, an integer

## POST /services/v1//script/new

Description: Posts a new script given information inputted by a user. This process will be done by activists through the website.
When the script is created, it will have a script ID for our database. The QR code will be created by this script ID. A ticket, 16 or 32 bit string, will also be produced. This ticket will be in the unique URL to that script for the activist to access if they want to delete it in the future.

**Parameters:**
 - script: Required
	 ```{
		 title: string,
		 content: string,
		 scope: (to be discussed)
                 expiration date: string or int,
		 email: string (optional)
		 	}

**Returns:**
 - `{ ticket, a string

      QR code, a byte sequence/string }`

## DELETE /services/v1//script/ticket

Description: Deletes script given a ticket. The ticket is internally tied to the script ID. This will allow script-writers to "edit" or delete their script.

**Parameters:**
- ticket: Required,
	`ticket: string`

**Returns:**
 - On success, returns a 200
 - On failure, returns a 400
