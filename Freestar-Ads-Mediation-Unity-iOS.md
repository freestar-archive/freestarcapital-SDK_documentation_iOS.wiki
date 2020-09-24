Freestar Ads Mediation - Unity Integration Guide for iOS

<h2>Supported Ad Partners</h2>
<i>Note: The supported list for Unity may differ from our Native iOS</i>
<table>
  <tr><td>Ad Provider</td><td>SDK Version</td><td>Ad Unit Types</td></tr>
  
  <tr>  <td>AdColony</td> <td>4.1.5</td>  <td>Fullscreen Interstitial & Rewarded</td> </tr>
  <tr>  <td>Amazon</td> <td>3.0.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>AppLovin</td> <td>6.11.6</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td>  </tr>
  <tr>  <td>Criteo</td> <td>3.2.0</td>  <td>Fullscreen Interstitial, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Facebook</td> <td>5.10.1</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Google Admob</td> <td>7.65.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Google Ads Manager</td> <td>7.65.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Tapjoy</td> <td>12.4.2</td>  <td>Rewarded</td> </tr>
  <tr>  <td>Unity Ads</td> <td>3.4.8</td>  <td>Fullscreen Interstitial & Rewarded, Banner 320x50</td> </tr>
  <tr>  <td>Vungle</td> <td>6.5.3</td>  <td>Fullscreen Interstitial & Rewarded</td> </tr>

</table>

<h1>Getting Started</h1>
Start displaying Freestar Ads in your Unity game today by following the simple steps below.

<h2>Requirements</h2>

• Unity 2018 or newer

• iOS SDK with Xcode for iOS 10 or higher

• <a href="https://www.cocoapods.org">Cocoapods</a>

<h1>Begin</h1>

Please follow the instructions in order.

Make sure you switched to iOS:

![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-platform.png)

<h2>Unity Player Settings</h2>

![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-settings.png)

**Other settings: Target minimum iOS version: 10.0**

**Other settings: Graphics API:  Open GLES2**

**Other settings: Target SDK: Either `Simulator SDK` or `Device SDK`** Unity iOS projects are generated for one or the other, but not both.


![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-settings-1.png)

![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-settings-2.png)

<h2>Import Custom Package</h2>

Download <a href="https://github.com/freestarcapital/SDK_documentation_iOS/tree/master/Unity-Integration">FreestarMediation.unitypackage</a>

Next, we will import it into Unity as a Custom Package.

![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-import-menu.png)

**Assets:  Import Package:  Custom Package**

![Import FreestarMediation unitypackage](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/unity-ios-import-custom-package.png)

**Hit the Import button.**

<h2>Resolve iOS Dependencies</h2>

Download the latest version of the <a href="https://github.com/googlesamples/unity-jar-resolver/tags">resolver package</a> and import the `external-dependency-manager` unity package file into the Unity project in the same manner as the Freestar package. This will enable Unity to generate an Xcode project with appropriate Cocoapods already integrated.

One of the files imported in the `FreestarMediation` package is the dependencies spec: `Editor/FreestarMediationDependencies.xml`. This will be used to generate the Podfile for the Xcode project. The relevant section is the following:

```
<iosPods>
    <iosPod name="FreestarAds" version="~> 3.4"></iosPod>
    <iosPod name="FreestarAds-AdColony" version="~> 3.0"></iosPod>
    <iosPod name="FreestarAds-AppLovin" version="~> 3.0"></iosPod>
    <iosPod name="FreestarAds-Tapjoy" version="~> 3.0"></iosPod>
    <iosPod name="FreestarAds-Unity" version="~> 4.0"></iosPod>
    <iosPod name="FreestarAds-Googleadmob" version="~> 2.0"></iosPod>
    <iosPod name="FreestarAds-Vungle" version="~> 3.0"></iosPod>
    <iosPod name="FreestarAds-Amazon" version="~> 2.0"></iosPod>
    <iosPod name="FreestarAds-GAM" version="~> 1.0"></iosPod>
    <iosPod name="FreestarAds-Criteo" version="~> 1.0"></iosPod>
    <iosPod name="FreestarAds-Facebook" version="~> 3.1"></iosPod>
  </iosPods>
  ```

  You may wish to only include some ad partners. Remove or comment out the lines listing those you do not wish to use. However, the `FreestarAds` pod is required.

<h1>Freestar Initialization and Displaying Ads</h1>

## Initialization

## Interstitial Ads

## Rewarded Ads

## Banner Ads

<h1>The generated project</h1>







