* [AdMob Mediation Adapter](https://github.com/Flymob/Android-SDK/wiki/Mediation-Adapters#admob-mediation-adapter)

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

* **Class Name:** FlyMobInterstitialAdMobEvent
* **Label:** Enter the name for the custom event. This is used in reporting and cannot be changed later.
* **Parameter:** YOUR_ZONE_ID - 612343 for example
![screen shot 2016-06-27 at 13 09 21](https://cloud.githubusercontent.com/assets/6950591/16378043/853c3ace-3c7a-11e6-94fd-d3bff7a6deae.png)