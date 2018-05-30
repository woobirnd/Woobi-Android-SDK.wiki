### Download
Download Woobi Android SDK Jar file  
Adding the android support library:
Woobi's SDK and the demo app use the ‘android-support’ library V4. In case the support library is missing in your project, right click on your project root directory ‘Android Tools’ -> Add support library…

### Integrate
Adding the woobi jar to your project Build Path  
These are the main steps required in order to add the SDK to your build path.  
1. Copy the ‘woobi_android_sdk.jar’ into the library directory in your Android project, which is usually located in the root directory of your project (if it doesn't exist please create one). 
1. Add woobi_android_sdk.jar to your build path.  

### Editing your manifest file:
After the SDK has been successfully added to the project’s build Path, add the following permissions inside the root element of the manifest file:  
`<uses-permission android:name="android.permission.INTERNET" />`  
`<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />`  
`<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />`  

Add the Woobi activities to the application tag:  
`<activity
    android:name="com.woobi.view.VideoExitQueryDialogActivity"
    android:configChanges="orientation|screenSize"
    android:theme="@android:style/Theme.Translucent.NoTitleBar" />`  

`<activity
    android:name="com.woobi.sourcekit.vast.activity.VastVideoActivity"
    android:configChanges="orientation|screenSize"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />` 
 
`<activity
    android:name="com.woobi.sourcekit.vast.activity.WoobiEndCard"
    android:configChanges="orientation|screenSize"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />`  

`<activity
    android:name="com.woobi.sourcekit.vast.activity.VastVideoPopupActivity"
    android:configChanges="orientation|screenSize"
    android:screenOrientation="landscape"
    android:theme="@android:style/Theme.Translucent.NoTitleBar" />`

Proguarding a project that contains Woobi:  
Add this line to your .pro file: `-keep class com.woobi.** { *; }`