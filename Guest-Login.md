## Guest User Registration
You can use RuaManager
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

## Guest User Login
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

## Guest User Upgrade
```Java
```