## Introduction
Welcome to the Android Plugin, here you will know how to:
- [Install](#installing)
- [Develop](#developing)


## Installing
> This tutorial will only cover Godot version above 3.2.2.
- Download the ```android-?-template-v{{ your_godot_version }}.zip``` in the [releases tab](https://github.com/Poing-Studios/Godot-AdMob-Android-iOS/releases/tag/Android_v3.2.2%2B).
- Enable Android Build Template. [Check the tutorial here](https://docs.godotengine.org/en/stable/getting_started/workflow/export/android_custom_build.html)
- Extract the content in ```android-?-template-v{{ your_godot_version }}.zip``` into ```res://android/plugins``` directory on your Godot project
- Add your [AdMob App ID](https://support.google.com/admob/answer/7356431) to your app's ```res://android/build/AndroidManifest.xml``` file by adding a ```<meta-data>``` tag with name ```com.google.android.gms.ads.APPLICATION_ID```, as shown below.

``` xml
<!-- Sample AdMob app ID: ca-app-pub-3940256099942544~3347511713 -->
<meta-data
	tools:replace="android:value"
	android:name="com.google.android.gms.ads.APPLICATION_ID"
	android:value="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy"/>
```
- (Optional) If you are using UMP, you can add too the [Delay app measurement](https://developers.google.com/admob/ump/android/quick-start#delay_app_measurement_optional) inside ```AndroidManifest.xml``` 

``` xml
<meta-data
	android:name="com.google.android.gms.ads.DELAY_APP_MEASUREMENT_INIT"
	android:value="true"/>
```

- Export the project enabling the `Use Custom Build` and `AdMob Plugin`:
- ![Export Project](https://i.imgur.com/MPbnmoD.png)

## Developing 
If you want to develop for the Android Plugin, you will first need to do these steps:

1. Clone the repository: ```git clone https://github.com/Poing-Studios/Godot-AdMob-Android-iOS.git```.
2. Download the `.aar` library for Android plugins: https://downloads.tuxfamily.org/godotengine/ (download the version you are developing, [for example](https://downloads.tuxfamily.org/godotengine/3.3/godot-lib.3.3.stable.release.aar)).
3. Rename the `.aar` downloaded to `godot-lib.aar`. (from `godot-lib.VERSION.stable.release.aar` will become `godot-lib.aar`).
4. Copy the `godot-lib.aar` to `./android/admob/godot-lib/` folder.
5. Using Terminal go to `./android/admob` folder and run this command: `gradlew build`.
```bash
cd android/admob
gradlew build
```
6. If everything goes well, will have `.aar` files on `./android/admob/admob/build/outputs/aar` folder, these files are the plugin just do the [installation step](#installing).

### Understanding the Plugin

- The main file to work is the `AdMob.java` file, which contains all logic of the Plugin, is located on: `./android/admob/admob/src/main/java/com/poing/admob/AdMob.java`
- If you want to add more methods to the Plugin, you need to change the method: ```getPluginMethods()```, adding more String to the List return.
- All name methods inside return `getPluginMethods()` are public methods of Plugin, like: 
```java
public void load_banner(final String pAdUnitId, final int pPosition, final String pSize)
```
- To emit signals to AdMob API, you need to use the `GodotLib.calldeferred()`, like: 
```java
GodotLib.calldeferred(aInstanceId, "_on_AdMob_banner_failed_to_load", new Object[]{adError.getCode()});
```
- If you want to add or change something of `AndroidManifest.xml`, is located here: `./android/admob/admob/src/main/AndroidManifest.xml`
- We strong recommend you read how to create Android plugins: https://docs.godotengine.org/pt_BR/stable/tutorials/plugins/android/android_plugin.html
- The docs of AdMob used for develop is this: https://developers.google.com/admob/android/quick-start.


<a href="Android-Plugin"> <img align="left" src="https://icons.veryicon.com/png/System/Longhorn%20R2/Back%20Button.png" width="100"> </a>

<a href="iOS-Plugin"> <img align="right" src="https://images.vexels.com/media/users/3/140916/isolated/preview/15672db1f54c81a30299883644b7327f-orange-round-next-button-by-vexels.png" width="100"> </a>