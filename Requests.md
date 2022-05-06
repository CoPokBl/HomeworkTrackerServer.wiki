# Homework Tracker API Requests

## Format
These requests will be written in this way (click words for info on that subject):  
> [VERB](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)  /path/to/resource  HTTP/1.1  
> [Header1: HeaderValue](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)  
> [Header2: HeaderValue](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)  
> [Header3: HeaderValue](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)  
>   
> Request Body  

Things that you need to replace with your own values with have '%' symbols around them (Eg. %username%)

***

## Options
All valid paths support an OPTIONS request

### Register
This request creates an account on the server

> POST /api/users  HTTP/1.1  
> Authorization: Basic %credentials%

%credentials% should be replaced with the registration details in the format ``username:password`` encoded in base64  

**Responses:**  
[201 Created](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201): Registration was successful  
[409 Conflict](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409): Username is taken  

***

### Get Authentication Token (Login)
This request obtains a bearer token which is used to perform all other requests

> GET /auth HTTP/1.1  
> Authorization: Basic %credentials%

%credentials% should be replaced with the login details in the format ``username:password`` encoded in base64  

**Responses:**  
[200 Ok](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Login was successful and the response body will contain the bearer token  
[401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): The provided credentials were invalid  

***

### Get Tasks
This requests gets all of a users tasks

> GET /api/tasks HTTP/1.1  
> Authorization: Bearer %token%

%token% should be replaced will the bearer token obtained from sending a [login request](https://github.com/CoPokBl/HomeworkTrackerServer/wiki/_new#get-authentication-token-login)  

**Responses:**  
[200 Ok](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Request was successful and the body will contain a JSON list containing all of the users tasks  
[401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): The provided token was invalid  

***

### Get Task
Gets a specific task

> GET /api/tasks/%task_id% HTTP/1.1  
> Authorization: Bearer %token%

%token% should be replaced will the bearer token obtained from sending a [login request](https://github.com/CoPokBl/HomeworkTrackerServer/wiki/_new#get-authentication-token-login)  

%task_id% should be replaced with the id of the task you would like to get.

**Responses:**  
[200 Ok](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Request was successful and the response body will contain the JSON of the requested task  
[204 No Content](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204): The requested task doesn't exist  
[401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): The provided token was invalid  

***

### Put Task
Creates a task or overwrites an existing task

> PUT /api/tasks HTTP/1.1  
> Authorization: Bearer %token%
> 
> %task_json%

%token% should be replaced will the bearer token obtained from sending a [login request](https://github.com/CoPokBl/HomeworkTrackerServer/wiki/_new#get-authentication-token-login)  

%task_json% should be replaced with a JSON object of a task. To overwrite a task add the `id` key with a value of the task you want to overwrite's id to the JSON  

**Responses:**  
[201 Created](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201): Request was successful and the task was created/overwritten  
[400 Bad Request](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400): Some of the information you submited was rejected, the response body will contain information regarding what went wrong  
[401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): The provided token was invalid  

***

### Delete Task
Deletes the specified task

> DELETE /api/tasks/%task_id% HTTP/1.1  
> Authorization: Bearer %token%

%token% should be replaced will the bearer token obtained from sending a [login request](https://github.com/CoPokBl/HomeworkTrackerServer/wiki/_new#get-authentication-token-login)  

%task_id% should be replaced by the id of the task you would like to delete    

**Responses:**  
[204 No Content](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201): Request was successful and the task was deleted  
[404 Not Found](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400): The specified task was not found  
[401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): The provided token was invalid  
[403 Forbidden](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403): You don't have permission to access that task  

***

### Patch Task
Edits the specified task

> PATCH /api/tasks/%task_id% HTTP/1.1  
> Authorization: Bearer %token%
> 
> %patch_data%

%token% should be replaced will the bearer token obtained from sending a [login request](https://github.com/CoPokBl/HomeworkTrackerServer/wiki/_new#get-authentication-token-login)  

%patch_data% should be replaced by instructions on how to modify the data. Example: `[{"op":"replace", "path":"class", "value":"New class name"}]`, in this example the class value of the task will be modified to be `New class name`  

**Responses:**  
[200 Ok](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Request was successful and the task was edited  
[404 Not Found](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404): The specified task was not found  
[400 Bad Request](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400): Some of the information you submited was rejected, the response body will contain information regarding what went wrong  
[401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): The provided token was invalid  
[403 Forbidden](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403): You don't have permission to access that task  

***

### Get User By Name
Gets the JSON data for a user from their username (you must have a valid token for that user still)

> GET /api/users?username=%username% HTTP/1.1  
> Authorization: Bearer %token%

%token% should be replaced will the bearer token obtained from sending a [login request](https://github.com/CoPokBl/HomeworkTrackerServer/wiki/_new#get-authentication-token-login)  

%username% should be replaced with the username of the user you wish to get information from, you **MUST** have a valid authentication token for that user  

**Responses:**  
[200 Ok](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Request was successful and the response body will contain the JSON user object that was requested  
[204 No Content](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204): The specified user was not found  
[401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): The provided token was invalid or you don't have access to that user  

***

### Delete User
Deletes the specified user

> DELETE /api/tasks/%user_id% HTTP/1.1  
> Authorization: Bearer %token%

%token% should be replaced will the bearer token obtained from sending a [login request](https://github.com/CoPokBl/HomeworkTrackerServer/wiki/_new#get-authentication-token-login)  

%user_id% should be replaced with the id of the user who the bearer token belongs to  

**Responses:**  
[200 No Content](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Request was successful and the task was edited  
[401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): The provided token was invalid  

***

### Patch User
Edits the specified user

> PATCH /api/tasks/%user_id% HTTP/1.1  
> Authorization: Bearer %token%
> 
> %patch_data%

%token% should be replaced will the bearer token obtained from sending a [login request](https://github.com/CoPokBl/HomeworkTrackerServer/wiki/_new#get-authentication-token-login)  

%user_id% should be replaced with the id of the user who the bearer token belongs to  

%patch_data% should be replaced by instructions on how to modify the data. Example: `[{"op":"replace", "path":"username", "value":"myFancyNewUsername"}]`, in this example the username of the user will be modified to be `myFancyNewUsername`  

**Responses:**  
[200 Ok](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Request was successful and the user details were edited  
[409 Conflict](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409): The specified username is taken  
[400 Bad Request](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400): The patch data is invalid  
[401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): The provided token was invalid  

***
