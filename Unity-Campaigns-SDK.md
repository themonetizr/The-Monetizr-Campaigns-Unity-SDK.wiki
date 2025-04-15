# SDK Integration Guide


## Before Installation


* This SDK uses embedded Mixpanel and UniWebView assets. If your project or any other third-party plugin also uses these assets, you may run into integration issues which we currently do not support.
* For Unity 2020 onwards: we're using _System.IO.Compression.FileSystem_ in our SDK, but by default it isn't included. Before you start, please create a “_csc.rsp_” file in the root of the Assets folder containing this line of code:

```
-r:System.IO.Compression.FileSystem.dll
```

***


## Obtaining the SDK


First, get the latest Monetizr SDK release at our GitHub Releases page.

Now, you have 3 options to import it into your Unity project:

* Locally clone the SDK repository, then head to the **Package Manager -> Plus Icon -> Add package from disk**, and finally find the cloned SDK’s folder;
* Download the SDK and copy the _/Assets/MonetizrCampaigns_ folder into your project’s Assets folder;
* Create a symlink to the _/Assets/MonetizrCampaigns_ to your project’s Assets folder:

On Mac, using ln command in the console:

```
ln -s [full path to CampaignsSDK]/The-Monetizr-Campaigns-Unity-SDK/Assets/MonetizrCampaigns[full path to your project]/Assets/MonetizrCampaigns
```

On Windows, using mklink command:

```
mklink /D [full path to your project]\Assets\MonetizrCampaigns [full path to CampaignsSDK]\The-Monetizr-Campaigns-Unity-SDK\Assets\MonetizrCampaigns
```

***


## Integrating the SDK


The very first thing to do after the SDK has been imported is to provide the project’s credentials in the Settings Menu by navigating to P**roject Settings -> Monetizr** and filling the Bundle ID and API Key fields according to each supported platform.

