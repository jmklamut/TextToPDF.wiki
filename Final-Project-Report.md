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
1. Being able to read a db file system on your device and accessing your phones internal files
1. Being able to parse through the file in the phone
1. Being able to create a pdf dynamically
1. Creating the UI elements

For the first step, I figured out that you can use adb shell to access android internal files. However, in order to access the directory, you need to be able to root your Android phone. Thankfully, the emulator I was using was pre rooted, but I figured out how to root your phone regardless using an app called Magisk. See Textidence Full Documentation for more info. I then used the adb shell to access the text message files directly from the terminal using sqlite3. I read in the file information using sqlite3 commands. Through this process I learned that in order to open a file, you need to change some permission settings in the xml file of your device(see image). Once I figure out how to open database files using the terminal, I went onto the next step of the preliminary design.<br>


![Permission](https://github.com/jmklamut/TextToPDF/assets/60929205/705edf68-bb5a-4134-acfa-8a8d5263d8fb)
![textaccess](https://github.com/jmklamut/TextToPDF/assets/60929205/87c47bd0-534f-4247-b44e-e26f237a4708)

For the second step, I tested being able to parse through a database. I learned that by using 'react-native-sqlite-storage', you can write SQLite commands in a react native component. I tested this component by taking a db file and printing the content of the db file after every function until I got the result I wanted. As seen in the photo, I parsed through the file and print out every line. Once I confirmed the printed values were as expected, I moved onto the third step of the preliminary design.<br>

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

After designing some of the individual software components, it was time to put them all together to create the whole app. As seen in the rest of my github documentation, I have already provided design documentation however I will write a high level explanation of my code here as well. We are looking at the App.tsx file in for reference. 

The code initializes state variables using the useState hook to manage SMS data (jsonContent) and the selected phone number (selectedValue). The useEffect hook is utilized to fetch SMS entries from the local database when the component mounts. The useEffect function only runs once when the App is opened or reloaded.

Inside the useEffect function, a db variable is constructed from the function provided from the dService tsx class. The class utilizing the react-native-sqlite-storage library. The enablePromise(true) statement is used to configure the SQLite database to enhance the readability of the file and leverages promises. A promise in typescript is an object that represents an operation that hasn't completed yet but is expected in the future. Subsequently, the module defines a function named getDBConnection, marked as asynchronous with the async keyword, indicating its return as a promise. The primary purpose of this function is to establish a connection to the SQLite database. Within the getDBConnection function, the openDatabase function is used to retrieve a db file in a specific directory in the android file system. In this case it is retrieving the data "mmssms.db" file from "/data/data/com.android.providers.telephony/databases/". The openDatabase function is crucial for initiating the database connection process. I will ultimately have problems with this part of my project. A further explanation is provided in the Design Testing section of this page. In the getDBConnection are also a success and error handling system that either prints an error or prints a a successful message to the console. Overall, the dService class has one function that returns a database file.

![DService](https://github.com/jmklamut/TextToPDF/assets/60929205/854a6933-29a0-4efa-836f-724ec61eb0be)

Continuing after the db variable in the useEffect function, an empty list is created to hold all of the data values when parsing through the db file. The following transcation function opens SQL commands on the db file and the executeSql function executes a SQL command. In this project, the command is "SELECT * FROM SMS" retrieves all data from the SMS table in the db file. The results of the command are then looped through inserting each of the rows into in the previously mentioned empty list. If no errors where encountered, the list is set to the jsonContent through the setJsonContent useState. If an error was found, a message prints to the terminal. 

![useEffect](https://github.com/jmklamut/TextToPDF/assets/60929205/f4a6dc01-922b-4441-aa19-b7daa4a61c5a)

The core logic is in the generatePDF function, where the SMS data is filtered based on the selected phone number provided by the selectedVaule element. The data is filtered through the filter function which takes the jsonContent as a parent, and the selectedVaule, only when it is equal to the address field, as a parameter. The filtered data is then dynamically incorporated into an HTML template(using a map and join function), and this HTML content is converted to a PDF using the RNHTMLtoPDF library. The generated PDF file is then presented to the user with options to cancel or open the file through an React alert element. The openPDF function uses the react-native-file-viewer library to open and view the generated PDF. The file generated incorporates the phone number in the title of the pdf also using the selectedValue.

![pdf generated](https://github.com/jmklamut/TextToPDF/assets/60929205/f3e2ebca-060a-4b3d-975b-178d2c299b90)
![dynamic html](https://github.com/jmklamut/TextToPDF/assets/60929205/dc9aa2b2-dda3-414a-837a-35a63f727320)
![openPDFcode](https://github.com/jmklamut/TextToPDF/assets/60929205/11748b4c-9405-4151-9360-b384ae08ddb1)


The UI consists of a title section with a blue background, a "Generate PDF" button, and a dropdown menu for selecting phone numbers. The styling is done using a combination of inline styles and a separate StyleSheet object. All of the html is in the return function of the overall App class. When the class is called as a function using the () => {} notation, the html is generated on the Android device. 

Inside the html component is a TouchableOpacity element which acts as a button. When pressed, the element runs the handleButtonClick function which has some print statements for testing purposes and, more importantly, runs the generatePDF() function previously discussed.

Additionally, a dropdown component (Dropdown from react-native-element-dropdown) is implemented to allow the user to select a specific phone number. The dropdown is populated using the jsonContent and setting the value and label of the drop down to the addresses of the json component. This data is stored in dropdownData and used when implementing the dropdown in the return html element. The selected number is stored in the state variable selectedValue.

![dropdown](https://github.com/jmklamut/TextToPDF/assets/60929205/282d4e49-a519-44df-ad2c-df2e4050952c)

## Design Testing

When testing the whole app, the testing plan was pretty straight forward. I had already wrote all the code for the app and made sure each element worked by testing them individually during the preliminary design. I ran into one major problem though. I was never able to pull a file from the correct location when using the openDatabase command in the dService class. It would always pull from the default android phone directory. When testing the component, I had previously put in a copy of the mmssms.db into the directory to see if I could open the file(which I did, this can be seen in the Textidence Full Documentation page). I didn't realized I wasn't pulling form the right directory until I tested my full app. I sent a text message to the phone to see if an updated pdf would be generated, but to my surprise it was the same pdf. Besides this drawback, I can access the database to the phone directly using adb shell commands also seen in the Textidence Full Documentation tab. So for now I am just manually copying and pasting the file from "/data/data/com.android.providers.telephony/databases/mmssms.db" to the default directory that the openDatabase function is using through the terminal with cp commands. To fix this problem, I would have tried to create this app in Android Studio itself. As I wanted to create the app using React Native in Visual Studios, I may have been able to access this db if I created the app in Android Studio's editor. This way I would have been able to use the android.database.sqlite.SQLiteDatabase library which works better for android virtual devices. After doing some more research into the problem, I learned that using a different Android Virtual Device, an older model, could fix this problem or an actual android device may be the solution. Which leaves the possibility that this app could work on an real android. The reason it would work better on an actual android phone/different or older Android Virtual Device is due to the fact that openDatabase function my not be able to find the "/data/data/com.android.providers.telephony/databases/" in newer models so it is just auto pulling from the default directory.<br>

![cp](https://github.com/jmklamut/TextToPDF/assets/60929205/ac612a64-8a0e-4fb7-a0fb-eceb4f4c9dc4)
![UI](https://github.com/jmklamut/TextToPDF/assets/60929205/dea022d9-d282-41c5-8ba7-0c8b9882dc3b)

## Summary, Conclusions and Future Work

As a project that started out as a request from a friend, I have achieved the basic functionality of converting text messages to pdfs on an Android phone. However, this application is far from perfect. The app is not completely dynamic as it pulls from a default directory even though I have the directory set as the location of the mmssms.db file. Therefore, I have to copy and paste this file in the default directory every time I want to truly update the app. Doing some further research, I could have made my app using Android Studio's ide so I would have access to android.database.sqlite.SQLiteDatabase instead of working in react-native-sqlite-storage and running that script from one of there virtual devices. This would have definitely worked better since android.database.sqlite.SQLiteDatabase was developed by Android Studio. Additionally, I could have tried to use an older virtual device as it would have had less strict security. Besides this obvious drawback, I would have also liked to create a section where a user can choose what info to see in the pdf. Eventually, however, I want to create an ios version of the app. This will be more of a challenge since Apple has some extreme security measures such as API access, and read write privileges. I would also like to implement some more error checking features such as making sure that you select a number before you can generate a pdf.


## Final Presentation

- Choose between an in-person demonstration or a recorded video presentation.
- Clearly state the requirements for each option.
- Emphasize that the recorded presentation should be comprehensive.