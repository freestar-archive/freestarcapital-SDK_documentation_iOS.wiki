Freestar Ads Mediation - Unity Integration Guide for iOS

<h2>Supported Ad Partners</h2>
<i>Note: The supported list for Unity may differ from our Native iOS</i>
<table>
    <tr><td>Ad Provider</td><td>SDK Version</td><td>Ad Unit Types</td></tr>

  <tr>  <td>AdColony</td> <td>4.7.2</td>  <td>Fullscreen Interstitial & Rewarded</td> </tr>
  <tr>  <td>AppLovin</td> <td>11.0.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 320x50</td>  </tr>
  <tr>  <td>AppLovinMax</td> <td>11.0.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td>  </tr>
  <tr>  <td>Criteo</td> <td>4.3.1</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Admob</td> <td>9.2.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50, Native</td> </tr>
  <tr>  <td>Google Ads Manager</td> <td>9.2.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50, Native</td> </tr>

  <tr>  <td>MoPub (deprecated)</td> <td>5.18.2</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50, Native</td> </tr>
  <tr>  <td>Tapjoy</td> <td>12.8.0</td>  <td>Fullscreen Rewarded</td> </tr>
  <tr>  <td>Unity Ads</td> <td>4.1.0</td>  <td>Fullscreen Interstitial & Rewarded</td> </tr>
  <tr>  <td>Vungle</td> <td>6.10.6</td>  <td>Fullscreen Interstitial & Rewarded</td> </tr>
  <tr>  <td>Google IMA</td> <td>3.13.0</td>  <td>Preroll</td> </tr>
  <tr>  <td>Nimbus</td> <td>1.10.5</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>TAM (Amazon Publisher Services)</td> <td>4.4.3.2</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Pangle</td> <td>3.7.0.8</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50, Native</td> </tr>
  <tr>  <td>Hyprmx</td> <td>6.0.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Yahoo</td> <td>1.14.2</td>  <td>Fullscreen Interstitial, Banner 300x250, Banner 320x50</td> </tr>

</table>

<h1>Getting Started</h1>
Start displaying Freestar Ads in your Unity game today by following the simple steps below.

<h2>Requirements</h2>

• Unity 2020 or newer

• Xcode 13 and iOS 11 or higher

• <a href="https://www.cocoapods.org">Cocoapods</a>

<h1>Begin</h1>

Please follow the instructions in order.

Make sure you switched to iOS:

![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-platform.png)

<h2>Unity Player Settings</h2>

![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-settings.png)

**Other settings: Target minimum iOS version: 11.0**

**Other settings: Graphics API:  Open GLES2**

**Other settings: Target SDK: Either `Simulator SDK` or `Device SDK`** Unity iOS projects are generated for one or the other, but not both.


![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-settings-1.png)

![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-settings-2.png)

<h2>Import Custom Package</h2>

Download <a href="https://github.com/freestarcapital/freestar-plugin-unity3d/tree/master/UnityPackage">FreestarMediation.unitypackage</a>

Next, we will import it into Unity as a Custom Package.

![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-import-menu.png)

**Assets:  Import Package:  Custom Package**

![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-import-custom-package.png)

**Hit the Import button.**

<h2>Additional Post Setup Steps</h2>
For certain project file type(s), it may be necessary to make manual changes to your Xcode project to make it build correctly.
  <br>
  <br>

<ol>
<li>Add this line in the pod file and save it. Before saving you can exclude (by removing the pod dependencies) any mediation partners that you don’t want to integrate (Please contact your account manager for more details):

```
Podfile:
use_frameworks! :linkage => :static
```
</li>
<li>
Run <em>`pod install —-repo-update`</em> to download and install the latest version.
</li>
<li>
Open the <em>`<Project_Name>.xcworkspace`</em> file by double clicking it.
</li>
<li>
Go to:<br>
Pods → Target Support Files → Pods-UnityFramework → Pod-UnityFramework-resources.sh
And delete below lines:

```
install_resource "${BUILT_PRODUCTS_DIR}/FreestarAds/FreestarAds.framework/Freestar-Native-Medium.nib"
install_resource "${BUILT_PRODUCTS_DIR}/FreestarAds/FreestarAds.framework/Freestar-Native-Small.nib"
```
<br>
There could be more than one instance of these lines depending on the number of "$CONFIGURATION".  Please make sure to delete these two lines from all configurations.
</li>
<li>
Add <em>`/usr/lib/swift`</em> to your Run Search Paths Xcode build setting.
</li>
<li>
Add and embed below shown frameworks.

![](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/xcode_embedded_frameworks.png)

</li>
<li>
Go to <AppName> -> Libraries -> com.unity.ads -> plugin -> iOS

Select all files under this and deselect the ‘UnityFramework’ under target membership on right hand side.

![](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity_plugin_deselect.png)

</li>
</ol>

<h2>Resolve iOS Dependencies</h2>

One of the files imported in the `FreestarMediation` package is the dependencies spec: `Editor/FreestarMediationDependencies.xml`. This will be used to generate the Podfile for the Xcode project. The relevant section is the following:

