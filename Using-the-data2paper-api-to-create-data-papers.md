1. Register as a new user

2. Authenticate using the api and if successful you will be given a json web token
    ```
    POST to https://demo.data2paper.org/api/authenticate
    PARAMS: email and password
    ```
    If authenticated successfully will receive 200 OK and the body will contain the token
    ```
    {
    "auth_token": "some_long_jwt_auth_token_string_returned_on_successful_authentication"
    }
    ````

3. Add dataset to data2paper
   ```
   POST to https://demo.data2paper.org/api/data_paper
   PARAMS: doi and orcid
   Header: Authorization = JWT some_long_jwt_auth_token_string_returned_on_successful_authentication
   ```
   If the dataset was imported successfully to create a data paper, should receive a 201 response with  location header containing the url of the data paper record created. The body of the response has the metadata associated with the data paper
   ```
   Response: 201
   Header: location = http://demo.data2paper.org/concern/data_papers/79407x16z?locale=en
   ```

### Try API methods in Postman

An example [postman collection is added to the docs](https://github.com/anusharanganathan/data2paper/blob/master/docs/Data2paper.api.postman_collection.json) to try these two commands in postman