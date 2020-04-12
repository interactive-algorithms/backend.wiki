# Routes
## User routes
### Create a new user
POST /user/signup
```JSON
{
   "email" : "string",
   "username": "string",
   "password" : "string"
}
```
TODO error response

### login a user, get id token back. 
POST /user/login
```JSON
{
   "email" : "string",
   "password" : "string"
}
```
TODO error response

## Article routes
### GET's the content of the article
GET /articles/:articleId

### GET metadata for all articles
GET /articles

TODO error response
### POST a new chat messages
POST /articles/:articleId/:section/chat
```JSON
{
    "messages" : "string"
}
```
TODO error response