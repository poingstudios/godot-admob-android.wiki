## Introduction

Words of [Google](https://developers.google.com/admob/ump/android/quick-start#introduction):
> Under the Google EU User Consent Policy, you must make certain disclosures to your users in the European Economic Area (EEA) and obtain their consent to use cookies or other local storage, where legally required, and to use personal data (such as AdID) to serve ads. This policy reflects the requirements of the EU ePrivacy Directive and the General Data Protection Regulation (GDPR).

So to do that, we need to `Obtain Consent with the User Messaging Platform(UMP)`, this Plugin already supports EU consent with UMP for Android and iOS is already configured to you, just make sure the Plugin is working so the UMP will work too.

The UMP is not mandatory, you can release your app for Europe without it, [but maybe they will require you for enable this](https://www.google.com/about/company/user-consent-policy) specially if your app become popular, 
![Captura de Tela 2021-01-18 às 11 21 45](https://user-images.githubusercontent.com/20030153/104926844-67ac5d00-597f-11eb-8258-834999bdb977.png)

To make this appear for you App, you need to change your App's Funding Choices: https://support.google.com/fundingchoices/answer/9180084, if you do not, UMP will not appear for your App, it is appearing by default because the default configuration is with test ID, and the test ID is configured to appear by Funding Choices (This is only on iOS, on Android will give [this error](https://stackoverflow.com/questions/65134891/android-consent-information-publisher-misconfiguration) even with test ID, to test the UMP with Android you need to change your Apps's Funding Choices).

## Notes

- If your app is "ForChildDirectedTreatment" then the UMP [won't appear and signals won't work for consent](https://stackoverflow.com/a/63232045), this is normal so don't worry.
- To show personalized or non-personalized ads, then you need to change inside your [AdMob Account](https://apps.admob.com/?utm_source=internal&utm_medium=et&utm_campaign=helpcentrecontextualopt&utm_term=http://goo.gl/6Xkfcf&subid=ww-ww-et-amhelpv4)
![npa-image](https://i.stack.imgur.com/0v1eL.png)
- If you set `is_test_europe_user_consent = true`, then will always appear the UMP when you launch your app, only put `true` if you want to test the UMP.
- The IDFA will [only appear once](https://developers.google.com/admob/ump/ios/quick-start#reset_consent_state), theres not how to change it. To make it appear more than once for the user, he will need to reinstall the app:
- ![Captura de Tela 2021-04-29 às 20 25 40](https://user-images.githubusercontent.com/20030153/116630127-13732a80-a929-11eb-8342-7df83fed32a8.png)


<a href="iOS-Plugin"> <img align="left" src="https://icons.veryicon.com/png/System/Longhorn%20R2/Back%20Button.png" width="100"> </a>

<a href="Question-and-Answers"> <img align="right" src="https://images.vexels.com/media/users/3/140916/isolated/preview/15672db1f54c81a30299883644b7327f-orange-round-next-button-by-vexels.png" width="100"> </a>