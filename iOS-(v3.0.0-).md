# iOS (v3.0.0+):
- Download the ```ios-template-v{{ your_godot_version }}.zip``` in the releases tab. [STABLE VERSION](https://github.com/Poing-Studios/Godot-AdMob-Android-iOS/releases/tag/iOS_v3.0%2B) and [MONO VERSION](https://github.com/Poing-Studios/Godot-AdMob-Android-iOS/releases/tag/iOS_mono_v3.0%2B)
- Export your game to iOS
- Copy the library ```libgodot.iphone.release.fat.a``` you have downloaded from releases tab inside the exported Xcode project. **You must delete the 'your_project_name.a' (example: AdMob.a) and rename the 'libgodot.iphone.release.fat.a' with "your_project_name.a", should be like: 'AdMob.a'.** 
- ![](https://media2.giphy.com/media/miNlL020ZQYjK4r8e7/giphy.gif)
- Add the following frameworks to the project:
	- Extract the following .framework from [```googlemobileadssdkios.zip```](https://github.com/Poing-Studios/Godot-AdMob-Android-iOS/releases/download/iOS_v3.0%2B/googlemobileadssdkios.zip):
		- GoogleAppMeasurement.framework 
		- GoogleMobileAds.framework
		- GoogleUtilities.xcframework
		- nanopb.xcframework
		- PromisesObjC.xcframework
		- UserMessagingPlatform.xcframework
	- Drag and drop them into frameworks folder in your project
![](https://user-images.githubusercontent.com/20030153/103795860-45cce500-5025-11eb-87ac-18ef6c6c85c2.png)
![](https://user-images.githubusercontent.com/20030153/103795850-42395e00-5025-11eb-88e8-c7ff413c7434.png)
	- Add the following frameworks to the project linking it using the "Build Phases" -> "Link Binary with Libraries" option. These frameworks are already in your computer
		- AppTrackingTransparency | ```Status: (Optional) ``` (if not appear: need to update XCode or SDK version to iOS 14.0)
		- AdSupport | ```Status: (Optional) ```
		- JavaScriptCore | ```Status: (Required) ```
- Add the -ObjC linker flag to Other Linker Flags in your project's build settings:
![-ObjC](https://developers.google.com/admob/images/ios/objc_linker_flag.png)
- [Update your GAMENAME-Info.plist file](https://developers.google.com/admob/ios/quick-start#update_your_infoplist), add a GADApplicationIdentifier key with a string value of your [AdMob app ID](https://support.google.com/admob/answer/7356431):
![plist](https://i.imgur.com/1tcKXx5.png)
- [Enable SKAdNetwork to track conversions](https://developers.google.com/admob/ios/ios14#skadnetwork):
![SKAdNetwork](https://developers.google.com/admob/images/idfa/skadnetwork.png)
- [Request App Tracking Transparency authorization](https://developers.google.com/admob/ios/ios14#request)
![RequestAuthorization](https://developers.google.com/admob/images/idfa/editor.png)
- (Optional) If you are using UMP, you can add too the [Delay app measurement](https://developers.google.com/admob/ump/ios/quick-start#delay_app_measurement_optional)
![DelayAppMeasurement](https://developers.google.com/admob/images/delay_app_measurement_plist.png)


# User Messaging Platform (UMP):
- To use UMP due of EUROPE ePrivacy Directive and the General Data Protection Regulation (GDPR), you first need to do configure your [Funding Choices](https://support.google.com/fundingchoices/answer/9180084).
- If your app is "ForChildDirectedTreatment" then the UMP [won't appear and signals won't work for consent](https://stackoverflow.com/a/63232045), this is normal so don't worry.
- To show personalized or non-personalized ads, then you need to change inside your [AdMob Account](https://apps.admob.com/?utm_source=internal&utm_medium=et&utm_campaign=helpcentrecontextualopt&utm_term=http://goo.gl/6Xkfcf&subid=ww-ww-et-amhelpv4)
![npa-image](https://i.stack.imgur.com/0v1eL.png)