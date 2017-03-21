Gadfly API Documentation

## GET /representatives

Description: Gets information on senators and representatives given an address. There are many formats of addresses that a user can input. We won't bother with the complications of various inputted addresses.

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
	 }```

#GET /representatives
##Description: Gets information on senators and representatives given an address. There are many formats of addresses that a user can input. We will use a Google Maps API to translate human-inputted addresses into addresses our code can use. Thus, this API will give a best estimate with a given address.
##Parameters: address
###Required: yes
###Schema: {address: string}
##Responses: 201 successful response
### 

Query:address
Return:[sen1,sen2,...,rep1,rep2...]
	sen(rep)={'name':...,'picURL':...,'phone':...,
	'party':...,'email':...,'fedOrState':bool,'senOrRep':bool}
	
GET /script/ID
2.fetch call script
METHOT=GET
Query=scriptID
Return:{'title':...,'content':...,'id':...}

POST /script/new
3.create new script
METHOD=POST
Provide:{'title':...,'content':...,'id':...,'fedSen':bool,
	'stateSen':bool,'fedRep':bool,'stateRep':bool,
	'email':...(optional)}

DELETE /script/ID	
4.delete script
METHOD=DELETE