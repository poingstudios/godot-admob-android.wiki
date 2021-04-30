## 1. Why `AdMob API` is a called "API"?
Because an API helps a software to communicate with other. So the AdMob API helps Godot to communicate with AdMob Plugin, which contains the code to load ads, show ads, and other things.

## 2. What is the difference between `AdMob API` and the `Plugin`?
The `AdMob API` just have methods which helps to communicate with the `Plugin`, to verify if the Plugin exists, to pre-configure the ads and other things. The `Plugin` is like the AdMob itself, he has the core code which allows to show the ads formats for Godot Game.

## 3. Why we need to put the `AdMob API` on `AutoLoad` and `Singleton` and not add on every Scene?
We know that a game can be developed in different ways, there are games that can have only one main scene, but some others that can have several other scenes and having to change over time, if we change the scene and try to start AdMob again the chance of causing a bug or error in AdMob for trying to start again is very big, it may be that two ads appear at the same time, and we will not be able to destroy one of them because generally AdMob ads are `Views` [Android](https://developer.android.com/reference/android/view/View) [iOS](https://developer.apple.com/documentation/uikit/uiview), it is only part of the cell phone system, if we lose the old AdMob instance we can get this type of bug (which is extremely difficult, but possible),

And also: AdMob itself says to initialize only once: [This needs to be done only once, ideally at app launch.](https://developers.google.com/admob/android/quick-start#initialize_the_mobile_ads_sdk)

So what is `Singleton`? 

> Singleton or Singleton Pattern is a design pattern that is used to ensure that a class can only have one concurrent instance. Whenever additional objects of a singleton class are required, the previously created, single instance is provided.

In other words, we will only have one unique instance of AdMob and will be accessible to all Godot Project, in any part of our game we can call `MobileAds.load_interstitial()` and will works!

And why `AutoLoad`? 

To the node `MobileAds` be accessible from all Godot Project so we can call any method easily.

Read more here: https://docs.godotengine.org/en/stable/getting_started/step_by_step/singletons_autoload.html

## 4. Why my real ads are now showing?
This probably is not fault of Plugin, if the tests ads are working them the real ads will appear in one time, theres is a lot of causes for this, check here: https://support.google.com/admob/answer/9469204?hl=en

One good think you need to know: New iOS apps will not show Google ads until they’re listed in the Apple App Store.

To list on Apple App Store faster, open a conversation here: https://groups.google.com/g/google-admob-ads-sdk/

## 5. I need to use EU consent / UMP?
It depends of your app, if you want to publish your app to countries from [European Economic Area (EEA)](https://ec.europa.eu/eurostat/statistics-explained/index.php/Glossary:European_Economic_Area_(EEA)), them the answer is **YES**, if not, it's ok to not have.



<a href="EU-consent"> <img align="left" src="https://icons.veryicon.com/png/System/Longhorn%20R2/Back%20Button.png" width="100"> </a>
