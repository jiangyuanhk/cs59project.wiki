#Welcome to the cs59project wiki!

## DB Design:



## API Design:
* __Login__
  * __POST URL:__ /api/v1/login
  * __POST Data:__  
  ```json
    {
      "email": "string",
      "password": "string",
      "userid": "string",
      "token": "0"
    }
  ```
  * __Return Data:__
  ```json
    { 
      "email": "string",
      "password": "string",
      "user_id": "string",
      "token": "string",
    }
  ```

* __Signup__  
  * __POST URL:__ /api/v1/signup 
  * __POST Data:__
  ```json
  {
    "email": "string",
    "password": "string",
    "userid": "string",
    "token": "0"
  }
  ```
  * __Return Data:__
  ```json  
    { 
      "email": "string",
      "password": "string",
      "user_id": "string",
      "token": "string",
    }
  ```

* __Post a tweet__
  * __POST URL__: /api/v1/p
  * __POST Data__:
  ```json  
  {
    "userid": "string",
    "token": "string",
    "content": "string",
    "added":"2013-10-17T09:42:49.007Z"
  }
  ```

* __Get all tweet__
  * __GET URL__: /api/v1/display
  * __Return Data__:
  ```json
  {
    "content": [
                  {
                      "userid": "string",
                      "content": "string",
                      "added": "string"
                  }
               ]
  }
  ```