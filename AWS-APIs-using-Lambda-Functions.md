## List of APIs :

### 1) adduser: 

Description: This API is called to add new User to the book Rental System. 

EndPoint URL: https://qen9j6ly9b.execute-api.us-east-1.amazonaws.com/default/adduser'

Method: POST

Request Body:  

    { "key1":${username},
      "key2":${firstname}, 
      "key3":${lastname}, 
      "key4":${email} 
     };

Sample Response Body:  


  
  

    {
  
     "statusCode": 200,

     "headers": 

    {
    "Content-Type": "application/json",
    
    "Access-Control-Allow-Headers": "Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token",

    "Access-Control-Allow-Methods": "OPTIONS,POST",

    "Access-Control-Allow-Origin": "*",

    "Access-Control-Allow-Credentials": true,

    "X-Requested-With": "*"

     },

     "body": "\"User added Successfully\""

     }



### 2) login:

Description: This API is called to validate the existing user for login purpose. This API will return successful message on finding the requested user in the Database.

EndPoint URL: https://l9el4bn6z9.execute-api.us-east-1.amazonaws.com/default/login

Method: GET

Request Body: 
 
     {

      "username": "aparmar"

      }

Sample Response Body: 

* > > When User is found: 


       {
  
       "statusCode": 200,
  
       "headers": {

       "Content-Type": "application/json",
    
       "Access-Control-Allow-Headers": "Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token",
    
       "Access-Control-Allow-Methods": "OPTIONS,GET",
    
       "Access-Control-Allow-Origin": "*",
    
       "Access-Control-Allow-Credentials": true,
    
       "X-Requested-With": "*"
  
       },
  
      "body": {
    
      "firstname": "Anu",
    
      "lastname": "Parmar",
    
      "username": "aparmar",
    
      "id": 3,
    
      "email": "anu.parmar@csueastbay.edu"
      }
      }

* > > When User is not found:

   {
 
     "statusCode": 200,

     "headers": {

     "Content-Type": "application/json",

     "Access-Control-Allow-Headers": "Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token",
    
     "Access-Control-Allow-Methods": "OPTIONS,GET",
    
     "Access-Control-Allow-Origin": "*",
    
     "Access-Control-Allow-Credentials": true,
    
     "X-Requested-With": "*"
  
    },
  
     "body": "No user found with this username"

    }

### 3) updateBookStatus:

Description:
EndPoint URL:
Request Body:
Sample Response Body:


### 4) getBooksList:

Description:
EndPoint URL:
Request Body:
Sample Response Body:
