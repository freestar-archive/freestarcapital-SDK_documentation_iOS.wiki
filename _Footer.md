# Important iOS 14 Changes
  One thing you must do as a publisher is set the Facebook <code>setAdvertiserTrackingEnabled</code> flag appropriately, since Facebook is one of our partners.  <a href="https://developers.facebook.com/docs/audience-network/guides/advertising-tracking-enabled">Here is the official document from Facebook.</a>  Generally speaking, one typical you could approach this is if the user has granted the app permission to track them at the OS level, then you would set this flag to true.  By default, the flag will be false, meaning that Facebook will not serve any ads.  We leave this implementation detail to you in order to give you, the app publisher, more control.
  
# Testing

For iOS, please use our iOS test key **P8RIA3** (we have a different key for Android, so don't use for both iOS and Android) for all your iOS testing runs and enable test mode.  

Turn on test mode:
<pre>
Add CHP_TEST_ADS to your app Info.plist and give it value "enable"
</pre>

You will usually get 100% fill on all ad units.  

It is not recommended to use your production key for testing runs as that is strictly prohibited by our partners and bad things may happen to us on the business side of things.  
Do not forget to uninstall and re-install your app when changing keys on your device.

When you are satisfied with your testing, please make a release build with your production key, and turn test mode off.  Publish to store.

 ![](https://freestar.com/wp-content/themes/freestar/assets/meta/favicon-64.png)

 # SKAdNetwork IDs

 iOS 14 changed the way advertising works on iOS devices. Ad effectiveness tracking requires the usage of `SKAdNetwork` APIs. To enable this, `SKAdNetwork` keys should be included in your app's `Info.plist` file.

Please see our list: https://github.com/freestarcapital/SDK_documentation_iOS/wiki/iOS-14-SKAdNetwork-IDs

# M1 Macs

Currently, we do not support the building of our SDK on M1 macs.  This will be addressed in an upcoming release.

# Xcode 12 related cocoapods build errors

Recently, in Xcode 12.2, Apple made some breaking changes in Xcode related to build settings.  By default, arm64 architecture is now added to ARCHS_STANDARD.  In addition, they have removed support for VALID_ARCHS setting from Xcode.  Apple also added, in Xcode 12, a new build setting called **Excluded Architectures**.  The reason Apple added arm64 is to support simulator on M1 Mac hardware.  However this causes build issues running simulator on Intel Macs.  As a result, publishers running Xcode on Intel Macs will need to make usage of the EXCLUDED_ARCHS build setting, for simulator testing, to exclude the arm64 simulator.  So, if your Xcode build is failing with arm64 simulator errors in the log, such as:

`building for iOS Simulator, but linking in object file built for iOS, file for architecture arm64`

then, it is suggested to use this cocoapods post install hook in your Podfile:


      post_install do |installer|
          installer.pods_project.build_configurations.each do |config|
              config.build_settings["EXCLUDED_ARCHS[sdk=iphonesimulator*]"] = "arm64"
          end
      end


This is a temporary fix and should address the issue of build failures resulting from Xcode attempting to build (arm64) simulator on Intel Macs.  As of our latest SDK release, we do this automatically in the podspec via xcconfigs, however not every SDK vendor has adopted this workaround.  This post install hook is only needed if you are running Xcode 12 on Intel hardware and wanting to run simulator, and you have a cocoapods dependency that is not Xcode 12 / arm64 compliant.

For further reference:<br>
[https://github.com/CocoaPods/CocoaPods/issues/10104](https://github.com/CocoaPods/CocoaPods/issues/10104)<br>
[https://stackoverflow.com/questions/63607158/xcode-12-building-for-ios-simulator-but-linking-in-object-file-built-for-ios/63955114#63955114](https://stackoverflow.com/questions/63607158/xcode-12-building-for-ios-simulator-but-linking-in-object-file-built-for-ios/63955114#63955114)

