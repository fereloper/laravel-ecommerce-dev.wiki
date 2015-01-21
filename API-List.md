# API List
**Get user list**  
Method : GET                                              
[http://localhost:8000/api/v1/user](http://localhost:8000/api/v1/user)

**Create user**  
Method : POST                                                           
Param: first_name, last_name, email, password  
[http://localhost:8000/api/v1/user](http://localhost:8000/api/v1/user)

**Get user**  
Method : GET                                             
[http://localhost:8000/api/v1/user/$id](http://localhost:8000/api/v1/user/$id)

**Edit user**  
Method : GET  
[http://localhost:8000/api/v1/user/$id/edit](http://localhost:8000/api/v1/user/$id/edit)

**Update user**  
Method : PUT/PATCH                            
Param: name, email, password                                               
[http://localhost:8000/api/v1/user/$id](http://localhost:8000/api/v1/user/$id)

**Delete user**  
Method : DELETE  
[http://localhost:8000/api/v1/user/$id](http://localhost:8000/api/v1/user/$id)

**User Login**  
Method : POST  
Param: email, password                                         
[http://localhost:8000/api/v1/user/login](http://localhost:8000/api/v1/user/login)

**Request Verification Token(Email verification/ Forgot password)**  
Method : POST  
Param: email, sector("email-verification" / "forgot-password")
[http://localhost:8000/api/v1/auth/request-token](http://localhost:8000/api/v1/auth/request-token)

**Email Verification**  
Method : GET                                                  
[http://localhost:8000/api/v1/auth/{token}/verify/{id}](http://localhost:8000/api/v1/auth/{token}/verify/{id})

**Change old password**  
Method : POST                                                 
Param: id, token, password                                                   
[http://localhost:8000/api/v1/auth/change-password](http://localhost:8000/api/v1/auth/change-password)

**Get all country**  
Method : GET                                                        
Param:                                                           
[http://localhost:8000/api/v1/country/get-country](http://localhost:8000/api/v1/country/get-country)

**Get all city of selected country**  
Method : POST                                     
Param: country_id                                
[http://localhost:8000/api/v1/city/get-city](http://localhost:8000/api/v1/city/get-city)
