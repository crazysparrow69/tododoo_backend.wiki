# Navigation

* [Get avatar](https://github.com/crazysparrow69/tododoo_backend/wiki/Image#get-imageavatar)
* [Create avatar](https://github.com/crazysparrow69/tododoo_backend/wiki/Image#post-imageavatar)

## GET /image/avatar
### Authorization
```Bearer <JWT AccessToken>```
### Response body
```
{
  _id: ObjectId,
  image: string<base64>,
  userId: ObjectId{ref: User}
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


## POST /image/avatar
### Authorization
```Bearer <JWT AccessToken>```
### Request options
``` 
{
 body: {
    image: string
  }
} 
```
### Response body
```
{
  _id: ObjectId,
  image: string<base64>,
  userId: ObjectId{ref: User}
}
```
### Expected exceptions
```
401 {
  "message": "Unauthorized",
  "statusCode": 401
}
```