This is a `Java` library that contains all the inputs and outputs classes used by the backend: it is possibile to programmatically write code that defines the [survey structure ](/IDSIA/adapquest/tree/master/AdapQuestExchange/src/main/java/ch/idsia/adaptive/backend/persistence/external), parse the [responses](/IDSIA/adapquest/tree/master/AdapQuestExchange/src/main/java/ch/idsia/adaptive/backend/persistence/responses) obtained by the backend, or the [requests](/IDSIA/adapquest/tree/master/AdapQuestExchange/src/main/java/ch/idsia/adaptive/backend/persistence/requests).



# Minimal survey structure

An example of how to build the structure is available in the [LanguageTest experiments](/IDSIA/adapquest/blob/dev/AdapQuestExperiments/src/test/java/ch/idsia/adaptive/experiments/language/LanguageTest.java) of the experiments module.

Once built an object of type [SurveyStructure](/IDSIA/adapquest/blob/master/AdapQuestExchange/src/main/java/ch/idsia/adaptive/backend/persistence/external/SurveyStructure.java), it is possible to dump it to a JSON file using an `ObjectMapper`:

```java
SurveyStructure structure = survey.getStructure();
ObjectMapper om = new ObjectMapper();
om.writeValue(new File("adaptive.questionnaire.json"), structure);
```

And [send](/IDSIA/adapquest/blob/master/AdapQuestExperiments/src/main/java/ch/idsia/adaptive/experiments/Tool.java#L204) it to a remote backend.


# Requests and responses

For an example on how to communicate using the library to a remote backend, check the [Tool](IDSIA/adapquest/blob/master/AdapQuestExperiments/src/main/java/ch/idsia/adaptive/experiments/Tool.java) class. This class uses an `HttpClient` object to send and receive data to and from the remote backend.


# Integrated experiments

If you are more interested in run experiments on a local machine, without all the burden from the http calls, it is also possible to integrate the whole backend and use the adaptive engine without the need to use teh exchange library or make requests. 

For an example, check the [AlloyAdaptiveExperimentLocal](/IDSIA/adapquest/blob/dev/AdapQuestExperiments/src/test/java/ch/idsia/adaptive/experiments/alloy/AlloyAdaptiveExperimentLocal.java) class.

*Note: Always consider the [[Adaptive Engine]] when performing the experiments.*