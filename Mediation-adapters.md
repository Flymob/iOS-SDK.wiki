* [AdMob Mediation Adapter](https://github.com/Flymob/Android-SDK/wiki/Mediation-Adapters#admob-mediation-adapter)
* [MoPub Mediation Adapter](https://github.com/Flymob/Android-SDK/wiki/Mediation-Adapters#mopub-mediation-adapter)

AdMob Mediation Adapter
-----------------------

Admob adapter for FlyMob is included in the SDK.

1. Sign in to your AdMob account at https://apps.admob.com.
2. Click the **Monetize** tab.
3. Under **All apps** on the left-hand side, select the app you want to update.
4. Click the link in the **Mediation** column to the right of the ad unit you want to modify. 
![screen shot 2016-06-27 at 13 01 32](https://cloud.githubusercontent.com/assets/6950591/16378068/b6132cde-3c7a-11e6-95e8-dd18d0e53227.png)
5. Click **+ New ad network**.
6. Click **+ Custom event**.
7. Provide the following details:

* **Class Name:** com.google.ads.mediation.FlyMobInterstitialCustomEvent
* **Label:** Enter the name for the custom event. This is used in reporting and cannot be changed later.
* **Parameter:** YOUR_ZONE_ID - 605778 for example
![screen shot 2016-06-27 at 13 09 21](https://cloud.githubusercontent.com/assets/6950591/16378043/853c3ace-3c7a-11e6-94fd-d3bff7a6deae.png)

MoPub Mediation Adapter
-----------------------

MoPub adapter for FlyMob is included in the SDK.

1.Create Custom Native Network in your MoPub account.

* Click "Add a Network" in Networks section.

![1](https://cloud.githubusercontent.com/assets/6950591/16112141/206d17be-33c7-11e6-9275-967f00a75772.png)

* Select "Custom Native Network" in opened dialog.

![2](https://cloud.githubusercontent.com/assets/6950591/16112142/206da378-33c7-11e6-8871-795c43eb874f.png)

2.Fill "Custom Event Class" field with **com.mopub.mobileads.MoPubInterstitialProxy**

3.Provide FlyMob zoneId for "Custom Event Class Data":

```json
{"zone_id":YOUR_ZONE_ID}
```

The result will be as shown below:

![3](https://cloud.githubusercontent.com/assets/6950591/16112143/206da2f6-33c7-11e6-9ad6-4b99741fbeba.png)