* [Getting started](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#getting-started)
    * [Requirements and Dependencies](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#requirements-and-dependencies)
    * [Installation](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#installation)
        * [Manual](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#manual)
        * [Cartage](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#cartage)
        * [Known issues](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#known-issues)
* [Usage](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#usage)
    * [Interstitial](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#interstitial)
        * [Integration](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#integration)
        * [Conclusion](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#conclusion)
    * [Native](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#native)
        * [Integration](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#native)
    * [Rewarded Video](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#rewarded-video)
        * [Integration](https://github.com/Flymob/iOS-SDK/wiki/FlyMob-iOS-SDK-(Swift)#rewarded-video)

## Getting started
### Requirements and Dependencies
* iOS 8+
* Allow arbitrary loads for iOS 9+ in project **info.plist** file:
![](https://cloud.githubusercontent.com/assets/1261116/16084221/051bb8a6-3329-11e6-998b-c62ff5239e57.png)

### Installation
#### Manual
1. Download and unzip the FlyMob iOS SDK
2. Drag and drop **FlyMob.framework** into your project (check the *"Copy items into destination group's folder"* option)
3. Add FlyMob.framework to **Embedded Binaries** section
![](https://cloud.githubusercontent.com/assets/1261116/16084222/06ee55a8-3329-11e6-9815-68039e73d52f.png)

#### Cartage
1. Add `github "Flymob/iOS-SDK" >= 1.4.3` in your Cartfile
2. Run `carthage update --platform iOS`
3. Drag the built .framework binaries into your application’s Xcode project

#### Known issues
FlyMob SDK distributed as fat binary it means that framework contains executables for all architectures including i386 and x86_64. It is important to know when uploading to the AppStore. So you need to strip extra architectures. Add the following script to `Build phases`:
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
1. Import FlyMob SDK in your View Controller. To listen optional events you can also implement **FlyMobInterstitialDelegate** protocol:

    ```swift
    import FlyMobSDK
    
    extension TestViewController : FlyMobInterstitialDelegate {
    // Handle delegate methods here
    }
    ```
2. The FlyMob SDK provides a custom class, **FlyMobInterstitial**, that handles fetching and displaying fullscreen interstitial ads. To ensure a smooth experience, you should pre-fetch the content as soon as your View Controller is ready, then display it if the fetch was successful. In the View Controller in which you want to show the interstitial ad, declare a **FlyMobInterstitial** instance variable:

    ```swift
    let interstitial = FlyMobInterstitial.init(zoneID: 934103)
    ```
3. Inside **viewWillAppear(_ animated: Bool)** method assign(optional) **FlyMobInterstitialDelegate** and prefetch interstitial ad:

    ```swift
    interstitial.delegate = self
    interstitial.loadAd()
    ```
4. There are several **optional** delegate methods:

    ```swift
    optional public func interstitialDidLoadAd(_ interstitial: FlyMobInterstitial!)

    optional public func interstitialDidFail(toLoadAd interstitial: FlyMobInterstitial!, error: Error!)

    optional public func interstitialDidShow(_ interstitial: FlyMobInterstitial!)

    optional public func interstitialDidClick(_ interstitial: FlyMobInterstitial!)

    optional public func interstitialDidClose(_ interstitial: FlyMobInterstitial!)

    optional public func interstitialDidExpire(_ interstitial: FlyMobInterstitial!)
    ```
5. If fetch was successful you can present interstitial ad with **showFromViewController(viewController: UIViewController!)** method:

    ```swift
    if interstitial.isReady
    {
        interstitial.show(from: self)
    }
    ```

#### Conclusion
Keep in mind following steps:
* In your **viewWillAppear(_ animated: Bool)** method, call **loadAd()** to begin prefetching the ad. It’s important to fetch interstitial ad content before you plan to show it, since it often incorporates rich media and may take some time to load. We suggest prefetching when your View Controller is ready, but you may also choose to do it based on events in your app, like beginning a game level.
* When you receive load in your delegate method, you can display your ad. Also you can check if your ad is loaded by **isReady** method. If the ad was loaded, but expired by time, you'll receive **interstitialDidExpire(_ interstitial: FlyMobInterstitial!)** event in your delegate.
* You can add logic to the other interstitial lifecycle methods to handle what should happen when your user interacts with the ad.

### Native
<div id='id-integrationnative'/>
#### Integration
1. Import FlyMob SDK in your View Controller. To listen optional events you can also implement **FlyMobNativeAdDelegate** protocol:

    ```swift
    import FlyMobSDK
        
    extension TestViewController : FlyMobNativeAdDelegate {
    // Handle delegate methods here
    }
    ```
2. Use **FlyMobNativeAd** class to fetch native ad:

    ```swift
    let nativeAd = FlyMobNativeAd.init(zoneID: 934107)
    ...
    nativeAd.shouldPreloadImage = true
    nativeAd.shouldPreloadIcon = true
    nativeAd.delegate = self
        
    nativeAd.loadAd()
    ```
3. Optional delegate methods:

    ```swift
    optional public func nativeAdDidLoad(_ nativeAd: FlyMobNativeAd!)

    optional public func nativeAdDidFail(toLoad nativeAd: FlyMobNativeAd!, error: Error!)

    optional public func nativeAdDidShow(_ nativeAd: FlyMobNativeAd!)

    optional public func nativeAdDidClick(_ nativeAd: FlyMobNativeAd!)

    optional public func nativeAdDidExpire(_ nativeAd: FlyMobNativeAd!)
    ```
4. When your ad successfully you can get all necessary data:

    * **iconURL**
    * **imageURL**
    * **image** - will be nil if **shouldPreloadImage = false** 
    * **icon** - will be nil if **shouldPreloadIcon = false** 
    * **cta**
    * **rating**
    * **text**
    * **title**
5. In order to enable handle the impression and the click automatically you must register the ad's view with the FlyMobNativeAd instance. You should call **registerView(view: UIView)**. Please note that if your NativeAd container will not be registered by **registerView(view: UIView)**, ad impression will not be counted. (It is thought that ad was shown, if it was on the screen at least 1 second).

### Rewarded Video
#### Integration
1. Import FlyMob SDK in your View Controller. To listen optional evens you can also implement **FlyMobRewardedVideoDelegate** protocol:

    ```swift
    import FlyMobSDK
    
    extension TestViewController : FlyMobRewardedVideoDelegate {
    // Handle delegate methods here
    }
    ```
2. The FlyMob SDK provides a custom class, **FlyMobRewardedVideo**, that handles fetching and displaying rewarded videos. To ensure a smooth experience, you should pre-fetch the content as soon as your View Controller is ready, then display it if the fetch was successful. In the View Controller in which you want to show the interstitial ad, declare a **FlyMobRewardedVideo** instance variable:

    ```swift
    let rewardedVideo = FlyMobRewardedVideo.init(zoneID: 759265)
    ```
3. Inside **viewWillAppear(_ animated: Bool)** method instantiate **FlyMobRewardedVideo** and prefetch ad:

    ```swift
    rewardedVideo = self
    rewardedVideo.loadAd()
    ```
4. There are several **optional** delegate methods:

    ```swift
    optional public func rewardedVideoDidLoadAd(_ rewardedVideo: FlyMobRewardedVideo!)

    optional public func rewardedVideoDidFail(toLoadAd rewardedVideo: FlyMobRewardedVideo!, error: Error!)

    optional public func rewardedVideoDidShow(_ rewardedVideo: FlyMobRewardedVideo!)

    optional public func rewardedVideoDidComplete(_ rewardedVideo: FlyMobRewardedVideo!)

    optional public func rewardedVideoDidStart(_ rewardedVideo: FlyMobRewardedVideo!)

    optional public func rewardedVideoDidClose(_ rewardedVideo: FlyMobRewardedVideo!)

    optional public func rewardedVideoDidExpire(_ rewardedVideo: FlyMobRewardedVideo!)
    ```
5. If fetch was successful you can present interstitial ad with **show(from viewController: UIViewController!)** method:

    ```swift
    if rewardedVideo.isReady
    {
        rewardedVideo.show(from: self)
    }
    ```

#### Conclusion
Keep in mind following steps:
* In your **viewWillAppear(_ animated: Bool)** method, call **loadAd** to begin prefetching the ad. It’s important to fetch rewarded video content before you plan to show it, since it often incorporates rich media and may take some time to load. We suggest prefetching when your View Controller is ready, but you may also choose to do it based on events in your app, like beginning a game level.
* When you receive load in your delegate method, you can display your ad. Also you can check if your ad is loaded by **isReady()** method. If the ad was loaded, but expired by time, you'll receive **rewardedVideoDidExpire(_ rewardedVideo: FlyMobRewardedVideo!)** event in your delegate.
* You can add logic to the other rewarded video lifecycle methods to handle what should happen when your user interacts with the ad.