![MonetizrSettingsMenu](https://github.com/user-attachments/assets/ab5cef01-f016-4836-a0a0-8c87ba75f4a6)

Now, you are ready to navigate to the Sample Scene, provided in **The-Monetizr-Campaigns-Unity-SDK/Assets/Sample/Scenes**. The Sample Scene contains the Sponsored Missions Manager, which serves as the sample integration script of the SDK.

Before actually calling the SDK’s initialization, we must setup a few additional methods, in the following order:

* Getting and setting the Advertising ID: the SponsoredMissionsManager comes with a  function to get the user’s Advertising ID - once that’s done, it’s just a matter of calling the setup function on MonetizrManager;

```
GetAdvertisingId(out var advertisingID, out var limitAdvertising);
MonetizrManager.SetAdvertisingIds(advertisingID, limitAdvertising);
```

* Setting the User Consent data: set the related variables for request handling (coppa, gdpr, us_privacy, uoo, consent). If not manually set, these will have default values (coppa = false, gdpr = false, us_privacy = false, uoo = true, consent = "");

```
MonetizrManager.SetUserConsent(coppa, gdpr, us_privacy, uoo, consent);
```

* Setting at least one Game Reward: the setup required for a GameReward consists of a RewardType for its identification, a Sprite for its icon, a string for its name and both a “Getter” and an “Adder” functions;

```
//define reward type, name, getter and adder for reward
MonetizrManager.SetGameCoinAsset(RewardType.Reward1, defaultRewardIcon, "Coins", () =>
{
    //return current amount of coins
    return 0;// GameController.I.GetCoinsTotal();
},
        (ulong reward) =>
        {
            //add coins
            //GameController.I.AddCoinsTotal(reward);
        }, 10000);
```

* Setting a position for the Teaser: it anchors the Teaser in the defined position;

```
MonetizrManager.SetTeaserPosition(New_MobileUtils.IsInLandscapeMode() ? new Vector2(700, 300) : new Vector2(-230, -765));
```

* Finally, you are ready to call the Initialize method and see the SDK in action:

```
//initialize SDK
MonetizrManager.Initialize(() =>
{
    if (MonetizrManager.IsActiveAndEnabled())
    {
        //we can show teaser manually, but better to use TeaserHelper script
        //see DummyMainUI object in SampleScene
        dummyUI.SetActive(true);

        //MonetizrManager.ShowTeaser();
        //Do something
    }
}, (bool soundOn) => { }, null);
```

## Additional Settings


* "Should Unity Use Android Settings" (Monetizr Settings Menu)

Set this option to true if you desire the Unity Editor to use the SDK's Android Bundle ID and API key during Play Mode.

* "Should Bundle ID Be Application Identifier" (Monetizr Settings Menu)

Set this option to true if you desire the SDK's Bundle ID to be the same as the application's identifier.

* MonetizrLog.isEnabled

Before initializing the SDK, set this variable to true if you desire the SDK to log all of it's steps in runtime. This is specially useful if you are encountering problems during the integration and require the SDK team for assistance.

* MonetizrManager.shouldAutoReconect

Before initializing the SDK, set this variable to true if you desire the SDK to try auto-reconnecting if it goes offline. If your application requires additional logic in this scenario, you may wish to implement your own custom solution around the initialization method.


## Manual Visibility


Preferable and easiest way how to change banner visibility is to add **TeaserHelper** script on Main Menu UI (or other UI element that will be visible among with the banner) object root and functions mentioned above will be called automatically.

Otherwise use the following methods to show and hide menu banner manually. Banner should be visible in the main menu and should be hidden when other in-game popup appears, e.g. Options, Shop, etc. Also, it should be hidden during the game play.

* If you want to hide notifications - duplicate **TeaserHelper** script and call **OnMainMenuShow** method with false parameter:

```
MonetizrManager.OnMainMenuShow(bool showNotifications = true);
MonetizrManager.OnMainMenuHide();
```

* If you would like show active campaign notification manually feel free to call the following method:

```
public static void ShowCampaignNotificationAndEngage(OnComplete onComplete = null)
```

if there's no campaigns either player closed notification or if player do not complete task OnComplete will be called with parameter **OnCompleteStatus.Skipped**, otherwise OnComplete called with parameter **OnCompleteStatus.Completed**.


## Engaged User Action


The following method helps to show Monetizr offer instead of RV ads. Complete status is basically the same, as in the ShowCampaignNotificationAndEngage method. Also, it's possible to remotely config amount of times per session we're showing campaign offer.

    public static void EngagedUserAction(OnComplete onComplete)
  
    //use sample to show reward center
    MonetizrManager.EngagedUserAction((MonetizrManager.OnCompleteStatus status) =>
    {
            //Player closed offer or there's no active campaigns
	    if (status == MonetizrManager.OnCompleteStatus.Skipped)`
	    {
		Debug.Log("Try to show regular ads");

        //show interstitials
		if(IsAdVideoAvailable())
			PlayAdVideo();
	}
    });

Here's the sample how to show notifications instead of ad videos:

    //use sample to show reward center
    MonetizrManager.ShowCampaignNotificationAndEngage((MonetizrManager.OnCompleteStatus status) =>
    {
      // Player closed offer or there's no active campaigns
      if (status == MonetizrManager.OnCompleteStatus.Skipped)
      {
	    Debug.Log("Try to show regular ads");

          //show interstitials
    	  if(IsAdVideoAvailable())
                  PlayAdVideo();
      }
    });


## Common Issues


**1. Using custom gradle templates on Android**

If you are utilizing the Custom Main Gradle Template on Unity and encounter a java.lang.NoClassDefFoundError exception when attempting to start a video or access the terms and conditions page from our reward center, please ensure that the following lines are included within the dependencies object:

    implementation(name: 'omsdk-android-1.4.0-release', ext:'aar')
    implementation(name: 'UniWebView', ext:'aar')

**2. Duplicate classes issue between androidx.browser:browser:1.2.0 and 1.4.0**

If you are experiencing duplicate classes issue, please follow these steps to fix it:

* * Go to _Assets/MonetizrCampaign/Scripts/UniWebView5/UniWebView/Editor/UniWebViewPostBuildProcessor.cs_
* * Modify the versions at line 55 and 58 to match the version already present in the project.
* * In _MonetizrDependencies.xml_, also modify the versions accordingly.


**3. If the Teaser isn't clickable, please check if you have EventSystem in your scene;**

**4. If the Teaser doesn't show up, for testing purposes, you can clean local data with **Monetizr/Clear local data** in the top menu. If cleaning local data doesn't help, please request Monetizr team to clean server claim data;**
