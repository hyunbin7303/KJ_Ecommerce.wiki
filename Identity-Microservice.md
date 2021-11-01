Since we are using multiple microservices(going to expand to microservices),  securing applications needs to be tacked in order to save user credentials as well as protecting company data. Authentication and Authorization are the main concept we need to check for Identity microservice. 

Authentication is the way of verifying the identity of the entity claims to be.
Authorization is the way of verifying whether the entity is authorized to access specific data or is allowed to execute certain actions. 
For these reason, authentication usually comes first and authorization comes after. 

For our case, we use JWT Token authentication; it is a way of attaching a token to Http Requests to authenticate specific user. When the user input credentials in the login screen, it checks from the Identity service. If it's valid user, it returns token. Using this token, the user is able to access to Ecommerce services behind the scene. 

### JWT Token.
#### Symmetric Keys.
It is also known as a shared key or shared secret, which is kept on both the Ecommerce API and the Identity service that is issuing tokens. The authorization server signs the token...



### Rules for developing Identity Service.
There are few things that we need to keep in mind:
* Authentication / Authorization logic should be handled for every microservice and the portion of the global logic should be implemented in the same way. Also, the global logic of authentication / authorization should not be written in the microservice application. 