```
 <iosPods>
    <iosPod name="FreestarAds" version="~> 5.11.0"></iosPod>
    <iosPod name="FreestarAds-AdColony" version="~> 5.2.0"></iosPod>
    <iosPod name="FreestarAds-AppLovin" version="~> 11.0.0"></iosPod>
    <iosPod name="FreestarAds-AppLovinMax" version="~> 11.0.0"></iosPod>
    <iosPod name="FreestarAds-Tapjoy" version="~> 12.8.0"></iosPod>
    <iosPod name="FreestarAds-Googleadmob" version="~> 9.2"></iosPod>
    <iosPod name="FreestarAds-Googleadmob/Facebook" version="~> 9.2"></iosPod>
    <iosPod name="FreestarAds-GAM" version="~> 9.2"></iosPod>
    <iosPod name="FreestarAds-GAM/Facebook" version="~> 9.2"></iosPod>
    <iosPod name="FreestarAds-TAM" version="~> 4.4.3.2"></iosPod>
    <iosPod name="FreestarAds-Criteo" version="~> 4.3.1.1"></iosPod>
    <iosPod name="FreestarAds-Unity" version="~> 6.1.0"></iosPod>
    <iosPod name="FreestarAds-Vungle" version="~> 6.10.6"></iosPod>
    <iosPod name="FreestarAds-Pangle" version="~> 3.7.0.8"></iosPod>
    <iosPod name="FreestarAds-Yahoo" version="~> 1.14.2"></iosPod>
    <iosPod name="FreestarAds-Hyprmx" version="~> 6.0.0"></iosPod>
  </iosPods>
</dependencies>
  ```

  You may wish to only include some ad partners. Remove or comment out the lines listing those you do not wish to use. However, the `FreestarAds` pod is required.

<h1>Freestar Initialization and Displaying Ads</h1>

## Initialization

Within your Unity app, you need to initialize the Freestar SDK. After you imported the `FreestarMediation` package, you can use the C# code within by importing the Freestar namespace:

`import Freestar;`

Now you will be able to call methods in Freestar classes, the most important of which is the `FreestarUnityBridge`. You will need a Freestar API Key, and pass it to the initializer. For efficiency, it is best to do this as soon as possible within your app's lifecycle.

`FreestarUnityBridge.initWithAPIKey(YOUR_API_KEY);`

This will initialize the SDK and enable it to run ads. The Freestar Unity plugin supports two types of fullscreen ads: interstitial and rewarded, and banner ads in two sizes: 320x50 display points, and 300x250 display points.

## Interstitial Ads

Interstitial ads take over the app, running in fullscreen, and allow return to the app upon completion. You can opt in to receive callbacks when key events occur in an ad's lifecycle, allowing you to make any changes necessary (such as pausing your game while the ad is playing). To do this, your Unity code needs to implement the `FreestarInterstitialAdCallbackReceiver` interface:

```
void onInterstitialAdLoaded(string placement);
void onInterstitialAdFailed(string placement);
void onInterstitialAdShown(string placement);
void onInterstitialAdClicked(string placement);
void onInterstitialAdDismissed(string placement);
```

And then pass in the object that implements this interface to `FreestarUnityBridge`:

`FreestarUnityBridge.setInterstitialAdListener(this);`

Finally, you request to load an ad:

`FreestarUnityBridge.loadInterstitialAd (AD_PLACEMENT);`

Note: there are additional detailes of what placements are and the format they need to be in our <a href="https://github.com/freestarcapital/SDK_documentation_iOS/wiki/FreeStar-Ads-Mediation-OBJC-iOS/">guide for native app integration</a>. If you do not wish to use placements, simply pass in an empty string:

`FreestarUnityBridge.loadInterstitialAd ("");`

While implementing callbacks is optional, showing an ad before it's loaded will not work. The `onInterstitialAdLoaded` callback informs your unity code when the ad is ready. You can now make the following call:

`FreestarUnityBridge.showInterstitialAd (AD_PLACEMENT);`

Make sure the placement strings match, if you are using more than one placement. The ad will now take over the app, and make the appropriate callbacks; the `onInterstitialAdDismissed` is sent when the ad returns control back to the app.

## Rewarded Ads

Rewarded ads behave like interstitial ads, but are augmented with an incentivization mechanism. Typically, the user is rewarded by in-app virtual currency upon completion of the ad. The currency and amount are under your control, and thus need to be passed to `FreestarUnityBridge`.

To do this, your Unity code needs to implement the `FreestarRewardedAdCallbackReceiver` interface:

```
void onRewardedAdLoaded(string placement);
void onRewardedAdFailed(string placement);
void onRewardedAdShown(string placement);
void onRewardedAdFinished(string placement);
void onRewardedAdDismissed(string placement);
```

And then pass in the object that implements this interface to `FreestarUnityBridge`:

`FreestarUnityBridge.setRewardedAdListener(this);`

Finally, you request to load an ad:

