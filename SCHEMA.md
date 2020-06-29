

 **`user`**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|``id``              |    string        |   not null, primary key         |         
|``username``        |    string        |   not null, indexed, unique     |                   
|``email``           |    string        |   not null, indexed             |         
|``password_digest`` |    string        |   not null, indexed, unique     |      
|``session_token``   |    string        |   not null                      |
|``mailing_address`` |    string        |   not null                      |
|``phone_num``       |    number        |                                 |





**`product`**

| **column name**    |  data type       |    details                               |         
|--------------------|------------------|------------------------------------------|
|  ``id``            |    string        |   not null, primary key                  |         
|  ``name``          |    string        |   not null, indexed, unique              |                   
|  ``detail``        |    string        |   not null, indexed                      |         
|  ``price``         |    float         |   not null, indexed, unique, foreign_key |      
|  ``cart_id``       |    string        |   unique, foreign_key                    |
|  ``order_id``      |    string        |   unique, foreign_key                    |
|`` image_url``      |    string        |   not null                               |
|  ``store_id``      |    string        |   unique, foreign_key                    |
|  ``category``      |    string        |   not null                               |
|  ``rating``        |    integer       |                                          |
|  ``comment``       |    string        |                                          |





**`comment`**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |         
|  ``body``          |    text          |   not null, indexed, unique     |                   
| ``user_id``        |    string        |   not null, foreign_key         |         
| ``commentable_id`` |    string        |   not null, foreign_key         |  
| ``commentable_type`|    string        |   not null                      |      





**`rating`**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |         
|  ``rating``        |    integer       |   not null                      |                   
|  ``user_id``       |    string        |   not null, foreign_key         |         
|  ``rateable_id``   |    string        |   not null, foreign_key         |     
|  ``rateable_type`` |    string        |   not null                      |   





  **`Oder_list`**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |                  
|  ``user_id``       |    string        |   not null, foreign_key         |  
|  ``product_id``    |    string        |    foreign_key                  |
       





 **`cart_list`**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |                  
|  ``user_id``       |    string        |   not null                      |
|  ``product_id``    |    string        |                                 |
 


  **`category`**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |                  
|  ``category``      |    string        |   not null                      |   
|  ``product_id``    |    string        |    not null                     |


**`store`**
| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |                  
|  ``category``      |    string        |   not null                      |   
|  ``product_id``    |    string        |    not null                     |
               
               
 

 