**Table of contents**

* [Introduction](https://github.com/Flymob/iOS-SDK/wiki/s2s-Integration-guide#introduction)
* [Ad request](https://github.com/Flymob/iOS-SDK/wiki/s2s-Integration-guide#ad-request)
* [Request Interstitial ad](https://github.com/Flymob/iOS-SDK/wiki/s2s-Integration-guide#request-interstitial-ad)
    * [Fields description](https://github.com/Flymob/iOS-SDK/wiki/s2s-Integration-guide#fields-description)
    * [Example of request](https://github.com/Flymob/iOS-SDK/wiki/s2s-Integration-guide#example-of-request)
    * [Interstitial response format](https://github.com/Flymob/iOS-SDK/wiki/s2s-Integration-guide#interstitial-response-format)
    * [Interstitial response example](https://github.com/Flymob/iOS-SDK/wiki/s2s-Integration-guide#interstitial-response-example)
* [Request Native Ad](https://github.com/Flymob/iOS-SDK/wiki/s2s-Integration-guide#request-native-ad)
    * [Native response format](https://github.com/Flymob/iOS-SDK/wiki/s2s-Integration-guide#native-response-format)
    * [Native response example](https://github.com/Flymob/iOS-SDK/wiki/s2s-Integration-guide#native-response-example)


## Introduction

This document is intended for partners that are integrating an s2s partner with FlyMob adserver.

## Ad request

Please use JSON for request to server. That means you should use headers like:

Content-Type : application/json

Accept : application/json

## Request Interstitial ad

URI: [http://api.mobads4app.com/req](http://api.mobads4app.com/req)

Query method: POST

### Fields description

<table border=1>
  <tr>
    <th>Object</th>
    <th>Field</th>
    <th>Always passed</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td></td>
    <td>api_version (int)</td>
    <td>yes</td>
    <td>version of server api, if not specified - consider 1. Actual version is 10.</td>
    <td>"api_version" : 10</td>
  </tr>
  <tr>
    <td colspan='5'><b>ad</b></td>
  </tr>
  <tr>
    <td></td>
    <td>appname (string)</td>
    <td>yes</td>
    <td>bundle name</td>
    <td>iOS - "appname": "281237292" Android - "appname": "com.appnam.ppa"</td>
  </tr>
  <tr>
    <td></td>
    <td>orientation (string)
</td>
    <td>no</td>
    <td>orientation of ad - portrait or landscape</td>
    <td>"orientation": "portrait"</td>
  </tr>
  <tr>
    <td></td>
    <td>coppa (bool)
</td>
    <td>no</td>
    <td>USA children protection pact</td>
    <td>"coppa": true</td>
  </tr>
  <tr>
    <td></td>
    <td>zone_id (int)</td>
    <td>yes</td>
    <td>Your FlyMob zone_id </td>
    <td>"zone_id": 12345</td>
  </tr>
  <tr>
    <td></td>
    <td>width (int)</td>
    <td>yes</td>
    <td>placement width</td>
    <td>"width": 320</td>
  </tr>
  <tr>
    <td></td>
    <td>height (int)</td>
    <td>yes</td>
    <td>placement height</td>
    <td>"height": 480</td>
  </tr>
  <tr>
    <td></td>
    <td>dnt (bool)</td>
    <td>no</td>
    <td>do not track</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>mraid (bool)</td>
    <td>no</td>
    <td>mraid ready - true or false</td>
    <td>"mraid": true</td>
  </tr>
  <tr>
    <td></td>
    <td>testing (bool)</td>
    <td>no</td>
    <td>test mode</td>
    <td>"testing": true</td>
  </tr>
  <tr>
    <td colspan='5'><b>user</b></td>
  </tr>
  <tr>
    <td></td>
    <td>ip (string)</td>
    <td>yes</td>
    <td>user ip</td>
    <td>"ip":"127.0.0.1"</td>
  </tr>
  <tr>
    <td></td>
    <td>carrier (string)     </td>
    <td>no</td>
    <td>network operator</td>
    <td>"carrier":"O2"</td>
  </tr>
  <tr>
    <td></td>
    <td>mcc (int)</td>
    <td>no</td>
    <td><a href="http://www.mcc-mnc.com/" target="_blank">MCC</a></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>mnc (int)</td>
    <td>no</td>
    <td><a href='http://www.mcc-mnc.com/' target='_blank'>MNC</a></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>latitude (float)
</td>
    <td>no</td>
    <td>-90.0 ... +90.0, negative is south</td>
    <td>-90.0</td>
  </tr>
  <tr>
    <td></td>
    <td>longitude (float)
</td>
    <td>no</td>
    <td>-180.0 ... +180.0, negative is west</td>
    <td>+180.0</td>
  </tr>
  <tr>
    <td colspan='5'><b>device</b></td>
  </tr>
  <tr>
    <td></td>
    <td colspan='4'><b>ids - (object)</b></td>
  </tr>
  <tr>
    <td></td>
    <td>android_id - (string)</td>
    <td>no*</td>
    <td><a href='https://developer.android.com/reference/android/provider/Settings.Secure.html?hl=ru#ANDROID_ID)' target='_blank'>Android ID</a></td>
    <td>a6c4d4e607cf4e09</td>
  </tr>
  <tr>
    <td></td>
    <td>google_id - (string)</td>
    <td>no*</td>
    <td><a href='https://developer.android.com/intl/ru/google/play-services/id.html' target='_blank'>Google Play ID</a></td>
    <td>5a661588-c93d-4b01-8711-31f97c9d3eca</td>
  </tr>
  <tr>
    <td></td>
    <td>apple_id - (string)</td>
    <td>no*</td>
    <td><a href='https://developer.apple.com/reference/adsupport/asidentifiermanager' target='_blank'>apple advertising id</a></td>
    <td>b2b398d5-726d-4085-b52d-4d2ced3f05bb</td>
  </tr>
  <tr>
    <td></td>
    <td>mac - (string)</td>
    <td>no*</td>
    <td><a href='https://en.wikipedia.org/wiki/MAC_address' target='_blank'>device mac-address</a></td>
    <td>70:72:0d:88:f8:e3</td>
  </tr>
  <tr>
    <td></td>
    <td>imei - (string)</td>
    <td>no*</td>
    <td><a href='https://en.wikipedia.org/wiki/International_Mobile_Station_Equipment_Identity' target='_blank'>device IMEI</a></td>
    <td>358194051697711</td>
  </tr>
  <tr>
    <td></td>
    <td>custom_id - (string)</td>
    <td>no*</td>
    <td>internal partner id</td>
    <td>b2b398d5-726d-4085-b52d-4d2ced3f05bb</td>
  </tr>
  <tr>
    <td></td>
    <td colspan='4'>* should be sent at least one of ids params</td>
  </tr>
  <tr>
    <td></td>
    <td>ua - (string)</td>
    <td>yes</td>
    <td>User Agent</td>
    <td>"ua": "Mozilla/5.0 (Linux; U; Android 4.2.1; en-us; M470BSA Build/JOP40D)"</td>
  </tr>
  <tr>
    <td></td>
    <td>utc_offset - (integer)</td>
    <td>yes</td>
    <td>device timezone offset from UTC in minutes</td>
    <td>180</td>
  </tr>
  <tr>
    <td></td>
    <td>locale - (string)</td>
    <td>yes</td>
    <td>device locale</td>
    <td>"locale":"en_US"</td>
  </tr>
  <tr>
    <td></td>
    <td>os (string)
</td>
    <td>no</td>
    <td>Device operating system derived using the UA from WURFL data base.</td>
    <td>"os": "Android"</td>
  </tr>
  <tr>
    <td></td>
    <td>os_version (string)
</td>
    <td>no</td>
    <td>5.0.2, 4.4.4...</td>
    <td>"os_version": "5.0.2"</td>
  </tr>
  <tr>
    <td></td>
    <td>os_code (int)
</td>
    <td>no</td>
    <td><a href='http://developer.android.com/intl/ru/reference/android/os/Build.VERSION_CODES.html' target='_blank'>OS Codes</a></td>
    <td>"os_code":22</td>
  </tr>
  <tr>
    <td></td>
    <td>type (string)
</td>
    <td>no</td>
    <td>phone, tablet</td>
    <td>"type": "phone"</td>
  </tr>
  <tr>
    <td></td>
    <td>model (string)</td>
    <td>no</td>
    <td>YD201, Yotaphone</td>
    <td>"model": "Yotaphone"</td>
  </tr>
  <tr>
    <td></td>
    <td>width (int)
</td>
    <td>no</td>
    <td>width of screen in pixels</td>
    <td>"width": 320</td>
  </tr>
  <tr>
    <td></td>
    <td>height (int)</td>
    <td>no</td>
    <td>height of screen in pixels</td>
    <td>"height": 480</td>
  </tr>
  <tr>
    <td></td>
    <td>ppi (int)</td>
    <td>no</td>
    <td>pixels per inch</td>
    <td>"ppi":240</td>
  </tr>
  <tr>
    <td></td>
    <td>scale (float)
</td>
    <td>no</td>
    <td><a href='http://developer.android.com/intl/ru/reference/android/util/DisplayMetrics.html#density' target='_blank'>Scale</a></td>
    <td></td>
  </tr>
</table>


### Example of request
```json
{ 
   "ad":{ 
      "appname":"net.app.sample",
      "zone_id":605778 
   },
   "user":{ 
      "ip":"127.0.0.1",
      "carrier":"Vodafone"
   },
   "device":{ 
      "utc_offset":120,
      "locale":"en_US",
      "ids":{
          "android_id":"a6c4d4e607cf4e09",
          "imei":"358194051697711" 
      },
      "ua":"Mozilla\/5.0 (Linux; Android 5.1; F1 Build\/LMY47I; wv) AppleWebKit\/537.36 (KHTML, like Gecko)"
   }
}
```

### Interstitial response format

html - (string, html)

refresh - (int, not used...)

browser - (bool, if false - app link is a link to store)

beacon - (string, impression link)

**In order to properly track number of impressions in statistic please fire up beacon link when you are showing ads.**

### Interstitial response example

```json
{
"browser": false,
"html": "<html> <body> Rich Media HTML5 creative </body> </html>",
"native": null,
"refresh": 0,
"beacon": "http://api.mobads4app.com/beacon.gif?banner=xxxxxxx&p=7rXKtgfJruiLNzudafXksJ0aILr3kBaJc_nb5QgVTDv3p42X6egHMddKKoMy7ie6bMRCCPt3U5yQ0OPXzLwTR9xsYwkfLppXgvRCcT0-2COj1mIUJBbUK4S5poSV21u21S3fXjGS931E-Cty-ZO_ui_X7k1IEClL6R5FbvyIHJshiLZvpA5eYJ4kDe87Vb7MeEA5sDUj3YGpX5oGL07v4IO_4qgeTNPSGUz-fu2fDyIoEeo-9pAkceOLQStWkAHRINXHos7DizF8eUGO3MOqP2KUZu51ogwZ1ZBPEWHko8uk-pePcCyHaTLlPSBteA%3D%3D&zone=xxxxxx"
}
```


## **Request Native Ad**

URI: [http://api.mobads4app.com/req](http://api.mobads4app.com/req)

Query method: POST

**Request format same than interstitial**

### Native response format

refresh - (int, not used...)

browser - (bool, if false - app link is a link to store)

**native**

    beacon - (string, impression link)

    clickurl - (string, link to open)

    cta - (string, call to action)

    icon - (string, link to icon)

    image - (string, link to image)

    rating - (float, rating)

    text - (string, text)

    title - (string, title)


### Native response example
```json
{
    "browser": false,
    "native": {
        "beacon": "http://api.mobads4app.com/beacon.gif?banner=1031688&p=L32GA1YohgjmFos185Dki2YUeuc6pcFw3NHUDalRHB65XSLerCX3nVHQRYc_0T2mUFLDv8BZX7M7wNkM0SUt9UqQm3Yjw7fVBJNmahfUojDVN5OZJ3_hHLJYvmNCOPgCpU4AXq_kCVvzFqkKnEfht_UeCFG55bfc4YKLSvouluALKMPBMqhEP0_UYJytbR2KjyyAnIsB-hbAiksEUJI9uQsvTF5Jz0I0-fP-8v2pl3rh&zone=613296",
        "clickurl": "http://api.mobads4app.com/click?banner=1031688&p=L32GA1YohgjmFos185Dki2YUeuc6pcFw3NHUDalRHB65XSLerCX3nVHQRYc_0T2mUFLDv8BZX7M7wNkM0SUt9UqQm3Yjw7fVBJNmahfUojDVN5OZJ3_hHLJYvmNCOPgCpU4AXq_kCVvzFqkKnEfht_UeCFG55bfc4YKLSvouluALKMPBMqhEP0_UYJytbR2KjyyAnIsB-hbAiksEUJI9uQsvTF5Jz0I0-fP-8v2pl3rh&zone=613296",
        "cta": "Install!",
        "icon": "http://img.inapp-ads.com/www/images/19516b2018fdec36a76cd67bb9ea5245.png",
        "image": "http://img.inapp-ads.com/www/images/c1214c39d473074b3709c8d301c3941c.jpeg",
        "rating": 4.5,
        "text": "New Yandex.Turbo for your mobile phone best choice!",
        "title": "Your browser could work better!"
    },
    "refresh": 0
}
```


