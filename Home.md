# Documentation RESTFULL API v1
* **POST /api/v1/users/register : for register user** _(this endpoint for create new user)_

* **POST /api/v1/users/login : for login user** _(if user data is correct, it will return token)_

* **POST /api/v1/users/reflections : for create data user** _(in headers.authorization user must input token for create new data reflection)_

* **GET /api/v1/users/reflections : for get data user** _(if user have data reflection, it will return it)_

* **PUT /api/v1/users/reflections/:id : for edit data user** _(if you have token in headers.authorization, to change data reflection user must input reflectionid in parameters)_

* **DELETE /api/v1/users/reflections/:id : for delete data user**  _(if you have token in headers.authorization, to delete data reflection user must input reflectionid in parameters)_