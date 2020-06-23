### **association:**
* **`user`**
  * has many: likes 
  * has many: comments
  * has many: ratings
  * has one: cart 
  * has one: order_list
  * has one: store

 * **`product`**
     * belongs_to: cart
     * belongs_to: order_list
     * belongs_to: store 
     * has_one: category or has_many:category
     * has_many: comments 
     * has_many: ratings

* **`comment`**
     * belong_to commendable
     * belons_to user

* **`rating`**
     * belongs_to:user 
     * belongs_to:rateable_type

* **`order `**
     * belongs_to: user
     * has_many: product

* **`cart list`**
     * belongs_to: user, 
     * has_many: products


* **`Oder list`**
     * belongs_to: user
     * has_many: product