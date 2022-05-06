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

### Put Tasks
Creates a task or overwrites an existing task

> PUT /api/tasks HTTP/1.1  
> Authorization: Bearer %token%
> 
> %task_json%

%token% should be replaced will the bearer token obtained from sending a [login request](https://github.com/CoPokBl/HomeworkTrackerServer/wiki/_new#get-authentication-token-login)  

%task_json% should be replaced with a JSON object of a task.

**Responses:**  
[201 Created](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201): Request was successful and the task was created/overwritten  
[401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): The provided token was invalid  

***