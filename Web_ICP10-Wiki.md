# ICP 10 Wiki

## Preface:
## ICP Group 5

```
Name:Caleb German
Email:cvgq6b@mail.umkc.edu
ICP Report:https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP10-Wiki/_edit
ICP Video:
GitHub (Sourcecode):
```
```
Partner:
Name:Mohamad Abboud
Email:maadz9@umkc.edu
ICP Report:https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP9-Wiki
ICP Video:
GitHub (Sourcecode):
```
## Abstract:

This week we covered the topics of multi threading in Java. Along with adapters for updating the information on the UI and how to consume APIs with Java's HttpUrl. Something we found challenging was reading and parsing the Json, but after we leaned how to do that the rest of the ICP was easy.

## Code:

## Java: 

### To-Do Tasks 1-3:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP10/ToDosOneThroughThreePartOne.PNG?raw=true)

In the code snip above we are creating a URL object and using it to consume the API the URL is directed towards. We are setting different properties in the URL object to specify what we want to do with it. We are also putting the response from the GET request into a string called JsonResponse line by line. We learned how to do this by following the example in the lecture. 

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP10/TodoPartOneThroughThreePartTwo.PNG?raw=true)

In this code snip we are taking our JsonResponse string and creating a new JSONObject from it. After that we are creating a Json array of features, a field in the earthquake response we got back. From here we are iterating through the array and creating a list of earthquake objects from it. The earthquake object has fields that each instance in the feature array contains. Such as time, place, magnitude of earthquake. After creating a list of earthquakes we return it.

### To-Do Task 4:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP10/TodoFour.PNG?raw=true)






