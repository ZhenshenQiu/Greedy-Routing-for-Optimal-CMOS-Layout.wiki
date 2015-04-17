==Goal==

Android is evolving quickly, and new versions of source code are coming out every other several months. In each version of Android, many new features will be added, some of which are directly related with its security architecture. Moreover, the newer version of Android source code may even use a completely different design in implementing the same feature. From research perspective, "new" designs/features potentially means less of security consideration. It is relatively easier to find out a research idea out of them. Let's learn, discuss and criticize them here. Anyone is welcome to contribute your thoughts and knowledge. 

The goal is to:

# Understand new security related features in each version of Android source code release;
# Identify the potential problems in those new features;
# Discuss and propose new research questions;

==Get Started==
[http://source.android.com/devices/tech/security/index.html Android Security Overview]

[http://source.android.com/devices/tech/security/enhancements42.html Security Enhancements in Android 4.2]

[http://source.android.com/devices/tech/security/enhancements43.html Security Enhancements in Android 4.3]

==Android 4.1==

[http://developer.android.com/about/versions/android-4.1.html Android 4.1 APIs]

* '''Isolated services''':
** Purpose: Run service under its own '''''isolated user ID process''''' that has '''''no permissions''''' of its own.
** Usage:
  <service>
    ...
    android:isolatedProcess="true"
    ...
  </service>

==Android 4.2==

[http://developer.android.com/about/versions/android-4.2.html Android 4.2 APIs]

* '''Content Provider''': No longer exported by default. That is, the default value for the android:exported attribute is now “false". If it’s important that other apps be able to access your content provider, you must now explicitly set android:exported="true".

* '''JavaScript Interface inside WebView''': If your app uses WebView, Android 4.2 adds an additional layer of security so you can more safely bind JavaScript to your Android code. If you set your targetSdkVersion to 17 or higher, you must now add the @JavascriptInterface annotation to any method that you want available to your JavaScript (the method must also be public). If you do not provide the annotation, the method is not accessible by a web page in your WebView when running on Android 4.2 or higher. 

* ''' Google Cloud Messaging (GCM) for Android:'''
** History: Released in Google IO 2012, and according to Goolge IO 2013, around 60% of the applications are using it now. Read the following artical is interested: [http://blog.process-one.net/google-cloud-messaging-update-boosted-by-xmpp/ Android GCM]
** Purpose: Google Cloud Messaging for Android (GCM) is a free service that helps developers send data from servers to their Android applications on Android devices, and upstream messages from the user's device back to the cloud;
** Why GCM: faster, reliable (because it is managed by google); optimization, TTL, synchronization ...
** How to use it: [http://developer.android.com/google/gcm/gs.html Get Started]
** Android system side: [https://developer.android.com/google/gcm/ccs.html GCM Cloud Connection Server (XMPP)]. XMPP is now included into Android architecture as a new system service;
** Server side: [https://developer.android.com/google/gcm/server.html Implementing GCM Server]
** Android Application client side: [Implementing GCM Client Implementing GCM Client]
** Further Thoughts:
*** How to prevent other applications from receiving the messages: An applicationPackage + ".permission.C2D_MESSAGE" permission to prevent other Android applications from registering and receiving the Android application's messages. The permission name must exactly match this pattern—otherwise the Android application will not receive the messages.
*** How to prevent other applications from sending the messages on behalf of XMPP server: A receiver for com.google.android.c2dm.intent.RECEIVE, with the category set as applicationPackage. The receiver should require the com.google.android.c2dm.SEND permission, so that only the GCM Framework can send a message to it.
*** Google is trusted and reliable, but how about application developers ??? They always make mistakes. We could conduct a analysis first to see whether all the developers follow the requirement. If not, there are attacking vectors. It is very similar to the Content Provider cass: previously it is public by default and Google asks each developer to declare permission to protect itself. However, according to previous research work, developers overlook the requirement and leave lots of chances for unauthorized access to their Content Providers.
*** In order to understand the entire process, we need to go throught it once, i.e. set up our own server and use it to send messages to our own applications;
*** XMPP is using broadcast intent to send messages to target applications, previous attacks on intent may apply here. Summary of the existing work on Android Intent:
****[https://www.usenix.org/legacy/event/sec11/tech/full_papers/Felt.pdf Permission Re-Delegation: Attacks and Defenses]
****[http://www4.ncsu.edu/~zwang15/files/NDSS12_Woodpecker.pdf Systematic Detection of Capability Leaks in Stock Android Smartphones]
****[https://engineering.purdue.edu/dcsl/publications/papers/2012/IntercomponentCommunication_DSN2012.pdf An Empirical Study of the Robustness of Inter-component Communication in Android]
****[http://www.enck.org/pubs/NAS-TR-0144-2011.pdf A Study of Android Application Security]
****[http://syssec.at/download/misc/TR-syssec-12-01.pdf Attacking Android's Intent Processing and First Steps towards Protecting it]
****[http://www.eecs.berkeley.edu/~daw/papers/intents-mobisys11.pdf Analyzing Inter-Application Communication in Android]
****[http://www.trust.rub.de/media/trust/veroeffentlichungen/2010/11/13/DDSW2010_Privilege_Escalation_Attacks_on_Android.pdf Privilege Escalation Attacks on Android]

* '''Multiple Users''': Moved to it's own project pages: [[MURP]]

==Android 4.3==

[http://developer.android.com/about/versions/android-4.3.html Android 4.3 APIs]

* '''View Overlay''':
** Purpose: The new ViewOverlay class provides a transparent layer on top of a View on which you can add visual content and which does not affect the layout hierarchy;
** Usage: Refer to the Android 4.3 APIs page;
** Further Thoughts:
*** Play with this feature first to really understand its purpose and all the supported functionalities;
*** Seems to make the clickjacking attacks even easier ???

* '''NotificationListenerService''':
** Purpose: A service that receives calls from the system when new notifications are posted or removed; 
** Usage: To extend this class, you must declare the service in your manifest file with the BIND_NOTIFICATION_LISTENER_SERVICE permission and include an intent filter with the SERVICE_INTERFACE action. A concrete example can be found in the Android 4.3 APIs page;
** Further Thoughts:
*** Previously, in order to access the notification, application needs to declare '''''BIND_ACCESSIBILITY_SERVICE''''', which is an extremely powerful permission. It even allows the application read user's password input from any other applications;
*** It is nice to seperate the privilege of accessing notification using '''''BIND_NOTIFICATION_LISTENER_SERVICE''''' permission;
*** However, now it is possible for applications to dismiss one single/all others' notifications, react to the arrivial or dismiss of a notification, no matter whether they own the notification or not.
*** Dinal of Service: Dismiss all the notifications ???
*** Phishing: Replace one other application's notification with a malicious one ??? For example, retrieve the Facebook notification first, the construct a similar one. The new one has exactly the same content as the original one, except that when user click on it, a malicious activity is launched instead of the Facebook activity. If the forged activity is well designed, and users may input their credentials upon request. But notification always comes with application's icon, is there a way to bypass that ???
*** Data leakage: Similar to the attacks on Clipboard, any content in notification seem to be accessible by other applications with the required permission. If the notification is from a messaging/calendar app, user privacy may be stolen. It is kind of privilege escalation attack, i.e. by taking advantage of one permission, attacker potentially could conduct privileged operation which requires other permissions. 

* '''Restricted Profile''':
** Purpose: On Android tablets, users can now create restricted profiles based on the primary user. When users create a restricted profile, they can enable restrictions such as which apps are available to the profile. A new set of APIs in Android 4.3 also allow you to build fine-grain restriction settings for the apps you develop. For example, by using the new APIs, you can allow users to control what type of content is available within your app when running in a restricted profile environment;
** Nature: Role-Based Access Control (RBAC), improvement on the multi-user feature in Android tablet. Refer to the APIs link for their differences;
** Further Thoughts:
*** Combination with SEAndroid, What can be done ???
*** Because of this feature, APPLock typed of applications may die in the future;
*** Is there a special version of source code specific for Android tablet? If not, is there a way to turn on the multi-user feature on the phone ???
