# ICP 9 Wiki

## Preface:

### ICP Group 5
```
Name: Caleb German
Email:cvgq6b@mail.umkc.edu
ICP Report:https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP8-Wiki
ICP Video:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=02d83666-f369-421d-80da-adca012332e3
GitHub (Source code): https://github.com/UMKC-APL-WebMobileProgramming/ICP8-canismajor88/tree/main/ICP-8/MyApplication
```
```
Partner:
Name: Mohamad Abboud
Email:maadz9@umkc.edu
ICP Report:https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP8-Wiki
ICP Video:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=02d83666-f369-421d-80da-adca012332e3
GitHub (Source code):https://github.com/MoAbboud/Web-and-Mobile-Dev/tree/main/Source/ICP-8/MyApplication

```

***

# Display:

![Display1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/1AppMain.jpg)

* The main page contains couple of elements, the name input, 4 checkboxes for the ingredients, quantity sections with 2 buttons and a quantity text view, and finally, 2 buttons one to order and another to provide a summary for the user input that is taken from this page. 

![Display2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/2AppMainFilled.jpg)

* I created an example where the user fills out the form, adding a name, selecting the ingredients, then increasing the quantity. After that we are ready to process the information by either clicking the order button or the summary button.

![Display3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/3AppSummary.jpg)

* This page will be presented to the user when the summary button is clicked. At the top of the page we have the **Order Summary** text view, under it I have filled the user input that was provided in the previous page (the main page). The summary field where the input is organized and displayed, displays the name first, also adding that the pizza's that will be ordered will have the following ingredients: mushrooms and cheese. These values do not remain the same for each order, if the user checks different checkboxes the ingredients presented at the end will be different. Next I add the quantity, how many pizzas have been ordered. Then finally the price which is calculated in the code after initializing the price for the pizza and the ingredients, last but not least, I displayed to the user the price of each element that made up the price, so that they can adjust the order to suit their desire. 

* The user can click the return to order button and will be returned to the main page to adjust the order or order the pizza.

![Display4](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/4AppOrderEmail.jpg)

* This page will be displayed when the user clicks the order button in the main page, it will direct the user to the platform of his/her choice to send the email, the subject is automatically filled and the content of the email is ready from the input of the user in the main page, so the email is ready to be sent and the order is ready to be put in.

# Code:

## XML:

![MainActivity](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityXML.png)

![SummaryActivity](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/SummaryActivityXML.png)

## Java:

![Main1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityJava1.png)

![Main2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityJava2.png)

![Main3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityJava3.png)

![Main4](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityJava4.png)

![Main5](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityJava5.png)

![Sum1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/SummaryActivityJava.png)