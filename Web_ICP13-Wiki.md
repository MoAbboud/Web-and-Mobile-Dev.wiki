# ICP 13 Report

## Preface:

### ICP Group 5

```
Name: Caleb German
Email:cvgq6b@mail.umkc.edu
ICP Report: https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP13-Wiki
ICP Video: https://youtu.be/bp9sAtJSy9w
GitHub (Sourcecode): https://github.com/UMKC-APL-WebMobileProgramming/ICP13-canismajor88/tree/main/Source/MedicalAssistant
```
```
Partner:
Name: Mohamad Abboud
Email:maadz9@umkc.edu
ICP Report: https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP13-Wiki
ICP Video: https://youtu.be/bp9sAtJSy9w
GitHub (Sourcecode): https://github.com/UMKC-APL-WebMobileProgramming/ICP13-MoAbboud 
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

# User Interface

![App1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP13/App1.jpg)

Any input received by the user is printed on the main page of the user interface to serve as a log for the user.

![App2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP13/App2.jpg)

When the mic button is clicked the user is greeted with a "Hello!" in the voice prompt.