## Guest User Registration
* You can use RuaManager (currently in V2 RuaManager - needs to be moved to SDK RuaManager)
```Java
ruaManager.guestRegister(new RuaGuestRegisterCallback() {
    @Override
    public void onGuestRegisterSuccess(@NonNull UserResponse userResponse) {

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
-H x-rezolve-partner-apikey: your-api-key
-H authorization: Bearer signed-jwt
-d {
}

Responses:

201 OK
{
  "partner_id": "4",
  "entity_id": "d89d-d34fd-fddf45g8xc7-x8c7fddg"
}
```

## Guest User Login
* You can use RuaManager (currently in V2 RuaManager - needs to be moved to SDK RuaManager)
```Java
ruaManager.guestLogin(entityID, new RuaGuestLoginCallback() {
    @Override
    public void onGuestLoginSuccess(@NonNull UserResponse userResponse, @NonNull String s) {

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
-H x-rezolve-partner-apikey: your-api-key
-H authorization: Bearer signed-jwt
-d {
    "deviceId": deviceId,
    "entityId": entityId
}

Responses:

201 OK
{
  "partner_id": "4",
  "entity_id": "d89d-d34fd-fddf45g8xc7-x8c7fddg"
}
```

## Guest User Upgrade
```Java
```