# SDK Integration Guide

## Before Installation

* This SDK uses embedded and UniWebView assets. If your project or any other third-party plugin also uses these assets, you may run into integration issues which we currently do not support.
* For Unity 2020 onwards: we're using `System.IO.Compression.FileSystem` in our SDK, but by default it isn't included. Before you start, please create a `csc.rsp` file in the root of the Assets folder containing this line of code:

```plaintext
-r:System.IO.Compression.FileSystem.dll
```

***

## Obtaining the SDK

First, get the latest Monetizr SDK release at our GitHub Releases page.

The SDK is managed via the Unity Package Manager (recorded in your project's `manifest.json`), rather than living directly inside your project's `Assets` folder. You have a few options to import it into your Unity project:

* **Package Manager (Recommended):** Locally clone the SDK repository, then head to **Window -> Package Manager -> Plus Icon -> Add package from disk**, and select the `package.json` file located inside the cloned SDK folder.
* **Manifest.json:** You can directly modify your project's `Packages/manifest.json` file to point to the local directory where you downloaded the SDK.
* **Symlink:** If you prefer using symlinks, map the SDK package into your project's `Packages` folder:

On Mac, using the `ln` command in the console:  
*(Note the space before the project path)*

```bash
ln -s [full path to CampaignsSDK]/The-Monetizr-Campaigns-Unity-SDK/Assets/MonetizrCampaigns [full path to your project]/Packages/MonetizrCampaigns
```

On Windows, using the `mklink` command:

```dos
mklink /D [full path to your project]\Packages\MonetizrCampaigns [full path to CampaignsSDK]\The-Monetizr-Campaigns-Unity-SDK\Assets\MonetizrCampaigns
```

***

## Integrating the SDK

The very first thing to do after the SDK has been imported is to provide the project's credentials. Navigate to **Project Settings -> Monetizr** and fill in the required fields according to each supported platform.

* **API Key:** Your unique application key. If you do not have your API keys yet, please reach out to `connect@monetizr.com` to get them.
* **Bundle ID:** Your game's unique package name (for example, `com.studio.game`).

> **Note:** For explanations on the other configuration toggles in this menu, such as **Should Unity Use Android Settings**, please refer to the **Additional Settings** section below.

Now, you are ready to navigate to the Sample Scene, provided in **The-Monetizr-Campaigns-Unity-SDK/Assets/Sample/Scenes**. The Sample Scene contains the **Sponsored Missions Manager**, which serves as the sample integration script of the SDK.

Before actually calling the SDK's initialization, we must set up a few additional methods, in the following order:

* **Getting and setting the Advertising ID:** The `SponsoredMissionsManager` comes with a function to get the user's Advertising ID. Once that's done, simply call the setup function on `MonetizrManager`:

```csharp
GetAdvertisingId(out var advertisingID, out var limitAdvertising);
MonetizrManager.SetAdvertisingIds(advertisingID, limitAdvertising);
```

* **Setting the User Consent data:** Set the variables necessary for privacy request handling.  
  **Important:** Do not hardcode these values. They must be dynamically retrieved from the user's device or your Consent Management Platform (CMP) on every session, as they vary by user location and preference.

  * `coppa`: Boolean for child privacy compliance.
  * `gdpr`: Boolean determining if the device is currently in a country with GDPR requirements.
  * `us_privacy`: String representing CCPA / US privacy consent status.
  * `uoo`: Boolean for User Opt-Out.
  * `consent`: String for the full consent token.

  If not manually set, these will default to:
  `coppa = false, gdpr = false, us_privacy = false, uoo = true, consent = ""`

```csharp
MonetizrManager.SetUserConsent(coppa, gdpr, us_privacy, uoo, consent);
```

* **Setting at least one Game Reward:** You must define what the player earns for engaging. The setup requires:

  * **RewardType:** An identifier for the reward.
  * **Sprite / Icon:** The 2D image asset (`UnityEngine.Sprite`) that will be displayed in the Monetizr UI to visually represent this reward to the player.
  * **Name:** A string for its display name (for example, `"Coins"`).
  * **Getter & Adder:** Functions to check the current balance and to add the rewarded amount.

```csharp
// define reward type, name, getter and adder for reward
MonetizrManager.SetGameCoinAsset(RewardType.Reward1, defaultRewardIcon, "Coins", () =>
{
    // return current amount of coins
    return 0; // GameController.I.GetCoinsTotal();
},
(ulong reward) =>
{
    // add coins
    // GameController.I.AddCoinsTotal(reward);
}, 10000);
```

* **Setting a position for the Teaser:** The **Teaser** is the branded UI button or mini-banner that sits over your game's interface, inviting the player to engage with the brand campaign. This method anchors the Teaser in your defined screen coordinates:

```csharp
MonetizrManager.SetTeaserPosition(New_MobileUtils.IsInLandscapeMode() ? new Vector2(700, 300) : new Vector2(-230, -765));
```

* **Finally, call the `Initialize` method** to see the SDK in action:

```csharp
// initialize SDK
MonetizrManager.Initialize(() =>
{
    if (MonetizrManager.IsActiveAndEnabled())
    {
        // we can show teaser manually, but better to use TeaserHelper script
        // see DummyMainUI object in SampleScene
        dummyUI.SetActive(true);

        // MonetizrManager.ShowTeaser();
        // Do something
    }
}, (bool soundOn) => { }, null);
```

## Additional Settings

These settings are found in the **Project Settings -> Monetizr** menu or configured via code prior to initialization:

* **Should Unity Use Android Settings** *(Monetizr Settings Menu)*  
  Set this option to `true` if you want the Unity Editor to use the SDK's Android Bundle ID and API key during Play Mode testing, instead of requiring separate editor credentials.

* **Should Bundle ID Be Application Identifier** *(Monetizr Settings Menu)*  
  Set this option to `true` if you want the SDK to automatically pull and use your project's main Application Identifier as the Bundle ID, saving you from typing it manually.

* **`MonetizrLog.isEnabled`**  
  Before initializing the SDK via code, set this variable to `true` if you want the SDK to log all of its steps in the console at runtime. This is especially useful if you are encountering problems during the integration and require the Monetizr team for assistance.

* **`MonetizrManager.shouldAutoReconect`**  
  Before initializing the SDK via code, set this variable to `true` if you want the SDK to try auto-reconnecting if it goes offline. If your application requires additional logic in this scenario, you may wish to implement your own custom solution around the initialization method.

## Manual Visibility

The preferable and easiest way to change banner visibility is to add the **TeaserHelper** script onto your Main Menu UI root object (or any other UI element that will be visible alongside the banner). The necessary display functions will be called automatically.

Otherwise, use the following methods to show and hide the menu banner manually. The banner should be visible in the main menu and hidden when other in-game popups appear (for example, Options, Shop, etc.), as well as during actual gameplay.

* If you want to hide notifications, duplicate the **TeaserHelper** script and call the `OnMainMenuShow` method with a `false` parameter:

```csharp
MonetizrManager.OnMainMenuShow(bool showNotifications = true);
MonetizrManager.OnMainMenuHide();
```

* If you would like to show an active campaign notification manually, feel free to call the following method:

```csharp
public static void ShowCampaignNotificationAndEngage(OnComplete onComplete = null)
```

If there are no campaigns, the player closed the notification, or the player did not complete the task, `OnComplete` will be called with the parameter `OnCompleteStatus.Skipped`. Otherwise, `OnComplete` is called with the parameter `OnCompleteStatus.Completed`.

## Engaged User Action

The following method helps to show a Monetizr offer instead of standard Rewarded Video (RV) ads. The completion status logic is basically the same as in the `ShowCampaignNotificationAndEngage` method. It is also possible to remotely configure the amount of times per session we show a campaign offer.

```csharp
public static void EngagedUserAction(OnComplete onComplete)

// use sample to show reward center
MonetizrManager.EngagedUserAction((MonetizrManager.OnCompleteStatus status) =>
{
    // Player closed offer or there's no active campaigns
    if (status == MonetizrManager.OnCompleteStatus.Skipped)
    {
        Debug.Log("Try to show regular ads");

        // show interstitials
        if (IsAdVideoAvailable())
            PlayAdVideo();
    }
});
```

Here's a sample of how to show notifications instead of ad videos:

```csharp
// use sample to show reward center
MonetizrManager.ShowCampaignNotificationAndEngage((MonetizrManager.OnCompleteStatus status) =>
{
    // Player closed offer or there's no active campaigns
    if (status == MonetizrManager.OnCompleteStatus.Skipped)
    {
        Debug.Log("Try to show regular ads");

        // show interstitials
        if (IsAdVideoAvailable())
            PlayAdVideo();
    }
});
```

## Common Issues

**1. Using custom gradle templates on Android**

If you are utilizing the **Custom Main Gradle Template** on Unity and encounter a `java.lang.NoClassDefFoundError` exception when attempting to start a video or access the terms and conditions page from our Reward Center, please ensure that the following lines are included within the `dependencies` object:

```gradle
implementation(name: 'omsdk-android-1.4.0-release', ext:'aar')
implementation(name: 'UniWebView', ext:'aar')
```

**2. Duplicate classes issue between `androidx.browser:browser:1.2.0` and `1.4.0`**

If you are experiencing a duplicate classes issue, please follow these steps to fix it:

* Go to `Assets/MonetizrCampaign/Scripts/UniWebView5/UniWebView/Editor/UniWebViewPostBuildProcessor.cs`
* Modify the versions at line 55 and 58 to match the version already present in the project
* In `MonetizrDependencies.xml`, also modify the versions accordingly

**3. If the Teaser isn't clickable**

Please check if you have an `EventSystem` object active in your scene.

**4. If the Teaser doesn't show up**

For testing purposes, you can clean your local data by selecting **Monetizr -> Clear local data** in the top Unity menu. If cleaning local data doesn't help, please request the Monetizr team to clean server claim data.
