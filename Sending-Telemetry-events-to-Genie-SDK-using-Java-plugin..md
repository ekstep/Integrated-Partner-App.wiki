# Add dependencies:

```java 
compile "org.ekstep.genieservices:genie-integration:1.0.496@aar"
compile "org.ekstep.genieservices:commons:1.0.496@jar"
```

# Java Plugin class:
```java
public class GenieServicePlugin extends CordovaPlugin {
     //your code here    
}
```

# Plugin Initialization:

Initialize Plugin using the Cordova Interface and Webview.

```java
public void initialize(CordovaInterface Cordova, CordovaWebView webView) {
    super.initialize(cordova, webView);
}
```

 # Execute Method for Java Plugin:

```java
public boolean execute(final String action, JSONArray args, CallbackContext callbackContext) throws JSONException {
    // your code here.
    return false
}
```

# Initialize Genie SDK:

Initialize the Genie SDK in before using any Genie API. 

```java
if (action.equals("initializeSdk")) {
    String appQualifier = args.getString(0);
    genieSdk = GenieSDK.init(activity, appQualifier);
}

if (null == genieSdk) {
    System.out.println("genie-sdk is not initialized:");
    return false;
}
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
if(action.equals("sendTelemetry")) {
    if (args.length() != 1) {
        callbackContext.error(getErrorJSONObject("INVALID_ACTION", null));
        return false;
    }
    String data = args.getString(0);
    sendTelemetry(data, callbackContext);
 }
 ```

Send Telemetry method:                        

```java                                                                   
private void sendTelemetry(String data, CallbackContext callbackContext) {                
    if (null != data){
        telemetryService.saveTelemetryEvent(data, new TelemetryResponse(callbackContext));
    }      
 }
```