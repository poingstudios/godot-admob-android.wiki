## Introduction
What is API?

According to [RedHat](https://www.redhat.com/en/topics/api/what-are-application-programming-interfaces), an API is:

> An API is a set of definitions and protocols for building and integrating application software. API stands for application programming interface.

> APIs let your product or service communicate with other products and services without having to know how they’re implemented. This can simplify app development, saving time and money. When you’re designing new tools and products—or managing existing ones—APIs give you flexibility; simplify design, administration, and use; and provide opportunities for innovation.

So in summary, AdMob API is a solution that we developed in which we were able to communicate with our AdMob Plugin directly through Godot using our code, being able to load ads, show them, receive error callbacks, among other things.

## Installation

We can install the AdMob API in two ways:

- [Cloning our repository (recommended)](#cloning)
- [Downloading the .ZIP](#downloading-the-zip)

### Cloning
To clone the repository you will need _Git_ installed on your computer, you can use the [Command Line](https://git-scm.com/downloads) or [Graphical user interface](https://desktop.github.com/).

#### Command Line
```git
git clone https://github.com/Poing-Studios/Godot-AdMob-Android-iOS.git
```
or 
```git
gh repo clone Poing-Studios/Godot-AdMob-Android-iOS
```

#### Graphical user interface

1. Go to [main page](https://github.com/Poing-Studios/Godot-AdMob-Android-iOS) of this repository: 
2. Go to `↓ CODE`
3. Click on `Open with GitHub Desktop`
- ![GH Desktop](https://i.imgur.com/jSXEtEB.png)

### Downloading the .ZIP
To download the .ZIP you simple need to go to this link: https://github.com/Poing-Studios/Godot-AdMob-Android-iOS/archive/refs/heads/master.zip

This way is not recommended because if there are updates to the Plugin you will need to download the .ZIP again to get them.

## Finishing the Installation: Copying the `./admob_api/` to your Game Project
After you cloned the repository, you will need now the folder `./admob_api/` inside your Godot game project to use it.

1. Goto `./admob_api/` and copy the folder where you want to, usually we put on `res://`, so will be like: `res://admob_api/`
- ![AdMob API](https://i.imgur.com/h7ez7u9.png)
2. Inside your `Project Settings` add the `res://admob_api/MobileAds.tscn` on `AutoLoad` as `Singleton`
- ![AutoLoad](https://i.imgur.com/TCak3Zi.png)


## Usage 
The usage is pretty simple, after you Copied the `./admob_api/` to your Game Project and added the `res://admob_api/MobileAds.tscn` on `AutoLoad` as `Singleton` you now will be able to call all available function of the API, such as `MobileAds.load_banner()`

### Example: 

```gdscript
MobileAds.load_interstitial() #for interstitial and rewarded you need to first load they
MobileAds.load_rewarded()
MobileAds.show_interstitial() #shows the interstitial and rewarded ad
MobileAds.show_rewarded()	
```

## API Reference
Go check the references of API such as methods and signals, go [here](API-Reference).

## Notes

1. The `AdMob API` will not work until you do not install the Android or iOS Plugin. (next steps)
2. AdMob is enabled by default, you can disable it in `res://admob_api/MobileAds.tscn` by changing the script variables or the scene code: `res://admob_api/MobileAds.gd`, changing the `admob_enabled = true` variable to `admob_enabled = false`.
- ![API Scene](https://i.imgur.com/MkjVVRD.png)
3. We do not recommend you change the code inside the folder `./admob_api/`, if possible just change the script variables, but never their functions or parameters, only do this if you are developing the plugin, if somethings is not working open an [Issue](https://github.com/Poing-Studios/Godot-AdMob-Android-iOS/issues/new/choose) or a [Discussion](discussions).
4. The API just helps you to access the methods of plugin on Android and iOS, the API is not the AdMob itself, the plugin it is.
5. Exists an [AdMob API](https://developers.google.com/admob/api) offered by AdMob, but this API is for you access your AdMob account information via REST API, you can use that directly on [Godot](https://docs.godotengine.org/pt_BR/stable/tutorials/networking/http_request_class.html).


<a href="Getting-Started"> <img align="left" src="https://icons.veryicon.com/png/System/Longhorn%20R2/Back%20Button.png" width="100"> </a>

<a href="API-Reference"> <img align="right" src="https://images.vexels.com/media/users/3/140916/isolated/preview/15672db1f54c81a30299883644b7327f-orange-round-next-button-by-vexels.png" width="100"> </a>