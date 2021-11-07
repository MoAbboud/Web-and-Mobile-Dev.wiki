# ICP 10 Wiki

## Preface:
## ICPMobile10
## ICP Group 5

```
Name: Caleb German
Email:cvgq6b@mail.umkc.edu
ICP Report:https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP10-Wiki
ICP Video:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=f26bf770-aae9-4540-8115-add9018640a8
GitHub (Sourcecode):https://github.com/UMKC-APL-WebMobileProgramming/ICP10-canismajor88/tree/main/Source/ICP-10/EarthquakeApp
```
```
Partner:
Name: Mohamad Abboud
Email:maadz9@umkc.edu
ICP Report:https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP10-Wiki
ICP Video:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=f26bf770-aae9-4540-8115-add9018640a8
GitHub (Sourcecode): https://github.com/UMKC-APL-WebMobileProgramming/ICP10-MoAbboud
```
## Abstract:

This week we covered the topics of multi-threading in Java. Along with adapters for updating the information on the UI and how to consume APIs with Java's HttpUrl. Something we found challenging was reading and parsing the Json, but after we learned how to do that the rest of the ICP was easy.

## Code:

## Java: 

### To-Do Tasks 1-3:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP10/ToDosOneThroughThreePartOne.PNG?raw=true)

In the code snip above we are creating a URL object and using it to consume the API, the URL is directed towards. We are setting different properties in the URL object to specify what we want to do with it. We are also putting the response from the GET request into a string called JsonResponse line by line. We learned how to do this by following the example in the lecture. 

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP10/TodoPartOneThroughThreePartTwo.PNG?raw=true)

In this code snip, we are taking our JsonResponse string and creating a new JSONObject from it. After that, we are creating a Json array of features, a field in the earthquake response we got back. From here we are iterating through the array and creating a list of earthquake objects from it. The earthquake object has fields that each instance in the feature array contains. Such as time, place, the magnitude of the earthquake. After creating a list of earthquakes we return it.

### To-Do Task 4:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP10/TodoFour.PNG?raw=true)

In this To-Do, we are using an implicit intent to use whatever the preference is for a web browser on the android device we are using. If no default preference is selected for that user then a pop-up will occur and ask the user how they want to open this URL. The URL that is being passed into this intent is the one that is tied to that earthquake that the user clicks on in our main activity. At this URL the user can see more information about the earthquake displayed in our list.

### To-Do task 5:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP10/TodoFive.PNG?raw=true)

Lastly, we need to put this line of code in our android manifest file grant permission for our app to use the internet. If we don't have this line here our app will not function properly.

## Output:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP10/OutputOne.PNG?raw=true)

This is what the list of our earthquakes looks like that we had gotten from the API.

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP10/UrlOutPut.PNG?raw=true)

What it looks like when you click on an earthquake. We use implicit intent to take the user to the URL in the browser.

