User can browse the app/use endpoints from Rezolve API without fully signing up and signing in. To achive that guest register and login are used. For all the other api calls entityId(sdkEntity) is needed. It can be aquired by registering guest user which will return the sdkEntity in response

## Guest User Registration
* You can use RuaManager (currently in V2 RuaManager - needs to be moved to SDK RuaManager)
```Java
ruaManager.guestRegister(new RuaGuestRegisterCallback() {
    @Override
    public void onGuestRegisterSuccess(@NonNull UserResponse userResponse) {
        userResponse.getSdkEntity();
    }

    @Override
    public void onError(@NonNull RezolveError rezolveError) {
        //Handle error
    }
});
```
* or You can call the endpoint directly
```js
POST: https://core.sbx.eu.rezolve.com/api/v2/authentication/register/guest
-H content-type: application/json
-d {
}

Responses:

200 OK
{
  "id": 100,
  "username": "ab0ed6e0-1022-4c47-83e9-d69af0311540",
  "firstName": null,
  "lastName": null,
  "email": "",
  "phone": "",
  "language": "en",
  "sdkEntity": "ab0ed6e0-1022-4c47-83e9-d69af0311540",
  "sdkPartner": "2",
  "createdAt": "2022-04-13T12:26:48.418",
  "updatedAt": "2022-04-13T12:26:48.418",
  "enabled": true,
  "partnerId": "2",
  "timesLoggedIn": null,
  "roles": [
    {
      "role": "ROLE_USER"
    }
  ],
  "guest": true,
  "accountNonExpired": true,
  "accountNonLocked": true,
  "credentialsNonExpired": true,
  "timezone": "GMT"
}
```

## Guest User Login
Apart from registering also login is needed to get authorization token which is returned on succesful login.

* You can use RuaManager (currently in V2 RuaManager - needs to be moved to SDK RuaManager)
```Java
ruaManager.guestLogin(entityID, new RuaGuestLoginCallback() {
    @Override
    public void onGuestLoginSuccess(@NonNull UserResponse userResponse, @NonNull String authToken) {
        userResponse.getSdkEntity();
    }

    @Override
    public void onError(@NonNull RezolveError rezolveError) {
        //Handle error
    }
});
```
* or You can call the endpoint directly
```js
POST: https://core.sbx.eu.rezolve.com/api/v2/authentication/login/guest
-H content-type: application/json
-H authorization: Bearer signed-jwt
-d {
    "deviceId": deviceId,
    "entityId": entityId
}

Responses:

200 OK
{
  "id": 100,
  "username": "ab0ed6e0-1022-4c47-83e9-d69af0311540",
  "firstName": null,
  "lastName": null,
  "email": "",
  "phone": "",
  "language": "en",
  "sdkEntity": "ab0ed6e0-1022-4c47-83e9-d69af0311540",
  "sdkPartner": "2",
  "createdAt": "2022-04-13T12:26:48.418",
  "updatedAt": "2022-04-13T12:26:48.418",
  "enabled": true,
  "partnerId": "2",
  "timesLoggedIn": 1,
  "roles": [
    {
      "role": "ROLE_USER"
    }
  ],
  "guest": true,
  "accountNonExpired": true,
  "credentialsNonExpired": true,
  "accountNonLocked": true,
  "timezone": "GMT"
}
```
Authorization token is returned in response header - "Authorization"

## Guest User Upgrade
```Java
```