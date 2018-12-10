### POST /auth/convert_token/
**Body**  
`{"token": "<facebook-access-token>"`  
**returns**  
`{  
    "access_token": "<access_token>",  
    "expires_in": 36000,  
    "token_type": "Bearer",  
    "scope": "read write",  
    "refresh_token": "<refresh_token>"  
}`  

### POST /api/rest-auth/login/

**Body**  
`{ "username": "", "password": "" }`  
**returns:**  
`{ "key": "some-string" }`

### POST /api/rest-auth/logout/

Deletes token  
**Header**   
Authorization: "Token key"

### POST /api/rest-auth/registration/

**Body**  
`{ "username": "", "email": "", "password1": "", "password2": "" }`  
registers and logins user  
  
**returns**  
`{ "key": "some-string" }`

### GET /api/rest-auth/user/

**returns**  
`{ "pk": integer, "username": "", "email": "", "first_name": "", "last_name": "" }`

### PUT /api/rest-auth/user/

**Header**   
Authorization: "Token key"   
**Body**   
`{ "username": "", "first_name": "", "last_name": "" }`

### POST /api/rest-auth/password/change/

**Header**  
Authorization: "Token key"  
**Body**  
`{ "new_password1": "", "new_password2": "" }`  
Returns the success/fail message
Logout all sessions after password change. Need to look into keeping current session after password change.

### POST /rest-auth/facebook/

**Body** (Only one is required, access_token or code)  
`{"access_token", "code"}`  
