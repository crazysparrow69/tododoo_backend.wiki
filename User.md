# Navigation

* [Get user](https://github.com/crazysparrow69/tododoo_backend/wiki/User#get-userme)
* [Get all users](https://github.com/crazysparrow69/tododoo_backend/wiki/User#get-user)
* [Sign up](https://github.com/crazysparrow69/tododoo_backend/wiki/User#post-usersignup)
* [Sign in](https://github.com/crazysparrow69/tododoo_backend/wiki/User#post-usersignin)
* [Update user](https://github.com/crazysparrow69/tododoo_backend/wiki/User#patch-user)
* [Change password](https://github.com/crazysparrow69/tododoo_backend/wiki/User#post-userpassword)
* [Delete user](https://github.com/crazysparrow69/tododoo_backend/wiki/User#delete-user)

## GET /user/me
### Authorization
```Bearer <JWT AccessToken>```
### Response body
```
{
  _id: ObjectId,
  username: string,
  email: string,
  tasks: Task[],
  categories: Category[],
  avatar: Avatar,
  createdAt: Date,
  updatedAt: Date
}
```
### Expected exceptions
```
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
```


***


## GET /user
### Authorization
```Bearer <JWT AccessToken>```
### Query params
```
{
  username: string,
  page: number,
  limit: number,
}
```
### Response body
```
{
  foundUsers: {
    _id: ObjectId,
    username: string,
    avatar: ObjectId{ref: Avatar},
    createdat: string,
    updatedAt: string
  }[],
  page: number,
  totalPages: number,
}
```
### Expected exceptions
```
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
```


***


## POST /user/signup
### Request options
``` 
{
 body: {
    username: string,
    email: string,
    password: string
  }
} 
```
### Response body
```
{
  token: string
}
```
### Expected exceptions
```
400 {
  "message": "Email already in use",
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "email must be an email"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "password must be longer than or equal to 6 and shorter than or equal to 20 characters",
    "password must be a string"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```


***


## POST /user/signin
### Request options
``` 
{
 body: {
    email: string,
    password: string
  }
} 
```
### Response body
```
{
  token: string
}
```
### Expected exceptions
```
404 {
  "message": "User not found",
  "error": "Not Found",
  "statusCode": 404
}
400 {
  "message": "Invalid password",
  "error": "Bad Request",
  "statusCode": 400
}
```


***


## PATCH /user
### Authorization
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    username?: string,
    email?: string,
  }
}
```
### Response body
```
{
  "_id": ObjectId,
  "username": string,
  "email": string,
  "avatar": ObjectId{ref: Avatar},
  "createdAt": Date,
  "updatedAt": Date
}
```
### Expected exceptions
```
400 {
  "message": [
    "username must be longer than or equal to 3 and shorter than or equal to 20 characters",
    "username must be a string"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "email must be longer than or equal to 1 and shorter than or equal to 100 characters",
    "email must be an email"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
```


***


## POST /user/password
### Authorization
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    oldPassword: string,
    newPassword: string
  }
} 
```
### Response
```
200 Ok
```
### Expected exceptions
```
400 {
  "message": "Old password is invalid",
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "oldPassword must be longer than or equal to 6 characters",
    "oldPassword must be a string",
    "newPassword must be longer than or equal to 6 characters",
    "newPassword must be a string"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "oldPassword must be shorter than or equal to 20 characters",
    "newPassword must be shorter than or equal to 20 characters"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
```


***


## DELETE /user
### Authorization
```Bearer <JWT AccessToken>```
### Response
```
204 No Content
```
### Expected exceptions
```
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
```