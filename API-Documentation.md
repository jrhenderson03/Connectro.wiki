# Backend Services

## Cloud Functions Documentation

Goes over the Cloud Functions stored in Firebase used in Connectro for managing document translation, JSON calls and storing data

## Document Request Function

## Request Format

``` ## Request Format

* ### Headers 
    * No headers are required. 
* ### Parameters 
    * The function takes in a single JSON object made out of 3 JSON objects corresponding to "tasks" (entries of what the client is paying for, like 3 roof repair payments etc), client information, and information about the company. Here is an example query.
    * There can be any $n$ many items per description 
    
    * 
      {
          "tasks":{
            [
                  {"desc":"description1","quantity":1,"unit_price":1}, 
                  {"desc":"description2","quantity":2,"unit_price":2},
                  {"desc":"description3","quantity":3,"unit_price":3}
            ]
        },
          "companyInfo":{
              "name" : "company name",
              "address" : "example 123 avenue",
              "phone" : "123-456-6767",
              "email" : "awesome_email@yahoo.com"
          },
          "clientInfo":{
            "name":"example name",
            "address" : "example 456 boulevard",
            "email": "amazing_email@gmail.com"
          }
      }
      
    *  As of the time this is being written, 12/3/25, the function is not in its final stage of development and is subject to more changes 
## Response Format:
* ## Body 
* The method gives a raw text response, simply a link to the translated document if it was created successfully, nothing else is contained there and it requires no processing 
* If any error occurs during the creation process it just reports an error to the user 
## Authentication:
* No authentication is  required for this cloud function.  ```
