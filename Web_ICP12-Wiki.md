# ICP 12 Report

## Preface:

### ICP Group 5

```
Name: Caleb German
Email:cvgq6b@mail.umkc.edu
ICP Report: https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP12-Wiki
ICP Task One Video: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ea6b8368-ccd3-4ba8-8ee4-ade8015f507e
ICP Task Two Video: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3d8e7c9f-7c26-4cc6-9089-adef00366ba9
GitHub (Sourcecode):https://github.com/UMKC-APL-WebMobileProgramming/ICP12-canismajor88/tree/main/sourcecode/FirebaseApp
```
```
Partner:
Name: Mohamad Abboud
Email:maadz9@umkc.edu
ICP Report: https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP12-Wiki
ICP Task Two Video: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ea6b8368-ccd3-4ba8-8ee4-ade8015f507e
GitHub (Sourcecode): 
```

## ICPMobile12

## Abstract:

I want to mention that the source code project wouldn't run with my JDK and Gradle settings, so I had to copy all the classes and layouts from the project folder provided to a new project that uses the latest JDK and Gradle settings. Figuring out how to do this took the majority of the time on this ICP instead of coding the relevant material. _**Please update the existing projects so that this can be avoided for future projects.**_

## Images of getting the project to build(Gradle settings):

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/BuildGradle1.png?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/BuildGradle2.1.png?raw=true)

## Adding code and files to get FireBase to work:

### Firebase website images

In this section, I followed the instructions laid out in the class presentation and on the firebase website.

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/FirebaseConsole2.png?raw=true)

Here is where I'm registering our firebase app for this ICP.

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/FirebaseConsole3.png?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/FirebaseJSONAdded.png?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/FirebaseConsole5.png?raw=true)

I downloaded the Firebase json from the Firebase website and added it to the project in order to get our app to use Firebase.

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/FirebaseConsole4.png?raw=true)

Confirmation that all the above steps have been completed.

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/BuildGradle2.2.png?raw=true)

Here are the relevant dependencies to get Firebase to work in the build.gradle.

## Image of test user in database:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/FirebaseConsole6RealTimeDB.png?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/FirebaseConsole6Auth.png?raw=true)

## Code for the view:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/AddedDeleteAndSignOutButton.png?raw=true)

This is the code for the delete-profile and sign-out buttons we added. 

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/OutputOne.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/outputTwo.PNG?raw=true)

## ICP task one part one :

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/Task1SignOutAddedAuth.png?raw=true)

Added code to allow for authentication using Firebase.

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/Task1SignOut.png?raw=true)

This is the code for signing out. In this code, I use the "auth" variable declared in the section above to sign me out. Then I grab the current user. If the current user is null then I successfully signed out. After that, I navigate back to the home screen.

## ICP task one part two:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/Task2Delete.png?raw=true)

This is the method we wrote for deleting a user. The delete btn calls this method where we grab the current user and if the current user is not null we delete them. The add on complete listener is a function that will call the onComplete method when the user is deleted meaning that the delete was successful.

## ICP Task two SQL-Light

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/SQLCodeOne.PNG?raw=true)

This is where we added the code to display the User ID. We learned how to access specific column information for each user and display it.

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/SQLTwo.PNG?raw=true)

Here is our update and delete methods. We are using the user ID to do the updating and deleting. We are using get parent here to grab the specific child that triggered the update or delete event.

## Output Task two:

### Edit:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/OutputEditOne.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/UpdateOutputTwo.PNG?raw=true)

### Delete:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/IPC12/DeleteOutput.PNG?raw=true)





