# Add dependencies to include Genie integration libraries:

```java 
compile "org.ekstep.genieservices:genie-integration:1.0.526@aar"
compile "org.ekstep.genieservices:commons:1.0.526@jar"
```

# Create a Cordova Plugin class:
```java
public class GenieSDKPlugin extends CordovaPlugin {
     //your code here    
}
```
 # Override the execute Method in the cordova Plugin:

```java
public boolean execute(final String action, JSONArray args, CallbackContext callbackContext) throws JSONException {
    // your code here.
    return false
}
```

# Initialize Genie SDK:

Initialize the Genie SDK in before using any Genie API. 

```java
    GenieSDK genieSdk = GenieSDK.init(activity, appQualifier);
```
`appQualifier` is the Authority which used to interact with particular GenieSDK content provider, More about [Authority](http://developer.android.com/guide/topics/providers/content-provider-creating.html#ContentURI)

```java 
appQualifier = args.getString(0);
```

# Send Telemetry Data to Genie services: 

Sending the Telemetry to Genie-SDK using the Telemetry Service provided by the Genie-SDK.

Initializing the Telemetry Service through Genie-SDK.

```java
TelemetryService telemetryService;
if (null == telemetryService) {
 	if (null != activity) {
        telemetryService = genieSdk.getTelemetryService();
   }
}
```

Sending the Telemetry events to Genie-SDK:

```java
    telemetryService.saveTelemetryEvent(data, new TelemetryResponse(callbackContext));
 }
 ```
`callbackContext` has `success` and `error` methods which are called when function finishes successfully or in case on any error.
In case of success, Telemetry Response class calls `callbackContext.success` with the result message or in case of error it calls `callbackContext.error` with the error message.

```java
@Override
    public void onSuccess(GenieResponse response) {
        // your code here
        callbackContext.success(result message);
    }

    @Override
    public void onError(GenieResponse response) {
       //your code here
        callbackContext.error(error message);
    }
```
