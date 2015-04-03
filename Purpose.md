**Atrium Backend Server**
*  Provide ability to accept a new "Item".
*  A new item can be created with the following information
      *Name and/or Receipt image
* Other metadata can also be applied.
* User Profiles (Facebook oauth support)
* REST interface
   * GET
       /:userId/items
       /:userId/items/:id
   * PUT
       /:userId/items/:id (and requestbody with change)
   * POST
       /:userId/items (requestBody with item)
   * DELETE
       /:userId/items/:id