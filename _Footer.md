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
