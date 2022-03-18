## Getting Act
Getting and posting of acts is handled by sspActManager in the form of SspAct instances.

Acts cannot be fetched in bulk. In order to get an act, proceed by calling sspActManager's getAct method. Required parameters are the act's id, parameter describing the act's image width and SspGetActInterface which is a callback to getAct method.
```Java
sspActManager.getAct(actId, 400, new SspGetActInterface() {
    @Override
    public void onGetActSuccess(SspAct sspAct) {
        Log.d(TAG, "SspAct: " + sspAct.entityToJson());
    }

    @Override
    public void onError(@NonNull RezolveError rezolveError) {
        // Error handling
    }
});
```
## Presenting Act

## Act submission
In order to post an act proceed by calling sspActManager's submitAnswer method, providing the act's id and act data in SspActSubmission format as parameters. Please note that any answers to relevant act questions are a part of the act data in SspActAnswer format.
```Java
sspActManager.submitAnswer(actId, sspActSubmission, new SspSubmitActDataInterface() {
    @Override
    public void onSubmitActDataSuccess(SspActSubmissionResponse sspActSubmissionResponse) {
        // Handle success
    }

    @Override
    public void onError(@NonNull RezolveError rezolveError) {
        // Error handling
    }
});
```
## Act submission hisotry
In order to fetch historical act submissions by the user proceed by calling sspActManager's getActSubmissions method, while providing the entity id as a parameter. The request will return a ActSubmissionHistoryObject instance, while the submitted acts are available by calling getActs method on this object.

Please note that answers in the act data are in SspActAnswer format. Meaning the text of the question is unavailable until the developer fetches the act. To get the question texts, the developer has to call the above-mentioned getAct with an adequate act id.
```Java
sspActManager.getActSubmissions(entityId, new SspGetActSubmissionInterface() {
    @Override
    public void onGetSspActSubmissionsSuccess(ActSubmissionHistoryObject actSubmissionHistoryObject) {
        actSubmissionHistoryObject.getActs();
    }

    @Override
    public void onError(@NonNull RezolveError rezolveError) {
        // Error handling
    }
});
```