One of the most powerful tools you can take advantage of with **Rezolve Inside™ SDK** is **Location Triggers**. It keeps a reference of the user's location, and through a decision making mechanism it sends unobtrusive **Push Notifications** at the right time, thus enticing customers into an action when it is deemed proper.

## Initialising
The entry point of **Location Triggers** is run once, in order to inform the backend about the user's essential information - it is done automatically after **RxpSDK** is initialized (More on RxpSdk here[Add link]).
You can run checkIn Yourself by using
```Java
APIResult<String> checkInApiResult = RXPClientProvider.client.checkIn(pushToken);
if (checkInApiResult instanceof APIResult.Success){
    //handle successful check in
    String accessToken = ((APIResult.Success<String>) checkInApiResult).getResult();
} else {
    //handle error
}
```

## Getting available Interest Tags
With the current user already in `check-in` state, as seen in the previous section, we can now fetch the state of the user's Interest Tags. An array of `RXPTag` models will be provided as a response to this request, indicating the following parameters for each item:
* `tagId` A unique identifier for this item
* `name` Descriptive name of the Interest Tag
* `state` Indicates whether the Tag is `"UNDEFINED"`, `"ENABLED"` or `"DISABLED"` for this user
Tags are accessible in two ways:
* By `TagsListWorker` with `RXPDatabase` (currently only with Kotlin support - WIP: adding getting tags from db as LiveData)
```Kotlin
RxpSdkProvider.sdk.runTagsListWorkerOnce();
val tags = RXPDatabaseProvider.database.tagDAO().getTags();
```
* By executing `RXPClientInterface.listTags()`