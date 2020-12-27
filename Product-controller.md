# For the products

## 1- Print all the items in the API - **all users**

 get https://api-season-prod.herokuapp.com/api/v2/products

 It will print all the fruit and vegetables available in the db

## 2- Show the item as per its id - **all users**

 _ :id_ is an integer

 get https://api-season-prod.herokuapp.com/api/v2/products/_ :id_

 e.g.get https://api-season-prod.herokuapp.com/api/v2/months/April
  
 ## 3- Create an item - **admin only**
 
 post http://localhost:3000/api/v2/products                                                          
   **  - Headers:**
        Content-Type: application/json                                     
        X-User-Email: admin@admin.admin                                     
        X-User-Token: AueN7PiVbKWUmKcJgfGN                             
  **    - Body:**
        { "product": 
          {
          "name": "Mandarin",
          "kind": "fruit",
          "seasons_available": "Autumn"
          "seasons_available": "November"
          }
        }
 
##  4 - Update an item - **admin only**
  
  post http://localhost:3000/api/v2/products/1                                                          
   **  - Headers:**
        Content-Type: application/json                                     
        X-User-Email: admin@admin.admin                                     
        X-User-Token: AueN7PiVbKWUmKcJgfGN                             
  **    - Body:**
        { "product": 
           {
           "kind": "fruit"
           }
        }
 
##  5- Destroy an item - **admin only**
 
  delete http://localhost:3000/api/v2/products/1                                                          
   **  - Headers:**
        Content-Type: application/json                                     
        X-User-Email: admin@admin.admin                                     
        X-User-Token: AueN7PiVbKWUmKcJgfGN  
 



