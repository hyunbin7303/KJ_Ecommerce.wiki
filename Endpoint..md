# Endpoint documentation

Requests can be authenticated by sending an access token via 
https://developer.bigcommerce.com/api-reference/store-management/catalog
\
## Product
www.kevins-bike-store.com/products/

### GET All Products
/api/product

### GET Product
/api/product/
\
Response: List<Product> 

### GET Product Details
/api/
\
Response: 

## Cart

### GET All Cart
/api/cart
\
Response: List `Cart`

### GET Cart
/api/getcart?{string:cartId}
\
Response: `Cart`

### POST New Shopping Cart 
/api/NewShoppingCart?{string:userId}
\
Response: `Cart`

### POST Add Cart Item 
/api/AddCartItem?{string:userId,int:productId,int:quantity}
\
Response: OK

### PUT Remove Cart Item 
/api/RemoveCartItem?{string:cartId,string:cartItemId}
\
Response: OK

### DELETE Delete Cart 
/api/cart?{string:cartId}
\
Response: OK

