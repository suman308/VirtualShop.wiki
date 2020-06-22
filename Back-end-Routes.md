**STATIC PAGE**
 * GET / StaticPagesController#root

 **API Endpoints**

**Users**

* GET /users/:user_id    #takes to the user's profile

# *POST /users            #make new user account 

**Session**

 * POST /session                     #login the signed up user 

 *  DELETE /session                   #logout the user takes to the static page 

**Products**

  * GET /products                            #returns relevant products 

 * GET /products/:product_id                 #returns product

**Cart Items**

 * GET /:user_id/cart_items                   #shows the products selected by the user

 * POST /:user_id/cart_item                   #allow the user to adds product into cart

 * DELETE /:user_id/cart_items/:product_id         #remove a product from the cart belonging to the user

 **store**

 * GET /:user_id/store                             #gives all the products that are currently in the store 

 *  POST /:user_id/store/                          #allows the user to adds product to the store 

 * PATCH /:user_id/cart_items/:product_id          #allows the user to edit the details of the product in the store 

 *  DELETE /:user_id/cart_items/:product_id            #allows the user to remove a product form his store 

**Oderlist**

* GET/:user_id/order                       #gives all the products of the user that are checked out from the cart 

