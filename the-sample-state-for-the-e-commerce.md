{
  entities: {
    user: {
      1: {
        Id: 1,
        user_id: "neil308",
        card_id: 11,
        order: {product_id:[11,25]}
      }
     }
products:{
   product_id:[
          1:{name:"barbell", category:"gym and exercise", rating:3.5, comments:{ comments_id:[12,34,56,78]}}
           
           ]
        }
  user_order:{
        product_id:[213,345,67]
          }
   comments:{
       12: {
       user_id : 1, 
       product_id: 234,
       body:"the product was superb"
      }
    }
   ratings:{
          126:{user_id: 12, rating:4, product_id:8}
          }
   errors: {
    login: ["Incorrect username/password combination"]
    }
  session: { currentUserId: 1 }
}