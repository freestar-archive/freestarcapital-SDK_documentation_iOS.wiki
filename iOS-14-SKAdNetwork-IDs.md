

 iOS 14 changed the way advertising works on iOS devices. Ad effectiveness tracking requires the usage of `SKAdNetwork` APIs. To enable this, `SKAdNetwork` keys should be included in the app's `Info.plist` file.

 Below is a portion of the plist with network keys of Freestar partner SDKs. You may add or remove other networks; all participation in the `SKAdNetwork` system is opt-in.

 ```
<?xml version="1.0" encoding="UTF-8"?><!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
    "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <array>

        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>7953JERFZD.skadnetwork</string>
        </dict>
        <!-- admob -->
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
            <string>578prtvx9j.skadnetwork</string>
        </dict>
        <!-- facebook -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>v9wttpbfk9.skadnetwork</string>
        </dict>

        <!-- facebook -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>n38lu8286q.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>4DZT52R2T5.skadnetwork</string>
        </dict>

        <!-- UNITY ADS -->
        <dict><!-- Criteo Corp -->
            <key>SKAdNetworkIdentifier</key>
            <string>hs6bdukanm.skadnetwork</string>
        </dict>
        <dict><!-- Criteo SA (Manage.com) -->
            <key>SKAdNetworkIdentifier</key>
            <string>9RD848Q2BZ.skadnetwork</string>
        </dict>
        <dict><!-- Maiden Marketing Pvt Ltd.  -->
            <key>SKAdNetworkIdentifier</key>
            <string>zmvfpc5aq8.skadnetwork</string>
        </dict>
        <dict><!-- Realtime Technologies GmbH -->
            <key>SKAdNetworkIdentifier</key>
            <string>4468km3ulz.skadnetwork</string>
        </dict>
        <dict><!-- Spyke Media GmbH -->
            <key>SKAdNetworkIdentifier</key>
            <string>44n7hlldy6.skadnetwork</string>
        </dict>
        <dict><!-- Unity Technologies -->
            <key>SKAdNetworkIdentifier</key>
            <string>4DZT52R2T5.skadnetwork</string>
        </dict>
        <dict><!-- AdColony, Inc. -->
            <key>SKAdNetworkIdentifier</key>
            <string>4PFYVQ9L8R.skadnetwork</string>
        </dict>
        <dict><!-- Persona.ly LTD -->
            <key>SKAdNetworkIdentifier</key>
            <string>44jx6755aq.skadnetwork</string>
        </dict>
        <dict><!-- Centro Inc. -->
            <key>SKAdNetworkIdentifier</key>
            <string>3sh42y64q3.skadnetwork</string>
        </dict>
        <dict><!-- BYTEMOD PTE. LTD-global -->
            <key>SKAdNetworkIdentifier</key>
            <string>22mmun2rn5.skadnetwork</string>
        </dict>
        <dict><!-- Jampp LTD -->
            <key>SKAdNetworkIdentifier</key>
            <string>YCLNXRL5PM.skadnetwork</string>
        </dict>
        <dict><!-- Aarki, Inc. -->
            <key>SKAdNetworkIdentifier</key>
            <string>4FZDC2EVR5.skadnetwork</string>
        </dict>
        <dict><!-- Chartboost, Inc. -->
            <key>SKAdNetworkIdentifier</key>
            <string>F38H382JLK.skadnetwork</string>
        </dict>
        <dict><!-- LoopMe Ltd -->
            <key>SKAdNetworkIdentifier</key>
            <string>5lm9lj6jb7.skadnetwork</string>
        </dict>
        <dict><!-- Bidmachine -->
            <key>SKAdNetworkIdentifier</key>
            <string>wg4vff78zm.skadnetwork</string>
        </dict>
        <dict><!-- LifeStreet Corporation -->
            <key>SKAdNetworkIdentifier</key>
            <string>t38b2kh725.skadnetwork</string>
        </dict>
        <dict><!-- mkhoj Solutions Private Limited -->
            <key>SKAdNetworkIdentifier</key>
            <string>WZMMZ9FP6W.skadnetwork</string>
        </dict>
        <dict><!-- Remerge GmbH -->
            <key>SKAdNetworkIdentifier</key>
            <string>2U9PT9HC89.skadnetwork</string>
        </dict>
        <dict><!-- Appier Inc.  -->
            <key>SKAdNetworkIdentifier</key>
            <string>v72qych5uu.skadnetwork</string>
        </dict>
        <dict><!-- Smadex SL -->
            <key>SKAdNetworkIdentifier</key>
            <string>ppxm28t8ap.skadnetwork</string>
        </dict>
        <dict><!-- Mintegral -->
            <key>SKAdNetworkIdentifier</key>
            <string>KBD757YWX3.skadnetwork</string>
        </dict>
        <dict><!-- DATASEAT LTD -->
            <key>SKAdNetworkIdentifier</key>
            <string>M8DBW4SV7C.skadnetwork</string>
        </dict>
        <dict><!-- Adikteev SA -->
            <key>SKAdNetworkIdentifier</key>
            <string>ydx93a7ass.skadnetwork</string>
        </dict>
        <dict><!-- Apptimus LTD -->
            <key>SKAdNetworkIdentifier</key>
            <string>lr83yxwka7.skadnetwork</string>
        </dict>
        <dict><!-- Google LLC -->
            <key>SKAdNetworkIdentifier</key>
            <string>cstr6suwn9.skadnetwork</string>
        </dict>
        <dict><!-- REVX TECHNOLOGY PRIVATE LIMITED -->
            <key>SKAdNetworkIdentifier</key>
            <string>5a6flpkh64.skadnetwork</string>
        </dict>
        <dict><!-- Moloco, Inc -->
            <key>SKAdNetworkIdentifier</key>
            <string>9T245VHMPL.skadnetwork</string>
        </dict>
        <dict><!-- BYTEMOD PTE. LTD-CN -->
            <key>SKAdNetworkIdentifier</key>
            <string>238da6jt44.skadnetwork</string>
        </dict>
        <dict><!-- Beeswax -->
            <key>SKAdNetworkIdentifier</key>
            <string>c6k4g5qg8m.skadnetwork</string>
        </dict>
        <dict><!-- Triapodi Ltd. -->
            <key>SKAdNetworkIdentifier</key>
            <string>mlmmfzh3r3.skadnetwork</string>
        </dict>
        <dict><!-- Unity Technologies -->
            <key>SKAdNetworkIdentifier</key>
            <string>bvpn9ufa9b.skadnetwork</string>
        </dict>
        <dict><!-- Liftoff Mobile, Inc. -->
            <key>SKAdNetworkIdentifier</key>
            <string>7UG5ZH24HU.skadnetwork</string>
        </dict>
        <dict><!-- Sabio Mobile Inc. -->
            <key>SKAdNetworkIdentifier</key>
            <string>GLQZH8VGBY.skadnetwork</string>
        </dict>
        <dict><!-- YouAppi Inc -->
            <key>SKAdNetworkIdentifier</key>
            <string>3RD42EKR43.skadnetwork</string>
        </dict>
        <dict><!-- ADTIMING TECHNOLOGY PTE. LTD. -->
            <key>SKAdNetworkIdentifier</key>
            <string>488r3q3dtq.skadnetwork</string>
        </dict>
        <dict><!-- Kidoz Ltd. -->
            <key>SKAdNetworkIdentifier</key>
            <string>v79kvwwj4g.skadnetwork</string>
        </dict>
        <dict><!-- Snap Inc. -->
            <key>SKAdNetworkIdentifier</key>
            <string>424M5254LK.skadnetwork</string>
        </dict>
        <dict><!-- RTBHouse Pte LTD -->
            <key>SKAdNetworkIdentifier</key>
            <string>8s468mfl3y.skadnetwork</string>
        </dict>
        <dict><!-- PubNative GMBH -->
            <key>SKAdNetworkIdentifier</key>
            <string>TL55SBB4FM.skadnetwork</string>
        </dict>
        <dict><!-- CrossInstall -->
            <key>SKAdNetworkIdentifier</key>
            <string>prcb7njmu6.skadnetwork</string>
        </dict>
        <dict><!-- ScaleMonk Inc. -->
            <key>SKAdNetworkIdentifier</key>
            <string>av6w8kgt66.skadnetwork</string>
        </dict>
        <dict><!-- SPOTAD LTD -->
            <key>SKAdNetworkIdentifier</key>
            <string>f73kdq92p3.skadnetwork</string>
        </dict>

        <!--MOPUB-->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>22mmun2rn5.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>2u9pt9hc89.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>3qy4746246.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>3rd42ekr43.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>3sh42y64q3.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>4468km3ulz.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>44jx6755aq.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>4fzdc2evr5.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>523jb4fst2.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>5a6flpkh64.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>5l3tpt7t6e.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>5lm9lj6jb7.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>737z793b9f.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>7953jerfzd.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>7rz58n8ntl.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>7ug5zh24hu.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>8s468mfl3y.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>97r2b46745.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>9rd848q2bz.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>9t245vhmpl.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>9yg77x724h.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>av6w8kgt66.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>bvpn9ufa9b.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>c6k4g5qg8m.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>cg4yq2srnc.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>cj5566h2ga.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>f38h382jlk.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>f73kdq92p3.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>ggvn48r87g.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>gvmwg8q7h5.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>hs6bdukanm.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>kbd757ywx3.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>klf5c3l5u5.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>m8dbw4sv7c.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>mlmmfzh3r3.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>mls7yz5dvl.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>mtkv5xtk9e.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>n66cz3y3bx.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>n9x2a789qt.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>nzq8sh4pbs.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>p78axxw29g.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>ppxm28t8ap.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>prcb7njmu6.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>pu4na253f3.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>t38b2kh725.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>u679fj5vs4.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>uw77j35x4d.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>v72qych5uu.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>w9q455wk68.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>wzmmz9fp6w.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>xy9t38ct57.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>yclnxrl5pm.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>z4gj7hsk7h.skadnetwork</string>
        </dict>

        <!-- Vungle -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>GTA9LK7P23.skadnetwork</string>
        </dict>
        <!--  Adikteev  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>ydx93a7ass.skadnetwork</string>
        </dict>
        <!--  Aarki  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>4FZDC2EVR5.skadnetwork</string>
        </dict>
        <!--  AdColony  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>4PFYVQ9L8R.skadnetwork</string>
        </dict>
        <!--  Appier  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>v72qych5uu.skadnetwork</string>
        </dict>
        <!--  Appreciate  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>mlmmfzh3r3.skadnetwork</string>
        </dict>
        <!--  Beeswax  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>c6k4g5qg8m.skadnetwork</string>
        </dict>
        <!--  Jampp  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>YCLNXRL5PM.skadnetwork</string>
        </dict>
        <!--  LoopMe  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>5lm9lj6jb7.skadnetwork</string>
        </dict>
        <!--  MyTarget  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>n9x2a789qt.skadnetwork</string>
        </dict>
        <!--  Pubnative  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>TL55SBB4FM.skadnetwork</string>
        </dict>
        <!--  Remerge  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>2U9PT9HC89.skadnetwork</string>
        </dict>
        <!--  RTB House  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>8s468mfl3y.skadnetwork</string>
        </dict>
        <!--  Sabio  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>GLQZH8VGBY.skadnetwork</string>
        </dict>
        <!--  Webeye  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>22mmun2rn5.skadnetwork</string>
        </dict>
        <!--  YouAppi  -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>3RD42EKR43.skadnetwork</string>
        </dict>

        <!-- applovin -->
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>2u9pt9hc89.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>4468km3ulz.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>4fzdc2evr5.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>7ug5zh24hu.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>8s468mfl3y.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>9rd848q2bz.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>9t245vhmpl.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>av6w8kgt66.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>f38h382jlk.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>hs6bdukanm.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>kbd757ywx3.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>ludvb6z3bs.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>m8dbw4sv7c.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>mlmmfzh3r3.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>prcb7njmu6.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>t38b2kh725.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>tl55sbb4fm.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>wzmmz9fp6w.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>yclnxrl5pm.skadnetwork</string>
        </dict>
        <dict>
            <key>SKAdNetworkIdentifier</key>
            <string>ydx93a7ass.skadnetwork</string>
        </dict>
    </array>
</plist>
 ```

 The keys listed above are for the following partner networks:

 * Mopub
 * GoogleAdmob and GAM
 * AdColony
 * Vungle
 * AppLovin
 * Tapjoy
 * Facebook
 * Unity

