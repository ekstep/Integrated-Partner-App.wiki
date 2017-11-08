
# Integrated Partner App  

IPA is a combination of Genie and Partner Apps. Reason to build an IPA is to avoid two apps used by the Partner for their assessment and other works. 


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


## Download Student Data from Google Excel

Enable Google Drive and Sheets API from [https://developer.google.com](https://developer.google.com) 

Follow the quick start in Page for Sheets API and Drive API: [https://developers.google.com/sheets/api/quickstart/android](https://developers.google.com/sheets/api/quickstart/android)

[https://developers.google.com/drive/android/get-started](https://developers.google.com/drive/android/get-started)