`FreestarUnityBridge.loadRewardedAd (AD_PLACEMENT);`

While implementing callbacks is optional, showing an ad before it's loaded will not work. The `onRewardedAdLoaded` callback informs your unity code when the ad is ready. You can now make the following call:

```
FreestarUnityBridge.showRewardedAd (
  AD_PLACEMENT, //use "" if you don't need multiple placements
  50,           //reward amount
  "Coins",      //reward name
  "Freestar1"   //User ID, use "" if not utilized
  "SECRET_KEY"  //An optional secret for greater security, use "" if not utilized
);
```

Make sure the placement strings match, if you are using more than one placement. The ad will now take over the app, and make the appropriate callbacks; the `onRewardedAdDismissed` is sent when the ad returns control back to the app.

The `onRewardedAdFinished` is called *before* the dismissed callback, and may be called when the ad is still playing. It is an indicator that the reward for the ad may now be given to the app user.

## Banner Ads

Banner ads are displayed on top of the app, and only obscure it partially, rather than taking over the screen entirely. Freestar allows you to display either small (320x50) or medium (300x250) banners, and to choose to show them at the top, bottom, or middle of the device screen. You can also receive callbacks for key events in the ad's lifecycle.

To do this, your Unity code needs to implement the `FreestarBannerAdCallbackReceiver` interface:

```
void onBannerAdShowing(string placement, int adSize);
void onBannerAdClicked(string placement, int adSize);
void onBannerAdFailed(string placement, int adSize);
```

And then pass in the object that implements this interface to `FreestarUnityBridge`:

`FreestarUnityBridge.setBannerAdListener(this);`

Finally, you request the ad. There are no separate load and show calls:

```
FreestarUnityBridge.ShowBannerAd(
  "", //the placement string -- empty if you don't use multiple placements
  FreestarConstants.BANNER_AD_SIZE_320x50,  //banner size
  FreestarConstants.BANNER_AD_POSITION_TOP  //position
);
```

The ad will load and display automatically at the appropriate position. When you no longer need it, you can remove it:

`FreestarUnityBridge.CloseBannerAd("",FreestarConstants.BANNER_AD_SIZE_320x50);`

Make sure the placement string and size you pass in match.

## Working sample

Take a look at **Assets/FreestarMediation/SampleFreestarAds.cs** which was imported into your Unity project.

This working sample shows how to initialize, implement the ad listeners, and show banner, fullscreen Interstitial and Rewarded ads.  
**Assets/FreestarMediation/SampleFreestar.scene** is also included.  

Some publishers like to create a singleton class based on this sample.  Utilize it as you see fit.

Please use test key **91784edd-3492-4111-8742-f71bd3803dd3** 


<h1>The generated project</h1>

After creating the app flow in Unity, you can have it generate an Xcode project: `File->Build Settings` will open the settings window, with a `Build` button. This will only work on a Mac that has Xcode and Cocoapods installed; you will be prompted for a save location, and Unity will create an Xcode project. Within the generated folder, make sure to open the `.xcworkspace` file. You will now have a generated Xcode project capable of building a working iOS app with Freestar Ads integrated.

However, there are several things to keep in mind. If, in the `FreestarMediationDependencies.xml` file (see above), you've asked to include either `FreestarAds-Googleadmob` or `FreestarAds-GAM` pods, you will need to modify the generated app's `Info.plist` file to include the following:

```
<key>GADApplicationIdentifier</key>
<string>{YOUR_ADMOB_KEY}</string>
```

The key is obtained from Google, without it, an app that integrates either of its Ad SDKs cannot run.

There are also potential build errors due to Unity-iOS compatibility issues, that depend on the version of Unity and Xcode involved. Two known ones are resolved as follows:

## A Metal compatibility problem

Some version of Unity generate invalid Metal-related code; this produces a compilation error when attempting to build the app in the `MetalHelper.mm` file. The issue can be resolved by commenting out the following section:

```
#if PLATFORM_IOS || PLATFORM_TVOS
    if (@available(iOS 10.3, tvOS 10.2, *))
    {
        const int targetFPS = UnityGetTargetFPS(); assert(targetFPS > 0);
        [UnityCurrentMTLCommandBuffer() presentDrawable: surface->drawable afterMinimumDuration: 1.0 / targetFPS];
        return;
    }
#endif
```

There is a fallback outside the macro, so the removal of the code does not break the rest of the architecture.

## An Unity 2018 problem

iOS apps generated with Unity 2018 will not build for the simulator in recent versions of Xcode. Builds for device work correctly.

## A module header problem

Unity Xcode projects are generated with modules disabled, this means convenience headers in the style:

`@import UIKit;`

don't work. Some versions of the FreestarAds SDK include such a declaration in the `FreestarPrerollAd.h` header. Xcode will flag the compiler error, the solution is to open the header and replace the statement:

`@import AVKit;`

With the equivalent:

`#import <AVKit/AVKit.h>`

Now, the Xcode will build the app and you can run it on your device or simulator as if it was a native app.
