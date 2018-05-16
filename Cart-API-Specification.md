# Content
* [Authorization](#auth)
* [Retrieve Cart](#get)
* [Create New Cart](#post)
* [Delete Cart](#del)

# <a name="auth">Authorization</a> 
All of the below calls require a Bearer Token produced [Token API](https://github.com/Gluzberg/cart-api/wiki/Token-API-Specification).

# API Calls 

**<a name="get">Retrieve Cart</a>**
----
  Retrieve Cart information

* **URL**

  /cart/:id

* **Method:**
  
  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[Guid]`

* **Data Params**

  _None_

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : Guid, products: []" }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ "message": "MissingCart" }`

* **Sample Call:** 
  
  ```
  GET /api/cart/77107471-b9a9-4825-be91-9529e73845e2 HTTP/1.1
  Content-Type: application/json
  Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
----
**<a name="post">Create New Cart</a>**
----
  Creating  a single new Cart

* **URL**

  /cart/:id

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `id=[Guid]`

* **Data Params**

  _None_

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : Guid, products: []" }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ "message": "ExistingCart" }`

* **Sample Call:** 
  
  ```
  POST /api/cart/77107471-b9a9-4825-be91-9529e73845e2 HTTP/1.1
  Content-Type: application/json
  Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
----
**<a name="del">Delete Cart</a>**
----
  Delete a Cart

* **URL**

  /delete/:id

* **Method:**
  
  `DELETE`
  
*  **URL Params**

   **Required:**
 
   `id=[Guid]`

* **Data Params**

  _None_

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : Guid, products: []" }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ "message": "MissingCart" }`

* **Sample Call:** 
  
  ```
  DELETE /api/cart/77107471-b9a9-4825-be91-9529e73845e2 HTTP/1.1
  Content-Type: application/json
  Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...