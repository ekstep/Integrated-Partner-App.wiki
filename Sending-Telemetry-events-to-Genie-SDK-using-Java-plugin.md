# Add dependencies to include Genie integration libraries:

```java 
compile "org.ekstep.genieservices:genie-integration:1.0.496@aar"
compile "org.ekstep.genieservices:commons:1.0.496@jar"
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
Add more data on TelemetryResponse class here
