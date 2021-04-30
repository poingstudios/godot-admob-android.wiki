## Introduction
Welcome to the iOS Plugin, here you will know how to:
- [Install](#installing)
- [Develop](#developing)

## Installing
- Download the ```ios-template-v{{ your_godot_version }}.zip``` in the [releases tab](https://github.com/Poing-Studios/Godot-AdMob-Android-iOS/releases/tag/iOS_v3.3%2B).
- Download the [googlemobileadssdkios.zip](https://github.com/Poing-Studios/Godot-AdMob-Android-iOS/releases/download/iOS_v3.3%2B/googlemobileadssdkios.zip) used to build the plugin.
- Extract the content in ```ios-template-v{{ your_godot_version }}.zip``` into ```res://ios/plugins``` directory on your Godot project
- Extract the content in ```googlemobileadssdkios.zip``` into ```res://ios/plugins/admob/lib```, will be like this:
- ![Folder Structure](https://i.imgur.com/Xdj8yqV.png)
- Export the project enabling the `AdMob Plugin`:
- ![Export Project](https://i.imgur.com/4Zm3sjp.png)
- Into your Xcode Project: [Update your GAMENAME-Info.plist file](https://developers.google.com/admob/ios/quick-start#update_your_infoplist), on GADApplicationIdentifier key with a string value of your [AdMob app ID](https://support.google.com/admob/answer/7356431):
![plist](https://i.imgur.com/1tcKXx5.png)
- [Enable SKAdNetwork to track conversions](https://developers.google.com/admob/ios/ios14#skadnetwork):
![SKAdNetwork](https://developers.google.com/admob/images/idfa/skadnetwork.png)
- [Request App Tracking Transparency authorization](https://developers.google.com/admob/ios/ios14#request)
![RequestAuthorization](https://developers.google.com/admob/images/idfa/editor.png)
- (Optional) If you are using UMP, you can add too the [Delay app measurement](https://developers.google.com/admob/ump/ios/quick-start#delay_app_measurement_optional)
![DelayAppMeasurement](https://developers.google.com/admob/images/delay_app_measurement_plist.png)

## Developing 
If you want to develop for the iOS Plugin, you will first need to do these steps:

1. Clone the repository: ```git clone https://github.com/Poing-Studios/Godot-AdMob-Android-iOS.git```.
2. Create 'bin/, lib/, godot/' folders inside `./ios` folder: 
3. Download and unzip Stable Godot extracted headers inside '.ios/godot/ folder '(recommended)
- https://github.com/godotengine/godot-ios-plugins/releases/download/3.3-stable/extracted_headers.zip
4. Download latest Google Mobile Ads SDK (recommended):
- https://developers.google.com/admob/ios/download
5. Unzip the content inside `googlemobileadssdkios.zip` inside `.ios/plugin/admob/lib/`
6. Compile the Source Code using terminal: 
```bash
cd ios
./scripts/release_static_library.sh 3.3 
```
7. Done, just do the [installation step](#installing).


### Understanding the Plugin
- You can develop on `.ios/plugin/admob.xcodeproj`, but we don't recommend to use the binaries builded from Xcode, due doesn't build for all archs: x86_64, arm64 and i386, to build use SCons
- The folder `.ios/plugin/admob/src/module` just have files to add the AdMob as Plugin to Godot (first place where Godot will use the code)
- The folder `.ios/plugin/admob/src/main` contains files that affect the functionality of the Plugin
- The folder `.ios/plugin/admob/src/formats` contains files of ad formats of the AdMob Plugin
- To add methods to be called on AdMob API, you just change the `void AdMob::_bind_methods()` method of `ios/plugin/admob/src/main/admob.mm`, adding more `ClassDB::bind_method("", NULL);`
- To emit signals to AdMob API, you need to use the `Object.call_deferred()`, like: 
```objc
Object *obj = ObjectDB::get_instance(instanceId);
obj->call_deferred("_on_AdMob_interstitial_opened");
```
- The configs files are located on: `./ios/plugin/admob/config/admob.gdip`.
- To know how to change the `.gdip` properly and know more about iOS Plugin we recommend you read the docs of Godot: https://docs.godotengine.org/en/stable/tutorials/platform/ios/ios_plugin.html
- The docs of AdMob used for develop is this: https://developers.google.com/admob/ios/quick-start.

<a href="Android-Plugin"> <img align="left" src="https://icons.veryicon.com/png/System/Longhorn%20R2/Back%20Button.png" width="100"> </a>

<a href="EU-consent"> <img align="right" src="https://images.vexels.com/media/users/3/140916/isolated/preview/15672db1f54c81a30299883644b7327f-orange-round-next-button-by-vexels.png" width="100"> </a>