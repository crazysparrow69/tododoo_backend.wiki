# Navigation

* [Get user by id](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#get-useruserid)
* [Get all users](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#get-user)
* [Create user](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#post-user)
* [Update user](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#patch-useruserid)
* [Delete user](https://github.com/crazysparrow69/ToDoList_BackEnd/wiki/User#delete-useruserid)

## GET /user:userId
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
  params: {
    id: string,
  }
} 
```
### Response body
```
{
  _id: string,
  username: string,
  email: string,
}
```
### Expected exceptions
```
403 {message: "No access"}
404 {message: "Could not find"}
500 {message: "Internal server error"}
```
***


## GET /user
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{} 
```
### Response body
```
{
  _id: string,
  username: string,
  email: string,
  createdat: string,
  updatedAt: string,
}[]
```
### Expected exceptions
```
500 {message: "Internal server error"}
```


***


## POST /user
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    email: string,
    login: string,
    firstPass: string,
  }
} 
```
### Response body
```
{
  _id: string,
  username: string,
  email: string,
}
```
### Expected exceptions
```
400 {message: "Incorrect data", errors: string[]}
400 {message: "You already have account"}
500 {message: "Internal server error"}
```


***


## PATCH /user:userId
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 params: {
    id: string
  },

 body: {
    email?: string,
    login?: string,
    password?: string,
  }
} 
```
### Response body
```
{
 message: "Success"
}
```
### Expected exceptions
```
400 {message: "Incorrect data", errors: string[]}
404 {message: "Could not find"}
500 {message: "Internal server error"}
```


***


## DELETE /user:userId
### Authorisation
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 params: {
    id: string
  },
} 
```
### Response body
```
{
  message: "Success"
}
```
### Expected exceptions
```
404 {message: "Could not find"}
500 {message: "Internal server error"}
```
