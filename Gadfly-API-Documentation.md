Gadfly API Documentation

## GET /representatives

Description: Gets information on senators and representatives given an address. There are many formats of addresses that a user can input. We won't bother with the complications of various inputted addresses. Thus, this API will give a best estimate with a given address.

**Parameters:**
- address: Required, returns:
	`address	{ address: string }`

*Return:*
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

	
## GET /script/ID

Description: Gets a specific call script given a ScriptID (?) (URL? or QR code?) .

**Parameters:**
- address: Required, returns:
	`address	{ address: string }`

*Return:*
 - script (ONLY ONE SCRIPT RIGHT?)
	 ```{ title: string,
	      content: string,
	      phone number: integer, (???)
	      (ID???)
	    }

## POST /script/new

Description: Posts a new script given information inputted by a user. This process will be done by activists through the website.

**Parameters:**

Provide:{'title':...,'content':...,'id':...,'fedSen':bool,
	'stateSen':bool,'fedRep':bool,'stateRep':bool,
	'email':...(optional)}

## DELETE /script/ID

Description:

	
4.delete script
METHOD=DELETE