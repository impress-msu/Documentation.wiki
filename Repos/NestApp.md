### [Repo available here](https://github.com/impress-msu/NestApp)

- [Purpose](#purpose)
      - [Goals](#goals)
      - [Past contributors](#past-contributors)
- [Production use](#production-use)
    - [Installation](#installation)
      - [Depdendencies](#depdendencies)
      - [Installation onto an Android device step-by-step](#installation-onto-an-android-device-step-by-step)
    - [Execution](#execution)
- [Development use](#development-use)
    - [Installation](#installation-1)
      - [Depdendencies](#depdendencies-1)
      - [Installation of source code and onto an Android device step-by-step](#installation-of-source-code-and-onto-an-android-device-step-by-step)
    - [Execution](#execution-1)
      - [Manual Testing](#manual-testing)
    - [File breakdown](#file-breakdown)
      - [/app/src/main Explained](#appsrcmain-explained)
    - [Resources and topics of note](#resources-and-topics-of-note)
- [Requirements](#requirements)

# Purpose
The project is meant to be used out in the field with the operator outside and away from the trailer. This repo provides an android app that lets operators use an Android phone or tablet to control the trailer. This simplifies the process to connect and control the trailer, reducing the training necessary for operators.

#### Goals
* Make an installable Android app
* The app works for a vast majority of devices with different operating systems, hardware, and screen sizes
* Android app interface is consistent with the web interface
#### Past contributors
> Spencer Barnes |Email: SWilliamBarnes@gmail.com|GitHub: SpencerWBarnes|\
> Wrote v2. Used a heavy focus on web technology.

> Lauren Orsini |GitHub: LPJune|\
> Claudia Nelson |GitHub: ClaudiaaReneee|\
> Wrote v1. Used a heavy focus on Kotlin and used fragments and activities to maintain connections and UI updates.

<br/>

# Production use
### Installation
#### Depdendencies
* Android device
  * Minimum of Android 6.0 Marshmellow OS _(Tested on Android 10)_
  * Ability to connect to trailer WiFi network
  * Ability to connect to computer via USB
* Computer with app source code and Android Studio
  
#### Installation onto an Android device step-by-step
1) Launch the app source code in Android Studio on a computer with a USB port
2) Connect Android device to the computer via USB cable
3) On the Android device, accept permissions to allow computer to write to the device
4) Allow gradle to complete its build process in Android Studio (visible on the bottom status bar)
5) Set Android Studio to be pointing to the Android device in the debug bar
6) With gradle complete and Android Studio pointing to the correct device, hit the green play button to install

### Execution
Once installed, the user can launch the app like any other app. However, the operation of the app is dependent on being able to connect to the NestMonitor via WiFi meaning the app will launch without this connection, but the user will not be able to progress to the Nest controls page.  
\
The app's first page asks the user to input the exact IPv4 address of the computer running the NestMonitor and NestServer servers. If the user inputs an incorrect IP address, the app will attempt to contact then give a failure message. If the user inputs the correct IP address, the app will load the NestMonitor page. The app will remember the most recent IP entered and display that when launched for convenient reconnects to the same machine.  
\
From the NestMonitor page the user will have access to all input controls, video feeds, and image feeds from the Nest. The app displays the NestMonitor webpage making the UI in the app identical to the UI from the web interface. Look at the wiki page or ReadMe for the NestMonitor for more details on how to use this interface.

<!-- Currently leave this job to the repo's readme, not in the wiki -->
<!-- ### Demonstration
\<Step-by-step with pictures of how it should look when used correctly> -->


<br/>

# Development use
### Installation
#### Depdendencies
* Access to a development computer capable of:
  * Running Android Studio
  * Connecting to an Android device via USB
  * Connecting to a WiFi network
* Access to an Android device with a minimum of Android 6.0 Marshmellow, or a computer capable or running an Android virtual machine
* Ability to run the NestMonitor and NestServer servers on the WiFi network
  
#### Installation of source code and onto an Android device step-by-step
1) Install [Android Studio](https://developer.android.com/studio/) on your development machine
2) Clone this repo's source code
   1) Install [git](https://git-scm.com/downloads) (and [github desktop](https://desktop.github.com/) if you would like a nicer GUI)
   2) Clone the repo using the UI or via command line with git
3) Launch the app source code in Android Studio on a computer with a USB port
4) Point code building an Android device
   1) **Either:** Connect a physical Android device via USB, accept persmissions to allow computer to write to the device, and set Android Studio to be pointing to the Android device in the debug bar
   2) **Or:** In the Android Studio debug bar, select an Android device you would like to emulate and install or set-up the virtual device
5) Allow gradle to complete its build process in Android Studio (visible on the bottom status bar)
6) With gradle complete and Android Studio pointing to the correct device, hit the green play button to install and launch on the device

### Execution
#### Manual Testing
Run the app so the developer can manually manipulate and test the app as if they were an end user.  
**With debugger:** Follow the installation steps above, with the final step to click the green arrow with the debug option.
**Without debugger:** Follow the installation steps above, with the final step to click the hollow green arrow without the debug option. Or click the app after it has been initially installed which can be done connected or disconnected from the development machine.   

### File breakdown
|Path | Description|
|---|---|
|/gradle and /.gradle | These folders and other gradle files represent dependencies management.
|/app/build | Compilation and build process files.
|/app/src/test | Unused
|/app/src/andriodTest | Unused
|/app/src/main | Where the source code and app development lives.

<br/>

#### /app/src/main Explained
|Path | Description|
|---|---|
|AndroidManifest.xml | Config settings for the app.
|/res/drawable | Icon and image files.
|/res/layout | UI design files.
|/res/values | Global config values such as colors, strings, and localization.
|/assets/web | Files for rendering the HTTP view, currently acting as the primary UI.
|/java/com/example/appwrapper/MainActivity.kt | The entry point for the app and the main actor.

### Resources and topics of note
The app as of v2.0 uses a thin client structure. This is to offload dependency from the app to the NestMonitor web view: improving the cross-platform ability of the UI, centralizing all UI interactions to one system, and shifting to a more mature technology.  
\
The app uses HTTP and JavaScript to render its offline UI rather than Kotlin and .xml layouts to improve the consistency between the app's UI and the NestMonitor both in looks and technology. By limiting the use of Kotlin, the project focuses on HTTP, JavaScript, Jinja2, Python, and Flask which are more mature and well documented. In addition, these technologies are more likely to be familiar and accessible for future developers.

\<TODO: Technical topics, useful resources>


<br/>

# Requirements
\<TODO: Using the requirements template, outline the purose and goals outlines above>