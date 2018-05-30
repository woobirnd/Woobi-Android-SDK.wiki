### General
The instructions described in the previous step are written for Eclipse but a minor difference exists with the Android Studio integration.

### Including the Woobi SDK Jar in your project  
Android Studio uses Gradle in the build process of a project. To include the  Woobi SDK Jar file you must first add the SDK Jar to the project (see below) and then add it to the Gradle compilation order set.  

* Copy the .jar file to clipboard then add it to libs folder. To see libs folder in the project, choose the project from combobox above the folders. Then, right click on the .jar file and click add as a library then choose a module then ok. You can see the .jar file in build.gradle file within dependencies block.

* In order to make sure the ‘application level build.gradle’ file “knows” the 3rd party Jar file (Note: Android Studio projects also have a project level build.gradle file. The file we want to change should be present in the /app folder in your project). The following line tells Gradle to include all jars inside the libs folder in the compilation process, please add it if not already present, inside the dependencies {} declaration:  
`compile fileTree(dir: 'libs', include: ['*.jar’])`

\* Changing the Gradle definitions might have had Android Studio prompt for a synchronization of the files requested with your actual project. In order to proceed you need to allow for this synchronization to take place.

### Building For API 23 And Up
Add this line to your module's gradle file ( inside android { } ): useLibrary 'org.apache.http.legacy'

### Android Support Library v4
Woobi SDK requires that you use the Android support library v4 in your project. Adding it in Android studio is easy, Please update the build.gradle file, mentioned above, as follows:
Inside the dependencies {} declaration:  
`compile 'com.android.support:support-v4:22.+'`  
The + in compile 'com.android.support:support-v4:22.+’ tells Gradle to always use the latest version of the library.  

Note: Gradle might suggest that you use a different targetSdkVersion value for compatibility reasons. This value in our example is 22. Use whichever value is most relevant for you.  

#### Alternative to adding the support library:
A different method to add the support library would be to download it’s jar file. and add it through Project Structure section:
1. In the main drop down menu click File -> Project Structure.
1. Select Modules on the left pane.
1. Choose your project and you will see Dependencies TAB above the third Column.
1. Click on the plus sign in the bottom. Then a tree-based directory chooser dialog will pop up, navigate to your folder containing android-support-v4.jar, press OK.
1. Press OK.