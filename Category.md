# Navigation

* [Get category](https://github.com/crazysparrow69/tododoo_backend/wiki/Category#get-categoryid)
* [Get all categories](https://github.com/crazysparrow69/tododoo_backend/wiki/Category#get-category)
* [Create category](https://github.com/crazysparrow69/tododoo_backend/wiki/Category#post-category)
* [Update category](https://github.com/crazysparrow69/tododoo_backend/wiki/Category#patch-categoryid)
* [Delete category](https://github.com/crazysparrow69/tododoo_backend/wiki/Category#delete-categoryid)

## GET /category/:id
### Authorization
```Bearer <JWT AccessToken>```
### Response body
```
{
  "_id": ObjectId,
  "title": string,
  "color": string,
  "userId": ObjectId{ref: User}
}
```
### Expected exceptions
```
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
404 {
  "message": "Category not found",
  "error": "Not Found",
  "statusCode": 404
}
```


***


## GET /category
### Authorization
```Bearer <JWT AccessToken>```
### Response body
```
{
  "_id": ObjectId,
  "title": string,
  "color": string,
  "userId": ObjectId{ref: User}
}[]
```
### Expected exceptions
```
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
```


***


## POST /category
### Authorization
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    title: string,
    color: string
  }
} 
```
### Response body
```
{
  "title": string,
  "color": string,
  "userId": ObjectId{ref: User},
  "_id": ObjectId
}
```
### Expected exceptions
```
400 {
  "message": [
    "title must be longer than or equal to 3 characters",
    "title must be a string",
    "color must be longer than or equal to 3 characters",
    "color must be a string"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "title must be shorter than or equal to 20 characters",
    "color must be shorter than or equal to 20 characters"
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


## PATCH /category/:id
### Authorization
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    title: string,
    color: string
  }
} 
```
### Response body
```
{
  "title": string,
  "color": string,
  "userId": ObjectId{ref: User},
  "_id": ObjectId
}
```
### Expected exceptions
```
400 {
  "message": [
    "title must be longer than or equal to 3 characters",
    "color must be longer than or equal to 3 characters"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
400 {
  "message": [
    "title must be shorter than or equal to 20 characters",
    "color must be shorter than or equal to 20 characters"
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


## DELETE /category/:id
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