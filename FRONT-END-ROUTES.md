
**main display page::**
* root component
  * App component 
      * header 
      * logout
      * main component
      * search tab 
      * navigation tab 
      * cart tab
      * order tab

**the routes for components that get rendered goes inside  main component**

**session**
* ``/login``   -session (login)form 
* ``/signup``  -signup form component

**products**
* ``/products/index`` -render productIndex componet that display all the products
* ``/products/show``   -render the productIndexItem that display details of a product

**cart**
* ``/user_id/:cartId``      -render the cardIndex component that display the details  of a cart 
* ``/user_id/cart/edit``    -add or delete product form  the cart

**order**
* ``/user_id/order``      -render the component that display order list of the user 

**store**         
* ``/user_id/store``      -render the component that display the information related to the store 
* ``/user_id/store/edit``  -add or remove the items from the store/or change the detail of the store 



     
           



           
