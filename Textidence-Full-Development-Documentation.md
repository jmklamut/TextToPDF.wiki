## Table of Contents
- [Introduction](#Introduction)
- [Setup](#setup)
- [Accessing Text Messages/Rooting a Phone](#Accessing-Text-Messages/Rooting-a-Phone)
- [Parsing](#parsing)
- [Creating-the-UI](#creating-the-ui)
- [Generating-The-Pdf](#generating-the-pdf)
- [Conclusion](#conclusion)

## Introduction
The inspiration of this application stems from a close friend. As a lawyer, they encountered the challenge of preparing well-documented text messages for presentation in court to advocate for their clients. While existing apps do offer text-to-PDF conversion, they often fall short in terms of the precise format and style required for legal acceptability. Consequently, my friend resorted to the process of manually emailing images of text conversations to themselves, transforming these snapshots into court-appropriate PDFs. It begs the question: What if there were an app designed specifically for this purpose? I set out on creating an android app for my friend all while taking proper documentation.

## Setup/Installation
For this project, I wanted to use React as it is a very sought after in the field of software development. I went to the React Native website([An Internal Link](https://reactnative.dev/docs/environment-setup)) and followed the installation steps I summarized down below.
1. Install Node.js and Java SDK 11 using Chocolatey
1. Install Android Studio to run your Virtual Android
1. Once Android Studio is installed, go the the SDK Manager and install Android 13 along with Android SDK Tools
1. Go to the Environment Variables in Windows and make an ANDROID_HOME variable that has the path to the SDK folder located in your Application Data
1. While in Environmental Variables, make a new path with the location of the platform tools in Android Studio
1. Create a new project in React and start your Android Virtual Machine

After following these steps you should have a similar window as seen in the image.<br>

![image](https://github.com/jmklamut/TextToPDF/assets/60929205/922c4159-5abf-4792-a72f-823400a140bf)


## Accessing Text Messages/Rooting a Phone
The first problem when accessing text messages is security. With this being said, this leaves the app with some constraints:

1. This app will only work on android apps because I am only able to access the root directory of an android phone through Windows
1. This app will only work on rooted phones due to permission restrictions.

The next question is how do root your android device? Thankfully for my project, I am working on an Android Virtual Device that is preinstalled with Google API's so my emulator came "pre-rooted". However, I took the time to learn how to root a phone that doesn't utilize these API's. The best way to root your phone is to first download Magisk on your phone. You can download the app by following the instructions in this github repository: 
(https://github.com/newbit1/rootAVD)

Once you have that set up, make sure that the phone setting is in debugger mode by going to Settings -> About -> Click on Build Number 7 times
After that, go to System -> Debugger Options -> turn on USB Debugging. Additionally, make sure to turn on [SharedUID] Shell in the SuperUser section of Magisk to be able to communicate as a root user in a adb shell. Once you have done the these steps your phone should be rooted!<br>

![debugger options](https://github.com/jmklamut/TextToPDF/assets/60929205/d8cc5ee6-d79a-4e2e-b39b-ea71b00c97e9)
![superuser](https://github.com/jmklamut/TextToPDF/assets/60929205/571f4aa8-76a5-4fc8-ba64-4d526acf2083)



Using the command line, I use a shell to access the phones internal files. After typing "adb shell" then "su" into a terminal, I gain root access to all files on my android emulator. I then typed in the following cd commands to find the text messages:

1. cd data
1. cd data
1. cd com.android.providers.telephony
1. cd databases

This is where I ran onto a problem, the message data is stored in a file called mmssms.db which is a db database. I tried to open it using cat but I get the the gibberish in the photo provided.<br>

![FailedTextMessageAccess](https://github.com/jmklamut/TextToPDF/assets/60929205/85a4910e-8325-4744-bac4-2f7abb82a2ff)

The solution I came up with is to use SQLite which comes with most android phones. If not, you can download it from there official website: (https://www.sqlite.org/download.html) and then type "adb push (path of sqlite3) (path you want to store sqlite3 on phone)".

After this you can use SQlite3 by typing "sqlite3 (db file)". Using sqlite3, I was able to access test message information along with message details.

![textaccess](https://github.com/jmklamut/TextToPDF/assets/60929205/72917320-7c51-40dd-a9bc-f482767659c8)

I actually open the db file in a react enviroment, I used react-native-sqlite-storage to open the database using the openDataBase function that comes with the library. I created a separate class for this See phone below. <br>

![JSON](https://github.com/jmklamut/TextToPDF/assets/60929205/ba8907ff-49de-4a95-9ddd-0a1f14a2629a)

## Parsing

After retrieving the file using react-native-sqlite-storage, the next step is to parse through the database file. We can do this by using some react-native components. Using the react-native-sqlite-storage, we can execute sqlite commands in db files in a React Native component. Due to the fact that the sms db file compose of multiple tables, we have to specify which table we want the info from. After looking in the file manually, all the info that would be relative for a court case is in the SMS table. Therefore, we execute "Select * From SMS;". The next logical step is to store this info. To do this, I created an empty list. As I parse through the database file, I push each row into the list. I then set this list to a global json varibale for the app to use anywhere in the program. I put this component called a useEffect which is a React function that executes only once at the beginning of the application.<br>

![useEffect](https://github.com/jmklamut/TextToPDF/assets/60929205/1dd36857-eb90-4452-9d83-667f21261d6f)

## Creating the UI

Know that I have the json content, my next step was to create a UI. I created the UI using an html element displayed in the return function of the App.tsx class.

The top section of the app introduces a blue-colored title area, proudly displaying the app's name, "TEXTIDENCE," in white Oswald font which I had to download from a third party. This compelling title is nestled within a black rectangular background featuring rounded corners. Commanding 20% of the screen height, the title section serves as a visually distinctive header, adding an element of sophistication to the overall layout.

Directly below the title section lies a button container housing the key action button, labeled "Generate PDF." This button, with its light blue background, applied padding, and rounded corners, is centered within the container. In react, I had to use a TouchableOpacity element and set the onPress property to the function I called handleButtonClick which generates the pdf.

An integral component of the user interface, the Dropdown element, allowing users to select a phone number from the loaded SMS data. I found this dropdown component from an outside source in npm called react-native-element-dropdown. The container requires a changing element in its value and onChange properties. This is were I took advantage of React's useState function which is essentially a changing variable. This variable will be essential when generating the pdf.

All of these elements are styled using the stylesheets which are css snippets for html components. This allows flexibility between different elements. To see the UI in action along with the app see the conclusion section of this page.<br>

![Interface](https://github.com/jmklamut/TextToPDF/assets/60929205/7a77e6ee-172e-4c2f-ba2c-47a4dae4b42d)

## Generate The Pdf

In the final phase of the project, the UI integrates the functionality to generate PDF reports. When a user selects a phone number from the dropdown menu and triggers the "Generate PDF" button, the app initiates the generatePdf function. This function harnesses the capabilities of the npm library, "react-native-html-to-pdf."
 
Upon execution, the generatePdf function filters through the JSON content obtained from the SMS database, focusing on the selected phone number. It extracts relevant data, line by line, creating a curated set of information. Subsequently, the function dynamically constructs an HTML element, incorporating data from the chosen phone number. These dynamically generated HTML elements are then integrated into the PDF report. 

Using "react-native-html-to-pdf", the app achieves a streamlined and efficient process of transforming user-selected data into a structured PDF document. The app will then display the pdf after generation for sharing or downloading. Furthermore, the pdf will be stored in the phones file system.<br>

![dynamic html](https://github.com/jmklamut/TextToPDF/assets/60929205/a5eb3476-7522-4b96-a41e-cf40b6dff591)
![pdf generated](https://github.com/jmklamut/TextToPDF/assets/60929205/ddd1f430-decd-4e3e-8cf9-7008272b45b9)

## Conclusion

As a project that started out as a request from a friend, I have achieved the basic functionality of converting text messages to pdfs on an Android phone. However, this application is far from perfect. The app is not completely dynamic as it pulls from a default directory even though I have the directory set as the location of the mmssms.db file. Therefore, I have to copy and paste this file in the default directory every time I want to truly update the app. Doing some further research, I could have made my app using Android Studio's ide so I would have access to android.database.sqlite.SQLiteDatabase instead of working in react-native-sqlite-storage and running that script from one of there virtual devices. This would have definitely worked better since android.database.sqlite.SQLiteDatabase was developed by Android Studio. Additionally, I could have tried to use an older virtual device as it would have had less strict security. Besides this obvious drawback, I would have also liked to create a section where a user can choose what info to see in the pdf. Eventually, however, I want to create an ios version of the app. This will be more of a challenge since Apple has some extreme security measures such as API access, and read write privileges. As I continue working on this project, this section will become smaller and smaller.




