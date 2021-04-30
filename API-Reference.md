## Introduction
Here are all methods and signals available from [AdMob API](AdMob-API)

### Signals:
```GDScript
initialization_complete(status, adapter_name) #when AdMob initializes, can be enum NOT_READY(0) or READY(1)

banner_loaded() #ad finishes loading
banner_destroyed() #banner view is destroyed
banner_failed_to_load(error_code : int) #ad request fails
banner_opened() #ad opens an overlay that
banner_clicked() #when user clicks on ad
banner_closed() # user is about to return to the app after tapping on an ad
banner_recorded_impression() #an impression has been recorded for an ad


interstitial_loaded() #ad finishes loading
interstitial_failed_to_load(error_code : int) #ad request fails
interstitial_opened() #ad is displayed
interstitial_left_application() #user has left the app
interstitial_closed() #interstitial ad is closed

rewarded_ad_loaded() #ad successfully loaded
rewarded_ad_failed_to_load() #ad failed to load
rewarded_ad_opened() #ad is displayed
rewarded_ad_closed() #ad is closed
rewarded_user_earned_rewarded(currency : String, amount : int) #user earner rewarded
rewarded_ad_failed_to_show(error_code) #ad request fails

native_loaded() #native loaded and shows the ad
native_destroyed() #native view destroyed
native_failed_to_load(error_code : int) #ad request fails
native_opened() #ad opens an overlay that
native_clicked() #when user clicks on ad
native_closed() #user is about to return to the app after tapping on an ad
native_recorded_impression() #an impression has been recorded for an ad

consent_form_dismissed() #then the consent is REQUIRED(user in EEA or UK) and user dismissed the form
consent_status_changed(consent_status_message) #get the ConsentStatus
consent_form_load_failure(error_code, error_message) #get the code and message of error to see why form is not loading
consent_info_update_success() #consent information state was updated
consent_info_update_failure(error_code, error_message) #get the code and message of error to see why info update consent fail
```

### Methods
```GDScript
#Private
#-----------------
_initialize() #init the AdMob
_on_AdMob_*() #just to emit signals

#Public
#-----------------
load_banner() #load the banner will make him appear instantly
load_interstitial() #loads the interstitial and make ready for show
load_rewarded() #loads the rewarded and make ready for show
load_native(control_node_to_be_replaced : Control = Control.new()) #load the native will make him appear instantly (native and banner are View in Android and iOS, it is recommended to only use one of them at a time, if you try to use both, the module will not allow it, it will remove the older view

show_interstitial() #shows interstitial
show_rewarded() #shows rewarded

destroy_banner() #completely destroys the Banner View
destroy_native() #completely destroys the Native View

```

<a href="AdMob-API"> <img align="left" src="https://icons.veryicon.com/png/System/Longhorn%20R2/Back%20Button.png" width="100"> </a>

<a href="Android-Plugin"> <img align="right" src="https://images.vexels.com/media/users/3/140916/isolated/preview/15672db1f54c81a30299883644b7327f-orange-round-next-button-by-vexels.png" width="100"> </a>