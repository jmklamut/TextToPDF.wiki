# Table of Contents

1. [Design Overview](#design-overview)
2. [Preliminary Design Verification](#preliminary-design-verification)
3. [Design Implementation](#design-implementation)
4. [Design Testing](#design-testing)
5. [Summary, Conclusions and Future Work](#summary-conclusions-and-future-work)
6. [Final Presentation](#final-presentation)

---

## Design Overview

You can find a high level description of this App by looking through the rest of the Wiki, but I will give a brief explanation here. Textidence started as an idea that a friend suggested to me: converting text messages in your sms app to pdf format on your phone. There are text to pdf converters out there, but most are not mobile applications or they are too hard to use. This was a 6 week project due to the complexity of figuring out how to access texts on your phone, converting a file to a pdf format, and writing the code in general. Additionally, I am not an Android user so downloading the emulator took a bit of time. More so, I never have created a mobile app. This is also my first project where I used TypeScript, which is a subset of JavaScript.

## Preliminary Design Verification

To make sure this app actually would be possible to develop, I split up my design verification into four steps:
1. Being able to retrieve text files from the phones system
1. Being able to parse through the file in the phone
1. Being able to create a pdf dynamically

For the first step, I figured out that every android system has a sms database in there internal directory. However, in order to access the directory, you need to be able to root your Android phone. Thankfully, the emulator I was using was pre rooted but I figured out how to root your phone regardless using an app called Magisk. See Textidence Full Documentation for more info. I then used a react native component called 'react-native-sqlite-storage'. Using there openDatabase function, I was able to open a database file ready for SQLite commands. I confirmed this by printing the file success statement in the terminal. Through this process I learned that in order to open a file, you need to change some permission settings in the xml file of your device(see image). Once I figure out how to open database files, I went onto the next step of the preliminary design.<br>

![Permission](https://github.com/jmklamut/TextToPDF/assets/60929205/705edf68-bb5a-4134-acfa-8a8d5263d8fb)

For the second step, I tested being able to parse through a database. I learned that by also using 'react-native-sqlite-storage', you can write SQLite commands in a react native component. I tested this component by taking a db file and printing the content of the db file after every function until I go the result I wanted. As seen in the photo, I parsed through every the file and print out every line. Once I printed the values I printed where as expected, I moved onto the third step of the preliminary design.<br>

![test db](https://github.com/jmklamut/TextToPDF/assets/60929205/71e2059c-45cd-41e0-b55f-e114fff3af0a)
![JSON](https://github.com/jmklamut/TextToPDF/assets/60929205/418e0101-dcfb-46d9-a37d-a64e935a3c89)

For the third step of the preliminary design, I tested being able to generate a pdf file. Using the "react-native-html-to-pdf" library, I created a simple pdf by using the provided functions defined in the library. I also wanted to show the pdf to the user once it was generated so I found an additional npm called 'react-native-file-viewer'. With this library, I created a function that opens the pdf once it is generated. These functions utilities error catching so whenever something went wrong I was informed of the error. This is how I found out that on Android devices 11+ a mime type must be specified for this library to work. To get around this, I specified the type on in the android device xml. 

![openPDFcode](https://github.com/jmklamut/TextToPDF/assets/60929205/fabe3b44-0c35-422f-8d49-5af6a56bf161)
![pdfshowing](https://github.com/jmklamut/TextToPDF/assets/60929205/0f1a9f03-a35a-4c56-a2c2-47a44a2dca1a)
![Open PDF](https://github.com/jmklamut/TextToPDF/assets/60929205/a514a66c-6009-4d32-9a00-6fab5c37bdae)

The last step of the preliminary design was to make sure all the UI components were working correctly. This part was mostly figuring out how to work with style sheets, and a dropdown component by manually changing margins or setting the position of every element. After a couple hours though I had the UI complete. One of the more difficult task was importing the Oswald font I used for the "Textidence" title text(at least with my Typescript experience). I had to change to add the assest to the App's json file to get it working. For the dropdown, I used an npm dropdown library called 'react-native-dropdown-element'. I first used a set of dummy data, and created a example dropdown that was provided in the libraries website. Once I got this dropdown working and styled to fit the app, I added the actual phone numbers in the json to it.

![dropdown_test](https://github.com/jmklamut/TextToPDF/assets/60929205/17ea7cc5-64ed-47da-a853-d6cebeaf1ba0)
![Test Dropdown](https://github.com/jmklamut/TextToPDF/assets/60929205/e303aad1-50b6-4259-ace7-79725007ba15)


All of the libraries I used for this project are located at this website here: https://www.npmjs.com/



## Design Implementation


- Provide an overview of the overall system.
- List all r
- elevant subcomponents developed/used.
- Discuss notable aspects of your design or design practices.
- Explain your design process and challenges faced.

## Design Testing

- Write a summary of testing results from the final prototype.
- Explain the test plan, procedures, and outcomes.
- Include photos of the assembled prototype and testing results.
- Document the debugging process and challenges.
- Address any unsuccessful attempts and how you remedied them.
- Include references to demonstration videos.

## Summary, Conclusions and Future Work

- Provide a brief summary of your project.
- Discuss conclusions and changes for future design iterations.

 However, I was never able to fully get this part working as even though I would put the correct file directory, it would always pull from a default directory. I tried different solutions such as changing security permissions:     
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_SMS" />
however I still had no luck. If I had to go back, I would have tried to create this app in Android Studio itself. As I wanted to create the app using React Native, I may have been able to access this db if I created the app in Android Studio's editor. Besides this drawback, I can access the database to the phone directly using adb shell commands also seen in the Textidence Full Documentation tab.

## Final Presentation

- Choose between an in-person demonstration or a recorded video presentation.
- Clearly state the requirements for each option.
- Emphasize that the recorded presentation should be comprehensive.