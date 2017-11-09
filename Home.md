
# Integrated Partner App  

IPA is a combination of Genie and Partner Apps. Reason to build an IPA is to avoid two apps used by the Partner for their assessment and other works.

## How to build and run the app

* Set the [application id](https://developer.android.com/studio/build/application-id.html) value in `appId` variable in root [build.gradle](https://github.com/ekstep/Integrated-Partner-App/blob/master/build.gradle#L12).
* Open [authorites.xml](https://github.com/ekstep/Integrated-Partner-App/blob/master/partnerapp/src/main/res/values/authorities.xml) and replace `YOUR_APP_ID` with your applicationId. For example applicaitonId is "org.ekstep.ipa". then

```xml
<resources xmlns:tools="http://schemas.android.com/tools" tools:ignore="MissingTranslation">
    <string name="authority_profiles">org.ekstep.ipa.profiles</string>
    <string name="authority_telemetry">org.ekstep.ipa.telemetry</string>
    <string name="authority_partner">org.ekstep.ipa.partner</string>
    <string name="authority_content">org.ekstep.ipa.content</string>
    <string name="authority_summarizer">org.ekstep.ipa.summarizer</string>
</resources>
```
* App download the student data from the Google Sheets. Please follow the link for Sample Sheets format 
[Sample Data](https://docs.google.com/spreadsheets/d/1syYARKCZp96BAxR-vOtKw810r7kVx8BcizXCs6tEHWk/edit?usp=sharing). 
* Create a Project in Google Console the App and Enable Google Drive & Sheets API. 
Follow these guides for more Information

[Sheets API](https://developers.google.com/sheets/api/quickstart/android )
[Drive API](https://developers.google.com/drive/android/get-started)



## Partner Configuration file
The configuration file contains the information need by the Partner Apps. You'll find `partner_config.json` files under `partnerapp/src/main/res/raw` path in the app

**partner.id** - Id used by the Partner.  
**partner.public_key** - Public Key used by Genie SDK for encrypting the Private data.  
**partner.channel** - List of the channel used as a filter for display, search content.  
**partner.audience** - It'll take two possible values like `learner` and `instructor`.    
**partner.language** - Set the display language in the Application.   
**partner.tag** - Create Program Tag using the given information from the array list.
 

```json
{
  "partner": {
    "id": "org.ekstep.ipa.sample",  
    "public_key": "PUBLIC_KEY",  
    "channel": [    
      "channel"
    ],
    "audience": [ 
      "learner"
    ],
    "language": "en",  
    "tag": [       
      {
        "name": "name",
        "desc": "desc",
        "startDate": "2017-05-16",
        "endDate": "2017-05-26"
      }
    ]
  }
}
```

## Register Partner 
First, we need to Register the Partner before Create Child or Playing Genie  

```java
PartnerConfig partnerConfig = PartnerApp.getInstance().getPartnerConfig();

if (partnerConfig == null) {
    return;
}
IPartnerService partnerService = CoreApplication.getGenieSdkInstance().getPartnerService();

String partnerId = partnerConfig.getPartner().getId();
String publicKey = partnerConfig.getPartner().getPublicKey();


PartnerData partnerData = new PartnerData(null, null, partnerId, null, publicKey);
GenieResponse<Void> response = partnerService.registerPartner(partnerData);

if (response != null) {
    if (response.getStatus()) {
        LogUtil.i(TAG, "Response Success");
    } else {
        LogUtil.d(TAG, "Response Error  " + response.getError());
    }
}
```

## Create Genie Child & Private Data

Using the Profile Object we can create a Genie child   

```java
String handle = "handle";
Profile profile = new Profile(handle, "Avatar","en");

GenieResponse<Profile> profileGenieResponse = GenieService.getService().getUserService()
        .createUserProfile(profile);

if (profileGenieResponse != null && profileGenieResponse.getResult() != null) {
    String uid = profileGenieResponse.getResult().getUid();
    student.setUid(uid);
    PartnerConfig partnerConfig = CoreApplication.getInstance().getPartnerConfig();
    Partner partner = partnerConfig.getPartner();

    PartnerData partnerData = new PartnerData(null, null, partner.getId(),
            GsonUtil.toJson(“private_data”), partner.getPublicKey());
    GenieService.getService().getPartnerService().sendData(partnerData);
}
```


## Launch Genie Components

```java
UserService mUserService = GenieService.getAsyncService().getUserService();
String uid = "" // UID of the child
mUserService.setCurrentUser(uid, new IResponseHandler<Void>() {
    @Override
    public void onSuccess(GenieResponse<Void> genieResponse) {
        Intent intent = new Intent(getActivity(), org.ekstep.genie.ui.landing.LandingActivity.class);
        startActivity(intent);
    }

    @Override
    public void onError(GenieResponse<Void> genieResponse) {
        LogUtil.e(TAG, GsonUtil.toJson(genieResponse));
    }
});
```
