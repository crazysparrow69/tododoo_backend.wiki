# Navigation

* [Create subtask](https://github.com/crazysparrow69/tododoo_backend/wiki/Subtask#post-taskidsubtask)
* [Update subtask](https://github.com/crazysparrow69/tododoo_backend/wiki/Subtask#patch-tasksubtaskid)
* [Delete subtask](https://github.com/crazysparrow69/tododoo_backend/wiki/Subtask#delete-tasksubtaskid)

## POST /task/:id/subtask
### Authorization
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    title: string,
    description: string,
    assigneeId: ObjectId{ref: User},
    isCompleted?: boolean,
    links?: string[],
    deadline?: Date | null
  }
} 
```
### Response body
```
201 Created
```
### Expected exceptions
```
400 {
  "message": [
    "title must be a string",
    "title must be longer than or equal to 3 characters",
    "description must be a string",
    "description must be longer than or equal to 3 characters",
    "assigneeId must be a string",
    "isCompleted must be a boolean value",
    "links must be an array",
    "deadline must be a Date instance"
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


## PATCH /task/subtask/:id
### Authorization
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    title?: string,
    description?: string,
    categories?: ObjectId{ref: Category}[],
    isCompleted?: boolean,
    links?: string[],
    rejected?: boolean,
    deadline?: Date | null
  }
}  
```
### Response body
```
{
  _id: ObjectId,
  title: string,
  description: string,
  categories: Category[],
  isCompleted: boolean,
  dateOfCompletion: Date | null,
  links: string[],
  deadline: Date | null,
  rejected: boolean,
  userId: ObjectId{ref: User},
  taskId: ObjectId{ref: Task},
  assigneeId: ObjectId{ref: User},
  createdAt: Date,
  updatedAt: Date
}
```
### Expected exceptions
```
400 {
  "message": [
    "title must be a string",
    "title must be longer than or equal to 3 characters",
    "description must be a string",
    "description must be longer than or equal to 3 characters",
    "categories must be an array",
    "isCompleted must be a boolean value",
    "links must be an array",
    "rejected must be a boolean value",
    "deadline must be a Date instance"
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


## DELETE /task/subtask/:id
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