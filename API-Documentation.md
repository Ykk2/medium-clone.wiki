## USER

### Get current User

* Require Authentication:
* Request
  * Method: GET
  * URL: 
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Log in a User

* Require Authentication:
* Request
  * Method: POST
  * URL: 
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Sign in a User

* Require Authentication:
* Request
  * Method: POST
  * URL: 
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
   
### Update user

* Require Authentication:
* Request
  * Method: PUT
  * URL: 
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Delete user

* Require Authentication:
* Request
  * Method: DELETE
  * URL: 
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
## STORY

### Get all stories

* Require Authentication:
* Request
  * Method: GET
  * URL: /api/stories/all
  * Headers:
    * Content-Type: application/json
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
    "Stories": [
        {
            "Story" : {
                "UserId" : 1,
                "Story": "Story Body Goes Here",
                "Tag": "Education",
                "Title": "Story Title goes here",
                "Image": "url",
                "createdAt": "mm/dd/yyyy",
            },
            "User": {
                "userId": 1,
                "firstName": "John",
                "lastName": "Doe",
                "profileImage": "url"
            }
        }
    ]
} 
```

### Get all stories by current user

* Require Authentication:
* Request
  * Method: GET
  * URL: /api/stories/:username
  * Headers:
    * Content-Type: application/json
  * Body: 

```json

    
```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

```json

{
    "Stories": [
        {
            "Story" : {
                "UserId" : 1,
                "Story": "Story Body Goes Here",
                "Tag": "Education",
                "Title": "Story Title goes here",
                "Image": "url",
                "createdAt": "mm/dd/yyyy",
            },

            "Responses": {
                "totalResponses": 10
            },

            "Claps" : {
                "totalClaps": 10
            }
        }
    ]
}

```
 
### Get all stories by authors the user is following

* Require Authentication:
* Request
  * Method: GET
  * URL: /api/stories/:userId/following
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Get all stories by tag

* Require Authentication:
* Request
  * Method: GET
  * URL: /api/stories/:tag
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Get story by id

* Require Authentication:
* Request
  * Method: GET
  * URL: /api/stories/:storyId
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Get top 6 stories by number of claps

* Require Authentication:
* Request
  * Method: GET
  * URL: /api/stories/trending
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Create a new story

* Require Authentication:
* Request
  * Method: POST
  * URL: /api/stories/new
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Update story by story id

* Require Authentication:
* Request
  * Method: PUT
  * URL: /api/stories/:storyId
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Delete story

* Require Authentication:
* Request
  * Method: DELETE
  * URL: /api/stories/:storyId
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 

## RESPONSES

### Get all responses by story id

* Require Authentication:
* Request
  * Method: GET
  * URL: /api/responses/:storyId
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```

### Get all responses by user id

* Require Authentication:
* Request
  * Method: GET
  * URL: /api/responses/:userId
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```

### Create a response by story id

* Require Authentication:
* Request
  * Method: POST
  * URL: /api/responses/:storyId
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```

### Update a response by response id

* Require Authentication:
* Request
  * Method: PUT
  * URL: /api/responses/:responseId
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Delete response

* Require Authentication:
* Request
  * Method: DELETE
  * URL: /api/responses/:storyId
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 

## Follows

### Add new follows by user id

* Require Authentication:
* Request
  * Method: POST
  * URL: /api/:userId/following
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Update follows by user id

* Require Authentication:
* Request
  * Method: PUT
  * URL: /api/:userId/following
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 

## Claps

### Add claps by story id and user id

* Require Authentication:
* Request
  * Method: POST
  * URL: /api/claps/:storyId
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Add claps by response id and user id

* Require Authentication:
* Request
  * Method: POST
  * URL: /api/claps/:responseId
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Delete claps by story id and user id

* Require Authentication:
* Request
  * Method: PUT
  * URL: /api/claps/:storyId
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 
### Delete claps by response id and user id

* Require Authentication:
* Request
  * Method: PUT
  * URL: /api/claps/:userId
  * Body: 

    ```json
    ```
 
* Successful Response
  * Status Code: 
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    ```
 

