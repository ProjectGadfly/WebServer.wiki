Gadfly API Documentation

## GET /representatives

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

	
## GET /script/{ID}

Description: Gets a specific call script given a script ID.

**Parameters:**
- ID: Required,
	`ID: integer` 

**Returns:**
 - script
	 ```{ 
            title: string,
	        content: string,
	        email: string (optional)
	    }

## POST /script/new

Description: Posts a new script given information inputted by a user. This process will be done by activists through the website.

**Parameters:**
 - script: Required
	 ```{
		 title: string,
		 content: integer,
		 federal issue: boolean,
		 state issue: boolean,
		 email: string (optional)
		 	}

**Returns:**
 - `{ script ID, a string }`


## DELETE /script/ID

Description: Deletes script. This will allow script-writers to edit or delete their script. How do we identify if the person deleting the script is the author of the original script?

**Parameters:**

**Returns:**
	On success, returns a 200. On failure, returns a 400.
