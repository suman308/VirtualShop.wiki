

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
|``cart_id``         |    number        |                                 |
|``order_id``        |    number        |                                 |
|``store_id``        |    number        |                                 |




**`product`**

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





**`comment`**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |         
|  ``body``          |    text          |   not null, indexed, unique     |                   
| ``user_id``        |    string        |   not null                      |         
| ``commentable_id`` |    string        |   not null                      |  
| ``commentable_type`|    string        |   not null                      |      





**`rating`**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |         
|  ``rating``        |    number        |   not null                      |                   
|  ``user_id``       |    string        |   not null                      |         
|  ``rateable_id``   |    string        |   not null                      |     
|  ``rateable_type`` |    string        |   not null                      |   





  **`Oder list`**

| **column name**    |  data type       |    details                      |         
|--------------------|------------------|---------------------------------|
|  ``id``            |    string        |   not null, primary key         |                  
|  ``user_id``       |    string        |   not null                      |  
|  ``product_id``    |    string        |                                 |
       





 **`cart list`**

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
               
 

 