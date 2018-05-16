[Create New Cart](#post)

## Authorization
For all of the below call a Bearer Token produced [Token API](https://github.com/Gluzberg/cart-api/wiki/Token-API-Specification) by is required.

## API Calls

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

  None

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
