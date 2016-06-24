# Accounts - Authorisation Backend

Handles the entire authorisation backend for the application:-
* Registering users
* Logging in users - A token is given to the logged in user for further requests
* Logging out users
For body of the request, just make an empty request to end point and a response will give the format of body
***

## Registering a user
A token will be given on successful registration
```
    POST /api/accounts/register
```
## Logging In a user
```
    POST /api/accounts/login
```
Send the token in the header
## Logging Out a user
```
    POST /api/accounts/logout
```
Send the token in the header