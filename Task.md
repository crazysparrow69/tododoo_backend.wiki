# Navigation

* [Get task](https://github.com/crazysparrow69/tododoo_backend/wiki/Task#get-taskid)
* [Get all tasks](https://github.com/crazysparrow69/tododoo_backend/wiki/Task#get-task)
* [Create task](https://github.com/crazysparrow69/tododoo_backend/wiki/Task#post-task)
* [Update task](https://github.com/crazysparrow69/tododoo_backend/wiki/Task#patch-taskid)
* [Delete task](https://github.com/crazysparrow69/tododoo_backend/wiki/Task#delete-taskid)
* [Get statistics](https://github.com/crazysparrow69/tododoo_backend/wiki/Task#post-taskstats)

## GET /task/:id
### Authorization
```Bearer <JWT AccessToken>```
### Response body
```
{
  _id: ObjectId,
  title: string,
  description: string,
  categories: ObjectId{ref: Category}[],
  isCompleted: boolean,
  dateOfCompletion: Date | null,
  links: string[],
  deadline: Date | null,
  subtasks: ObjectId{ref: Subtask}[],
  userId: ObjectId{ref: User},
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
404 {
  "message": "Task not found",
  "error": "Not Found",
  "statusCode": 404
}
```


***


## GET /task
### Authorization
```Bearer <JWT AccessToken>```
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
  userId: ObjectId{ref: User},
  createdAt: Date,
  updatedAt: Date,
  subtasks?: ObjectId{ref: Subtask}[],
  taskId?: ObjectId{ref: Task},
  assigneeId?: ObjectId{ref: User},
  rejected?: boolean,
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


## POST /task
### Authorization
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    title: string,
    description: string,
    categories?: ObjectId{ref: Category}[],
    isCompleted?: boolean,
    links?: string[],
    deadline?: Date | null
  }
} 
```
### Response body
```
{
  title: string,
  description: string,
  categories: Category[],
  isCompleted: boolean,
  dateOfCompletion: Date | null,
  links: string[],
  deadline: Date | null,
  subtasks: ObjectId{ref: Subtask}[],
  userId: ObjectId{ref: User},
  _id: ObjectId,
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


## PATCH /task/:id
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
  subtasks: ObjectId{ref: Subtask}[],
  userId: ObjectId{ref: User},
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


## DELETE /task/:id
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


***


## POST /task/stats
### Authorization
```Bearer <JWT AccessToken>```
### Response
```
{
  date: Date,
  counter: number
}[10]
```
### Expected exceptions
```
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
```