# Activity lifecycle
- the activity life cycle is a set of stated through which an activity migrates. the activity lifecycle begins shen the activity is first created and ends when the activity is destroyed
- As the user navigated between activities and inside and outside of your app, each activity moves between stateds in the activity lifecycle.
-Each state in the activity lifecycle has a corresponding callback method you can override in your Activity class
there are seven lifecycle methods
onCreate() onStart() onPause() onRestart() onResume() onStop() onDestroy()
- To add behavior that occurs when your activity transitions into a lifecycle state , override that states callback method
- To add skeleton override methods to your classes in Android Studio, select Code >> Override Methids or press control+o
# Logging with Log
- the android logging API and specifically the Log Class , enalbes you to wirte short messages that are displayed in the Logcat within Android Studio.
- Use Log.i() to write an infomational message. this method takes two arguments : the log tag, typically the name of the class, and the log message a short string
- Use the Logcat pane in Android Studio to view the system logs including the messages you write
#Logging with Timber
Timber is Logging liberay with several advantages over the Android logging API . In Particular the Timber library:
-Generated the log tag for you based on the class name
-Helps avoid shoing logs in a release version of your Android app
-Allows for integration with crash reporting libraries

To use Timber add its dependency to your Gradle file and extend the Application class to initalize it
-Application is a bas class that contains global application state for your entire app there is a default Application class that is used by Android if you dint specify one. you can create your own Application subcalss ti initlise app wide libraries such as Timber 
- Add your custom Application class to your app by adding the android:name attribute to the <application>element in the android manifest. do not forget todo this!
-Use Timber.i() to wirte log message with Timber .  this method only takes one argument: the message to write. the log tag the name of the class is added for you automaticaaly


https://medium.com/androiddevelopers/the-android-lifecycle-cheat-sheet-part-i-single-activities-e49fd3d202ab

https://medium.com/androiddevelopers/the-android-lifecycle-cheat-sheet-part-ii-multiple-activities-a411fd139f24
