* [Getting started](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#getting-started)
    * [Requirements and Dependencies](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#requirements-and-dependencies)
    * [Installation](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#installation)
        * [Manual](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#manual)
        * [Cartage](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#cartage)
        * [Known issues](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#known-issues)
* [Usage](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#usage)
    * [Interstitial](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#interstitial)
        * [Integration](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#integration)
        * [Conclusion](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#conclusion)
    * [Native](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#native)
        * [Integration](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#native)
    * [Rewarded Video](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#rewarded-video)
        * [Integration](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Objective-C)#rewarded-video)

### Requirements and Dependencies
* iOS 8+
* Allow arbitrary loads for iOS 9+ in project **info.plist** file:
![](https://cloud.githubusercontent.com/assets/1261116/16084221/051bb8a6-3329-11e6-998b-c62ff5239e57.png)

## Getting started
### Installation
#### Manual
1. Download and unzip the FlyMob iOS SDK
2. Drag and drop **FlyMob.framework** into your project (check the *"Copy items into destination group's folder"* option)
3. Add FlyMob.framework to **Embedded Binaries** section. (Don’t drag it into the “Linked Frameworks and Libraries” section; Xcode will add it there automatically.)
![](https://cloud.githubusercontent.com/assets/1261116/16084222/06ee55a8-3329-11e6-9815-68039e73d52f.png)

#### Cartage
1. Add `github "Flymob/iOS-SDK"` in your Cartfile
2. Run `carthage update --platform iOS`
3. Drag the built .framework binaries into your application’s Xcode project

#### Known issues
FlyMob SDK distributed as fat binary it means that framework contains executables for all architectures including i386 and x86_64. It is important to know this when uploading to Appstore. So you need to strip extra architectures. Add the following script to `Build phases`:
```bash
APP_PATH="${TARGET_BUILD_DIR}/${WRAPPER_NAME}"

find "$APP_PATH" -name '*.framework' -type d | while read -r FRAMEWORK
do
    FRAMEWORK_EXECUTABLE_NAME=$(defaults read "$FRAMEWORK/Info.plist" CFBundleExecutable)
    FRAMEWORK_EXECUTABLE_PATH="$FRAMEWORK/$FRAMEWORK_EXECUTABLE_NAME"

    EXTRACTED_ARCHS=()

    for ARCH in $ARCHS
    do
        lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
        EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
    done

    lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
    rm "${EXTRACTED_ARCHS[@]}"

    rm "$FRAMEWORK_EXECUTABLE_PATH"
    mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"

done
```

Or you can strip framework manually using command: `lipo -remove i386 -remove x86_64 FlyMobSDK.framework/FlyMobSDK -output FlyMobSDKLight`

## Usage
### Interstitial
#### Integration
1. Import FlyMob SDK in your View Controller. To listen optional evens you can also implement **FlyMobInterstitialDelegate** protocol:

    ```objc
    #import <FlyMobSDK/FlyMobSDK.h>
    
    @interface TestViewController ()
    <
        FlyMobInterstitialDelegate
    >
    ```
2. The FlyMob SDK provides a custom class, **FlyMobInterstitial**, that handles fetching and displaying fullscreen interstitial ads. To ensure a smooth experience, you should pre-fetch the content as soon as your View Controller is ready, then display it if the fetch was successful. In the View Controller in which you want to show the interstitial ad, declare a **FlyMobInterstitial** instance variable:

    ```objc
    @property(nonatomic, strong) FlyMobInterstitial *interstitial;
    ```
3. Inside **viewWillAppear:** method instantiate **FlyMobInterstitial** and prefetch interstitial ad:

    ```objc
    _interstitial = [FlyMobInterstitial interstitialWithZoneID:659830];
    _interstitial.delegate = self;
    [_interstitial loadAd];
    ```
4. There are several **optional** delegate methods:

    ```objc
    -(void)interstitialDidLoadAd:(FlyMobInterstitial *)interstitial;
        
    -(void)interstitialDidFailToLoadAd:(FlyMobInterstitial *)interstitial error:(NSError *)error;
     
    -(void)interstitialDidShow:(FlyMobInterstitial *)interstitial;
     
    -(void)interstitialDidClick:(FlyMobInterstitial *)interstitial;
     
    -(void)interstitialDidExpire:(FlyMobInterstitial *)interstitial;
     
    -(void)interstitialDidClose:(FlyMobInterstitial *)interstitial;
    ```
5. If fetch was successful you can present interstitial ad with **showFromViewController:** method:

    ```objc
    if (_interstitial.isReady)
    {
        [_interstitial showFromViewController:self];
    }
    ```

#### Conclusion
Keep in mind following steps:
* In your **viewWillAppear:** method, call **loadAd** to begin prefetching the ad. It’s important to fetch interstitial ad content before you plan to show it, since it often incorporates rich media and may take some time to load. We suggest prefetching when your View Controller is ready, but you may also choose to do it based on events in your app, like beginning a game level.
* When you receive load in your delegate method, you can display your ad. Also you can check if your ad is loaded by **isReady** method. If the ad was loaded, but expired by time, you'll receive **interstitialDidExpire:** event in your delegate.
* You can add logic to the other interstitial lifecycle methods to handle what should happen when your user interacts with the ad.

### Native
<div id='id-integrationnative'/>
#### Integration
1. Import FlyMob SDK in your View Controller. To listen optional evens you can also implement **FlyMobNativeAdDelegate** protocol:

    ```objc
    #import <FlyMobSDK/FlyMobSDK.h>
        
    @interface TestViewController ()
    <
        FlyMobNativeAdDelegate
    >
    ```
2. Use **FlyMobNativeAd** class to fetch native ad:

    ```objc
    @property(nonatomic, strong) FlyMobNativeAd *nativeAd;
    ...
    _nativeAd = [FlyMobNativeAd nativeAdWithZoneID:624470];
    _nativeAd.shouldPreloadImage = YES;
    _nativeAd.shouldPreloadIcon = YES;
    _nativeAd.delegate = self;
        
    [_nativeAd loadAd];
    ```
3. Optional delegate methods:

    ```objc
    -(void)nativeAdDidLoadAd:(FlyMobNativeAd *)nativeAd;
        
    -(void)nativeAdDidFailToLoadAd:(FlyMobNativeAd *)nativeAd;
        
    -(void)nativeAdDidShow:(FlyMobNativeAd *)nativeAd;
        
    -(void)nativeAdDidClick:(FlyMobNativeAd *)nativeAd;
        
    -(void)nativeAdDidExpire:(FlyMobNativeAd *)nativeAd;
    ```
4. When your ad successfully you can get all necessary data:

    * **iconURL**
    * **imageURL**
    * **image** - will be nil if **shouldPreloadImage = NO** 
    * **icon** - will be nil if **shouldPreloadIcon = NO** 
    * **cta**
    * **rating**
    * **text**
    * **title**
5. In order to enable handle the impression and the click automatically you must register the ad's view with the FlyMobNativeAd instance. You should call **registerView:**. Please note that if your NativeAd container will not be registered by **registerView:**, ad impression will not be counted. (It is thought that ad was shown, if it was on the screen at least 1 second).

### Rewarded Video
#### Integration
1. Import FlyMob SDK in your View Controller. To listen optional evens you can also implement **FlyMobRewardedVideoDelegate** protocol:

    ```objc
    #import <FlyMobSDK/FlyMobSDK.h>
    
    @interface TestViewController ()
    <
        FlyMobRewardedVideoDelegate
    >
    ```
2. The FlyMob SDK provides a custom class, **FlyMobRewardedVideo**, that handles fetching and displaying rewarded videos. To ensure a smooth experience, you should pre-fetch the content as soon as your View Controller is ready, then display it if the fetch was successful. In the View Controller in which you want to show the interstitial ad, declare a **FlyMobRewardedVideo** instance variable:

    ```objc
    @property(nonatomic, strong) FlyMobRewardedVideo *rewardedVideo;
    ```
3. Inside **viewWillAppear:** method instantiate **FlyMobRewardedVideo** and prefetch ad:

    ```objc
    _rewardedVideo = [FlyMobRewardedVideo rewardedVideoWithZoneID:659830];
    _rewardedVideo.delegate = self;
    [_rewardedVideo loadAd];
    ```
4. There are several **optional** delegate methods:

    ```objc
    -(void)rewardedVideoDidLoadAd:(FlyMobRewardedVideo *)rewardedVideo;

    -(void)rewardedVideoDidFailToLoadAd:(FlyMobRewardedVideo *)rewardedVideo
                                  error:(NSError *)error;

    -(void)rewardedVideoDidShow:(FlyMobRewardedVideo *)rewardedVideo;

    -(void)rewardedVideoDidComplete:(FlyMobRewardedVideo *)rewardedVideo;

    -(void)rewardedVideoDidStart:(FlyMobRewardedVideo *)rewardedVideo;

    -(void)rewardedVideoDidClose:(FlyMobRewardedVideo *)rewardedVideo;

    -(void)rewardedVideoDidExpire:(FlyMobRewardedVideo *)rewardedVideo;
    ```
5. If fetch was successful you can present interstitial ad with **showFromViewController:** method:

    ```objc
    if (_rewardedVideo.isReady)
    {
        [_rewardedVideo showFromViewController:self];
    }
    ```

#### Conclusion
Keep in mind following steps:
* In your **viewWillAppear:** method, call **loadAd** to begin prefetching the ad. It’s important to fetch rewarded video content before you plan to show it, since it often incorporates rich media and may take some time to load. We suggest prefetching when your View Controller is ready, but you may also choose to do it based on events in your app, like beginning a game level.
* When you receive load in your delegate method, you can display your ad. Also you can check if your ad is loaded by **isReady** method. If the ad was loaded, but expired by time, you'll receive **rewardedVideoDidExpire:** event in your delegate.
* You can add logic to the other rewarded video lifecycle methods to handle what should happen when your user interacts with the ad.