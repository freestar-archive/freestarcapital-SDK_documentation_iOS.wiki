## Overview
<a href="https://github.com/freestarcapital/SDK_documentation_iOS/wiki/SPM-Change-Log-and-Version-Matrix">SPM Change Log and Version Matrix</a>

Freestar provides an effective ad mediation solution. The Freestar mediation method is universal auction, not the traditional waterfall. Universal auction is more sophisticated than waterfall and provides, by far, the best eCPM. This document describes how to integrate the Freestar SDK into your SwiftUI iOS app quickly and easily. This repo is a fully integrated SwiftUI iOS sample app. Feel free to clone it, install the appropriate Swift Package Manager (SPM) dependencies, open with Xcode and run it on a device.

<blockquote>
  Note: You can remotely toggle on/off any of the following ad providers as you see fit using our web dashboard.  
  <i>All</i> applicable providers are enabled by default.
</blockquote>

<table>
  <tr><td>Ad Provider</td><td>SDK Version</td><td>Ad Unit Types</td></tr>
  <tr>  <td>Admob</td> <td>9.2.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Google Ads Manager</td> <td>9.2.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Nimbus</td> <td>1.10.5</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>TAM (Amazon Publisher Services)</td> <td>4.4.3.3</td>  <td>Fullscreen Interstitial, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Prebid</td> <td>2.0.0.6</td>  <td>Banner 300x250, Banner 320x50</td> </tr>
</table>

<h2>Project Setup</h2>
<h3>SPM Repositories</h2>

| Partner  | SPM URL |
| ------------- | ------------- |
| Core  | https://gitlab.com/freestar/spm-freestarads-core  |
| Admob  | https://gitlab.com/freestar/spm-freestarads-admob.git  |
| GAM  | https://gitlab.com/freestar/spm-freestarads-gam.git  |
| Prebid  | https://gitlab.com/freestar/spm-freestarads-prebid.git  |
| TAM  | https://gitlab.com/freestar/spm-freestarads-tam.git  |
| Nimbus  | https://gitlab.com/freestar/spm-freestarads-nimbus.git  |

***

<h3>Using Xcode to add partner SPM packages</h2>

Adding a new SPM package to your project is an easy 4-step process for each adapter package.  Please see below:

1. Xcode --> File --> Add Packages

![Add Packages](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/swiftui/add_package.png)

2. Searching sources
<br>
Note: It is recommended to use the dependency rule &#8594; <i>Up to Next Major Release</i> to ensure you always get the latest stable release.

![Searching sources](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/swiftui/searching_sources.png)

3. Confirm Add Package

![Confirm](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/swiftui/confirm.png)

4. Done

![Done](https://github.com/freestarcapital/SDK_documentation_iOS/blob/master/images/swiftui/done.png)

5.  Repeat steps (#1-4) for each SPM partner package your account manager has approved for integration.

[Continue Integration Steps Here](https://github.com/freestarcapital/SDK_documentation_iOS/wiki/Freestar-Ads-Mediation-Swift-iOS#infoplist)