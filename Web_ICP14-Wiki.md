# ICP 14 Report

## Preface:

### ICP Group 5

```
Name: Caleb German
Email: cvgq6b@mail.umkc.edu
ICP Report: https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP14-Wiki
ICP Video: https://youtu.be/vG6IcDs7H7Y
GitHub (Sourcecode):  https://github.com/UMKC-APL-WebMobileProgramming/ICP14-canismajor88/tree/main/source/Notification
```
```
Partner:
Name: Mohamad Abboud
Email: maadz9@umkc.edu
ICP Report: https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP14-Wiki
ICP Video: https://youtu.be/vG6IcDs7H7Y
GitHub (Sourcecode): https://github.com/UMKC-APL-WebMobileProgramming/ICP14-MoAbboud 
```

## ICPMobile14

## Abstract:

Compared to the others, this project was not the most difficult but was still really good to learn nonetheless. The discussion this week helped give us perspective on how important it is to learn the skills associated with creating a calendar and adding events in the modern business domain.

***

# Main Activity Code:

![main1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/Main1.png)

* We first started the ICP by creating a couple of global variables for the calendar view, and date view text view, add event button, then the year, month and day integers.

* In the onCreate method I initialized the calendarView, dateView, and addEvent button using the findViewById(R.id.(elementID)).

![main2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/Main2.png)

* Since one of the requirement needed the user's choice of date to be displayed on the user interface, we added a setOnDateChangeListener to the calendarView which will trigger every time the user selects a new date to view. Inside the listener, the onSelectedDayChange method is found which takes the calendarView, year, month, and day as parameters. Using these parameters, I assigned the global values of year, month, and day the values that are assigned to the parameters of the onSelectedDayChange method. I created a date string which will build the text for the user interface and then I assigned it to the dateView text view.

* Next I added the addEvent button listener which once clicked on will reference the insert() method that was provided in the use case.

![main3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/Main3.png)

* I modified the insert() method slightly from the use case. After calling the calendar.getInstance() call, I set the cal year, month, and day using the global variables that will allow the date of the event to be changed depending on the user's selected date.

# Layout:

![layout](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/layout1.png)

* We used the notification use case to build the calendar application, and left the notification app ui elements and just added the calendar view, displayDate text view and addEvent button.

# Mobile App:

![cal1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/Calendar1.jpg)

* In the mobile app, the calendar view and add event button is displayed.

![cal2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/Calendar2.jpg)

* When the user clicks on any date, at the bottom of the calendar view a label will be displayed showing the selected date.

![cal3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/Calendar3.jpg)

* After the user selects the desired date they want to add an event to they can simply click the add event button and they will redirected to the calendar app where they can add a custom event with the date they chose in the calendar view.

# Generate APK:

* For generating the APK, I followed the exact same steps that were presented in the presentation. 

![Apk1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/New%20Key%20Store%201.png)

* After clicking in the menu on Build -> Generate Signed Build/APK -> then creating a new key store, this page will show up where we filled out with the password and certificate.

![Apk2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/New%20Key%20Store%202.png)

* Once completed and clicking on "OK" the key store password and alias are set.

![Apk3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/New%20Key%20Store%203.png)

* Clicked on the release build variant.

![Apk4](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/New%20Key%20Store%204.png)

* APK generated successfully.

![Apk5](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/New%20Key%20Store%205.png)

![Apk6](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP14/New%20Key%20Store%206.png)

* The .jks file is found in the app also the release folder that contains the app-release.apk with the output-metadata.json.



### This was our final ICP for this semester, We want to thank the instructor and the TA for our journey from the start of the semester, it was extremely beneficial and we enjoyed completing each and every ICP.