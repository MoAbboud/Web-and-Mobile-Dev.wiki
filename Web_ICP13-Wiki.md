# ICP 13 Report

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

Compared to the others, this project was not the most difficult but was still really good to learn nonetheless. The discussion this week helped give us perspective on how important it is to learn the skills associated with text to speech and speech to text in the modern business domain.

## Main Activity Code:

The code for the ICP this week is contained in the main activity. The layout and other code in the project are provided(given) in the context of the ICP.

### Important Imports

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP13/Imports.PNG?raw=true)

The speech recognizer intent is used for getting speech input from the user and parsing it into input we can use in our code. And the Text to speech import is self-explanatory.

### Member Variables 

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP13/MemberVars.PNG?raw=true)

Here are our member variables that will be used through our main activity class. The preferences and editor pertain to the speech to the text we are using in our app.

### OnCreate Method

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP13/SettingupTextToSpeach.PNG?raw=true)

Here we are setting up our text to speech and giving it the dialect of US local. We are also grabbing views by their ID.


### StartVoiceInput Method

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP13/StartVoiceInput.PNG?raw=true)

In this method, we are setting up our speech to text. We used the example slides to help us do so and configure the setting on our speech to text.

### OnActivityResult Method 

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP13/OnActivityResultOne.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP13/OnActTwo.PNG?raw=true)

In this method, we are getting speech input from the user and handling it. Depending on the prompt the user says we will take different actions that were required in the ICP. Doing this part of the ICP gave us a better understanding of how all these systems work together.