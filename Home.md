#Welcome to the cs59project wiki!

## DB Design:



## API Design:
* __Login__
  * __POST URL:__ /api/v1/login
  * __POST Data:__  
  ```json
    {
      "email": "string",
      "pwd": "string"
    }
  ```
  * __Return Data:__
  ```json
    {
      "token": "string",
      "user_id": "string"
    }
  ```

* __Signup__  
  * __POST URL:__ /api/v1/signup 
  * __POST Data:__
  ```json
  {
    "email": "string",
    "pwd": "string",
    "user_id": "string"
  }
  ```
  * __Return Data:__
  ```json  
  {
    "token": "string"
  }
  ```

* __Post a tweet__
  * __POST URL__: /api/v1/p
  * __POST Data__:
  ```json  
  {
    "user_id": "string",
    "token": "string",
    "content": "string"
  }
  ```

* __Get all tweet__
  * __GET URL__: /api/v1/display
  * __Return Data__:
  ```json
  {
    "content": [
                  {
                      "user_id": "string",
                      "content": "string",
                      "time": "string"
                  }
               ]
  }
  ```