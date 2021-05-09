![Authentication flow with auth0 ](https://imgur.com/a/XzsO30c)

For user authentication, Auth0 is being used.
Auth0 has been configured for a single page application and a custom rule called 'Update user profile in database' has been added to Auth0's authentication pipeline . This rule connects to the MongoDB Atlas server and adds a user to the database. 
Thus when a user sign-ups for the first time a user object will be added to the database as follows, where _id and email is the same as which that for which Auth0 stores for a user 

```
	_id : xxxxx,
        email: xxxxxx,
```

The backend API, http://localhost:3001/api/, has been defined in Auth0 as an API that can be used by the frontend. Thus the frontend application will request an access token from auth0 that will be consumed by the backend. This token will contain information about the user.

See for more details: https://auth0.com/docs/quickstart/spa/react/02-calling-an-api 

The backend then validates this access token using express-jwt middleware and check that for appropriate scopes with the express-jwt-authz middleware.

See for more details:
https://auth0.com/docs/quickstart/backend/nodejs/01-authorization#validate-access-tokens



