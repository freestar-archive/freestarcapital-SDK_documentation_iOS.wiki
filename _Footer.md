# Testing

For iOS, please use our test key **X4mdFv** for all your testing runs and enable test mode true.  You will usually get 100% fill on all ad units.  It is not recommended to use your production key for testing runs as that is strictly prohibited by our partners and bad things may happen to us on the business side of things.  
Do not forget to uninstall and re-install your app when changing keys on your device.

When you are satisfied with your testing, please make a release build with your production key, and turn test mode off.  Publish to store.

 ![](https://freestar.com/wp-content/themes/freestar/assets/meta/favicon-64.png)

 # SKAdNetwork IDs

 iOS 14 changed the way advertising works on iOS devices. Ad effectiveness tracking requires the usage of `SKAdNetwork` APIs. To enable this, `SKAdNetwork` keys should be included in the app's `Info.plist` file.

 Below is a portion of the plist with network keys of Freestar partner SDKs. You may add or remove other networks; all participatin in the `SKAdNetwork` system is opt-in.

 ```
<key>SKAdNetworkItems</key>
<array>
    <dict>
        <key>SKAdNetworkIdentifier</key>
        <string>7953JERFZD.skadnetwork</string>
    </dict>
    <dict>   
         <key>SKAdNetworkIdentifier</key>
         <string>cstr6suwn9.skadnetwork</string>
    </dict>
    <dict>   
         <key>SKAdNetworkIdentifier</key>
         <string>4PFYVQ9L8R.skadnetwork</string>
    </dict>
    <dict>   
         <key>SKAdNetworkIdentifier</key>
         <string>GTA9LK7P23.skadnetwork</string>
    </dict>
    <dict>   
         <key>SKAdNetworkIdentifier</key>
         <string>ludvb6z3bs.skadnetwork</string>
    </dict>
    <dict>   
         <key>SKAdNetworkIdentifier</key>
         <string>ECPZ2SRF59.skadnetwork</string>
    </dict>
    <dict>   
         <key>SKAdNetworkIdentifier</key>
         <string>v9wttpbfk9.skadnetwork</string>
    </dict>
    <dict>   
         <key>SKAdNetworkIdentifier</key>
         <string>4DZT52R2T5.skadnetwork</string>
    </dict>
</array>
 ```

 The keys listed above are for the following partner networks, in order:

 * Mopub
 * GoogleAdmob and GAM
 * AdColony
 * Vungle
 * AppLovin
 * Tapjoy
 * Facebook
 * Unity

