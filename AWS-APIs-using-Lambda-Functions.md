## List of APIs :

### 1) adduser: 

**Description:** This API is called to add new User to the book Rental System. 

**EndPoint URL:** https://qen9j6ly9b.execute-api.us-east-1.amazonaws.com/default/adduser'

**Method:** POST

**Request Body:**  

    {
     "username": "value1",
     "firstname": "value2",
     "lastname": "value3",
     "email": "value4",
     "password": "value5"
   }

**Sample Response Body:**  


  
  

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

**Description:** This API is called to validate the existing user for login purpose. This API will return successful message on finding the requested user in the Database.

**EndPoint URL:** https://l9el4bn6z9.execute-api.us-east-1.amazonaws.com/default/login

**Method:** GET

**Request Body:** 
 
     {

      "username": "aparmar"
      "password": "password"


      }

**Sample Response Body:** 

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

**Description:** This Api will update book issuing status . If it is issued to some user then it'll update the book details with status = 
'Issued' and username = "$username" . It is it returned back to library then status will be updated to "available", which means that books is available to rent out from library.


**EndPoint URL:** https://c5aga9wn6k.execute-api.us-east-1.amazonaws.com/default/updateBookStatus

**Method:** POST

**Request Body:**

**To return books:** username will be admin by default for returning books

     {
       "statusupdateto": "available",
       "title": "Operating System Concepts",
       "rentedby": "admin"
      }

**To rent books:** username is going to be the username of the person the book is being issued to: 

      {
        "statusupdateto": "notAvailable",
        "title": "Operating System Concepts",
        "rentedby": "aparmar"
      }
#aparmar is the user name book is being issued to 


**Sample Response Body:**

**When book is being returned:** 

    {
     "statusCode": 200,
     "headers": {
      "Content-Type": "application/json",
      "Access-Control-Allow-Headers": "Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token",
      "Access-Control-Allow-Methods": "OPTIONS,POST",
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Credentials": true,
      "X-Requested-With": "*"
    },
    "body": {
      "Attributes": {
      "active": true,
      "id": 2,
      "rentedby": "admin",
      "author": [
        "Abraham Silberschatz",
        "Greg Gagne"
      ],
      "status": "available",
      "title": "Operating System Concepts"
      }
    }
  }

**When book is getting issued:**

     {
       "statusCode": 200,
       "headers": {
                    "Content-Type": "application/json",
                    "Access-Control-Allow-Headers": "Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token",
                    "Access-Control-Allow-Methods": "OPTIONS,POST",
                   "Access-Control-Allow-Origin": "*",
                   "Access-Control-Allow-Credentials": true,
                   "X-Requested-With": "*"
                 },
        "body": {
        "Attributes": {
        "active": true,
        "id": 2,
        "rentedby": "aparmar",
        "author": [
           "Abraham Silberschatz",
           "Greg Gagne"
         ],
        "status": "notAvailable",
         "title": "Operating System Concepts"
        }
      }
    }




### 4) getBooksList:

**Description:** This API will return all the books available to rent out. 

**EndPoint URL:** https://51st8baw13.execute-api.us-east-1.amazonaws.com/default/getBooksList

**Method:** GET

**Use case 1 :** to get list of all books available to rent .

**Request Body:** No request body

**Sample Response Body:** 

    {
    "statusCode": 200,
    "headers": {
        "Content-Type": "application/json",
        "Access-Control-Allow-Headers": "Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token",
        "Access-Control-Allow-Methods": "OPTIONS,POST",
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Credentials": true,
        "X-Requested-With": "*"
    },
    "body": {
        "Items": [
            {
                "active": true,
                "id": 3,
                "rentedby": "admin",
                "title": "Operating System Concepts3",
                "author": [
                    "Abraham Silberschatz",
                    "Greg Gagne"
                ],
                "status": "available"
            },
            {
                "active": true,
                "id": 4,
                "rentedby": "admin",
                "title": "Operating System Concepts4",
                "author": [
                    "Abraham Silberschatz",
                    "Greg Gagne"
                ],
                "status": "available"
            },
            {
                "active": true,
                "id": 6,
                "rentedby": "admin",
                "title": "Development in Python ",
                "author": [
                    "John doe"
                ],
                "status": "available"
            },
            {
                "active": true,
                "id": 5,
                "rentedby": "admin",
                "title": "Introduction to programming",
                "author": [
                    "Abraham"
                ],
                "status": "available"
            }
        ],
        "Count": 4,
        "ScannedCount": 6
       }
    }

**Use case 2 :** To get list of all books rented by particular user.

**Request Body:** 

      {
        "rentedby":"test1"
      } 

**Response Body:**

    {
    "statusCode": 200,
    "headers": {
    "Content-Type": "application/json",
    "Access-Control-Allow-Headers": "Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token",
    "Access-Control-Allow-Methods": "OPTIONS,POST",
    "Access-Control-Allow-Origin": "*",
    "Access-Control-Allow-Credentials": true,
    "X-Requested-With": "*"
     },
     "body": {
     "Items": [
      {
        "active": true,
        "id": 1,
        "rentedby": "test1",
        "author": [
          "Abraham Silberschatz",
          "Greg Gagne"
        ],
        "status": "notAvailable",
        "title": "Operating System Concepts2"
        }
       ],
       "Count": 1,
       "ScannedCount": 6
        }
       }

### 5) addbooks:

URL: https://16jf7g3elc.execute-api.us-east-1.amazonaws.com/default/addbooks

METHOD: POST

Request Body: 

    {
     "title": "Operating System Concepts2",
     "author": [ "Abraham Silberschatz", "Greg Gagne","test123" ]
    }

Response Body:

     {
           "statusCode": 200,
          "headers": {
            "Content-Type": "application/json",
            "Access-Control-Allow-Headers": "Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token",
            "Access-Control-Allow-Methods": "OPTIONS,POST",
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Credentials": true,
            "X-Requested-With": "*"
               },
         "body": "\"Book added successfully!\""
      }

### 6) Remove Books:

URL: https://5w0xedmfh4.execute-api.us-east-1.amazonaws.com/default/removebooks

Method: DELETE

Request Body: 

  {
  "title": "Think Java two"
  }

Response Body: 

    {
       "statusCode": 200,
       "headers": {
          "Content-Type": "application/json",
          "Access-Control-Allow-Headers": "Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token",
          "Access-Control-Allow-Methods": "OPTIONS,POST",
          "Access-Control-Allow-Origin": "*",
          "Access-Control-Allow-Credentials": true,
          "X-Requested-With": "*"
      },
      "body": {
          "Attributes": {
              "active": false,
              "id": 4,
              "rentedby": "admin",
              "author": [
                 "Allen B. Downey"
            ],
            "status": "available",
            "title": "Think Java two"
          }
      }
    }





