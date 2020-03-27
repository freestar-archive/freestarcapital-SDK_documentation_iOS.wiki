FreeStar Ads Mediation provides support for Xamarin iOS in C# by providing the necessary NuGet package.

<h2>Supported Ad Partners</h2>
<i>Note: The supported list for Xamarin may differ from our Native iOS</i>
<table>
  <tr><td>Ad Provider</td><td>SDK Version</td><td>Ad Unit Types</td></tr>

  <tr>  <td>AdColony</td> <td>4.1.4</td>  <td>Fullscreen Interstitial & Rewarded</td> </tr>
  <tr>  <td>Amazon</td> <td>3.0.0</td>  <td>Fullscreen Interstitial, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>AppLovin</td> <td>6.11.5</td>  <td>Fullscreen Interstitial & Rewarded, Banner 320x50</td>  </tr>
  <tr>  <td>Criteo</td> <td>3.4.2</td>  <td>Fullscreen Interstitial, Banner 300x250, Banner 320x50</td> </tr>

  <tr>  <td>Admob</td> <td>7.53.1</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Google Ads Manager</td> <td>7.53.1</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Unity Ads</td> <td>3.4.2</td>  <td>Fullscreen Interstitial & Rewarded, Banner 320x50</td> </tr>
</table>

<h2>Getting Started</h2>
Start displaying FreeStar Ads in your Xamarin app today by following the simple steps below.

<h2>Requirements</h2>

• Before we begin, you must have a working Xamarin app running on an iOS device.  This document will not show how to create a Xamarin app for iOS as that would be beyond the scope of FreeStar Ads Mediation.

• Your Xamarin app must target <code>Xamarin.iOS 9.0 or higher</code>.

<h2>NuGet Dependencies</h2>
In Visual Studio, INSTALL the following NuGet packages:
<table>
<tr><td>NuGet Package Name</td><td>Version</td></tr>
<tr><td>Xamarin.Essentials</td><td>1.3.1</td></tr>
<tr><td>xam.ios.freestar_ads</td><td>3.2.4</td></tr>
</table>

<h2>Info.plist</h2>

If you have included the Google Ad Manager as one of your desired ad partners, you will need to place the following into the app's `Info.plist` file:

```
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-3940256099942544~1458002511</string>
<key>GADIsAdManagerApp</key>
<true/>
```

The `GADApplicationIdentifier` key is also required for Admob ads.

AppLovin also requires placing your AppLovin SDK key in the `Info.plist` file under the key `AppLovinSdkKey`.

If you have included AdColony as one of your desired ad partners, you will need to place the following into your app's `Info.plist` file (changing the reasons to be appropriate for your app):

```
<key>NSCalendarsUsageDescription</key>
<string>Adding events</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>Taking selfies</string>
<key>NSCameraUsageDescription</key>
<string>Taking selfies</string>
<key>NSMotionUsageDescription </key>
<string>Interactive ad controls</string>
```

<blockquote>
<i>Note: Any Xamarin class calling Freestar code will need the following directive: <code>using FreestarAds;</code></i>
</blockquote>

<h2>FreeStar Initialization</h2>

In the <code>FinishedLaunching</code> of your starting AppDelegate:

```
Freestar.InitWithAdUnitID("P8RIA3"); //use our test key
```

<h2>Interstitial Ads</h2>

How to display full screen Interstitial ads:

First, implement the <code>IFreestarInterstitialDelegate</code> interface.
<blockquote>
<i>Note: How to implement an interface in C# is beyond the scope of this document.</i>
</blockquote>

```
FreestarInterstitialAd interstitialAd = new FreestarInterstitialAd([YOUR IFreestarInterstitialDelegate]);
interstitialAd.LoadPlacement(null);  //Note: you may pass a "placement" string instead.
```

<blockquote>
If you plan to use more than one placement in your app, please adhere to the placement naming convention
as follows:  
<br>

  "my_placement_name_pN", where N is the number of your placement.  


For example, let us
assume you are using 2 interstitial ad placements in your game or app.  The first placement would be
the default placement; simply do not specify a placement name by calling the <strong>loadPlacement</strong> method with null as the argument.  The second placement would be, for example,  "my_search_screen_p1".  The ending
"p1" tells the SDK to use the second placement you created in our web dashboard for the interstitial ad unit.

This placement format is the same for all the other ad units, such as rewarded ads and banner ads.
</blockquote>

When you receive <code>FreestarInterstitialLoaded</code> from your <code>IFreestarInterstitialDelegate</code>, you may show the ad:

```
interstitialAd.ShowFrom([YOUR App's current top ViewController]);
```

<h2>Rewarded Ads</h2>

How to display full screen Rewarded ads:

First, implement the <code>IFreestarRewardedDelegate</code> interface.
<blockquote>
<i>Note: How to implement an interface in C# is beyond the scope of this document.</i>
</blockquote>

Choose the reward name and amount, and pass it to the created ad:

```
FreestarReward rwd = FreestarReward.BlankReward();
rwd.RewardAmount = 100;
rwd.RewardName = "gems";
FreestarRewardedAd rewardedAd = new FreestarRewardedAd(YOUR IFreestarRewardedDelegate], rwd);

rewardedAd.LoadPlacement(null);  //Note: you may pass a "placement" string instead.
```

When you receive <code>FreestarRewardedLoaded</code> from your <code>IFreestarRewardedDelegate</code>, you may show the ad:

```
rewardedAd.ShowFrom([YOUR App's current top ViewController]);
```

<h2>Banner Ads</h2>

How to display Banner ads:

```
FreestarBannerAd bannerAd = new FreestarBannerAd(
          [YOUR IFreestarBannerAdDelegate],
          FreestarBannerAdSize.FreestarBanner320x50);
//For MREC size, use FreestarBannerAdSize.FreestarBanner300x250
bannerAd.LoadPlacement(null); //Note: you may pass a "placement" string instead.
```

Next, you will receive <code>FreestarBannerLoaded</code> of your <code>IFreestarBannerAdDelegate</code>.
Here is an <i>example</i> implementation:

```
public void IFreestarBannerAdDelegate.FreestarBannerLoaded(FreestarBannerAd ad)
{
    ad.Center = new CGPoint(
          YOUR_AdContainer.Frame.Width / 2,
          YOUR_AdContainer.Frame.Height / 2);
    YOUR_AdContainer.AddSubview(ad);
}
```

<blockquote>
<i>Note: If you have *already* added the <code>FreestarBannerAd</code> object to your app's view hierarchy before receiving the <code>FreestarBannerLoaded</code> callback, you will need to call the <code>Show</code> method to display the ad:</i>
</blockquote>

```
bannerAd.Show();
```

<h2>Sample Reference App</h2>
Finally, we have a <a href="https://github.com/freestarcapital/SDK_documentation_iOS/tree/master/FreestarXamarinSample">Sample Reference Xamarin iOS app</a>.  Please use for reference purposes only as the Visual Studio project might not build or compile on your local machine.
