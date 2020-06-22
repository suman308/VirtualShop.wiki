Welcome to the Ecommerce wiki!

**# user**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|``id``              |    string        |   not null, primary key         |         
|``username``        |    string        |   not null, indexed, unique     |                   
|``email``           |    string        |   not null, indexed             |         
|``password_digest`` |    string        |   not null, indexed, unique     |      
|``session_token``   |    string        |   not null                      |
|``mailing_address`` |    string        |   not null                      |
|``phone_num``       |    number        |                                 |
|``cart_id``         |    number        |                                 |
|``order_id``        |    number        |                                 |
|``store_id``        |    number        |                                 |


has many: likes 

has many: comments

has many: ratings

has one: cart 

has one: order_list

has one: store

**# product**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |         
|  ``name``          |    string        |   not null, indexed, unique     |                   
|  ``detail``        |    string        |   not null, indexed             |         
|  ``price``         |    float         |   not null, indexed, unique     |      
|  ``cart_id``       |    string        |                                 |
|  ``order_id``      |    string        |                                 |
|`` image_url``      |    string        |  not null                       |
|  ``store_id``      |    string        |  not null                       |
|  ``category``      |    string        |  not null                       |
|  ``rating``        |    integer       |                                 |
|  ``comment``       |    string        |                                 |

belongs_to: cart

belongs_to: order_list

belongs_to: store 

has_one: category or has_many:category

has_many: comments 
has_many: ratings



**# comment**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |         
|  ``body``          |    text          |   not null, indexed, unique     |                   
| ``user_id``        |    string        |   not null                      |         
| ``commentable_id`` |    string        |   not null                      |  
| ``commentable_type`|    string        |   not null                      |      
belong_to commentable
belons_to user

**# rating**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |         
|  ``rating``        |    number        |   not null                      |                   
|  ``user_id``       |    string        |   not null                      |         
|  ``rateable_id``   |    string        |   not null                      |     
|  ``rateable_type`` |    string        |   not null                      |   
belongs_to:user 
belongs_to:rateable_type

belongs_to: store

**# Oder list**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |                  
|  ``user_id``       |    string        |   not null                      |  
|  ``product_id``    |    string        |                                 |
       
belongs_to: user

has_many: product

**# cart list**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |                  
|  ``user_id``       |    string        |   not null                      |
|  ``product_id``    |    string        |                                 |
 
belongs_to: user, 
has_many: products

**# category **

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |                  
|  ``category``      |    string        |   not null                      |   
|  ``product_id``    |    string        |    not null                     |
               
  has_many: products

 
 







