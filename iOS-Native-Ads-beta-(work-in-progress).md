
# Native Ad

### Medium and Small Native ADs
![ad images](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/native-ad-ipad.png)

Freestar supports the Native Ad unit.  Native ads are well suited for content-based or feed-based apps because developers can actually customize the ad layout to better match their user experience.

### Get Started
<pre>
        @import FreestarAds;
        ...

        self.nativeAd = [[FreestarNativeAd alloc] initWithDelegate:self andSize:FreestarNativeSmall]; //or FreestarNativeMedium
        [self.nativeAd loadPlacement:nil];
        //Note: you may pass in a "placement" parameter in loadPlacement but it requires prior remote staff setup
        
</pre>

Assuming you implemented the `FreestarNativeAdDelegate` protocol: 

```
- (void)freestarNativeClosed;
- (void)freestarNativeFailed:(nonnull FreestarNativeAd *)ad because:(FreestarNoAdReason)reason;
- (void)freestarNativeLoaded:(nonnull FreestarNativeAd *)ad;
- (void)freestarNativeShown:(nonnull FreestarNativeAd *)ad;
```

and set the delegate object on `nativeAd`, when the native ad is ready, the `freestarNativeLoaded:` callback will occur.

<pre>
- (void)freestarNativeLoaded:(nonnull FreestarNativeAd *)ad {
    self.nativeAd.center = self.view.center; //choose the position of your ad within your app view 
    [self.view addSubview:self.nativeAd]
}
</pre>

### Another Way

Another way to display native ads is to put `FreestarNativeAd` directly into your Interface Builder layout by placing a view where you want and assigning its class to be `FreestarNativeAd`.

<b>NOTE: If you choose this route, then you do not need any code in Objective-C or Swift since the ad
will automatically be fetched and displayed.</b>  Also, if you need to set targeting parameters in the 
AdRequest, then please use the programmatic approach (above) and do not put the native ad in the layout. However, to receive the delegate callbacks listed above, you will need to assign the delegate object to the ad from the XIB once it is loaded.

# Native Templates

Freestar supports two native ad templates: **small and medium**

By default, you are not required to modify the native ad templates.  However, if you want to modify, keep reading...

## Modify Small and/or Medium Templates

If you wish to modify the templates, <a href="https://github.com/freestarcapital/SDK_documentation_iOS/tree/master/Native-Ads-Templates">get a copy here</a>.

Get the `Freestar-Native-Medium-Custom.xib` and `Freestar-Native-Small-Custom.xib` files and add them to your App bundle with Xcode. You may them with Interface Builder to better meet your needs. However, when you modify either of the `.xib` files,
_please do not remove any elements, rename any `IBOutlets`, or change the tag property on any element in the hierarchy._ To drop back to using the default Freestar templates, simply remove the custom files from your app bundle.




