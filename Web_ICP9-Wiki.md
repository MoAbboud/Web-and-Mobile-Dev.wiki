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

* For both XML's I did not type any code by hand, I used android studio's feature by dragging the elements from the palette section and dropping them in the canvas, then setting constraints to each and every element, then changing the text, after that I set the ID of the elements that will need to be referenced in the code where I will need to retrieve and store user input in string or int objects.

## Java:

![Main1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityJava1.png)

* I first created the prices for each ingredient, the pepperoni, peppers, cheese, and mushrooms, these will be used to set the final price after the user selects all the ingredients he/she wishes to add the pizza. Then I initialized the price variable that will be displayed once the order is complete. Then the strings to store the name, ingredients, and quantity. Then finally the price summary that will contain all the details, which is the name, ingredients and their price, quantity and the final price at the end. 

* The onCreate method is only used to create the layout, I don't have any data that needs to be presented or calculated at the beginning of the page.

* The next 2 methods are linked with the quantity buttons, one is to add and the other is subtract. Once the add button or (+) is clicked, the quantity variable will be incremented by 1 and set to the quantity text view that will be shown to the user. The subtract button or (-) works similarly as the add button, but instead of incrementing, I will be decrementing the quantity value also making sure that value never goes under 1 because it is pointless to use the app if the user will want to order 0 pizzas. At the end I will set the quantity value to the text view.

![Main2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityJava2.png)

* The order button will create a summary string that will call the getSummaryText() method. This method will be extensively discussed in the next screenshots. The summary string will contain the name, the order including the ingredients and quantity, and the price of each of ingredient and the pizza. This string will be used to display the summary of what the user selected before going to the order page where it will be displayed.

* After that I want to create the intent and pass the data to the next page where it will be displayed for the user to review the information. I first create the intent object **intent**. Then using the built in functions **intent.setAction** I can give it the **Intent.Action_Send** which will instruct the button that when clicked to look for an email sending service of the user's choice to send the order. Next I used the **intent.putExtra()** built in method that will allow me to pass the email text (EXTRA_TEXT) and the email subject (EXTRA_SUBJECT) to the next intent to be displayed to the user and be used to set in an order. Finally I am setting the the type to text/plain.

* At the end, I will check if the intent object will be null or not, after which I will call the **startActivity()** to call the intent and head over to the next activity where all the order information will be displayed.
 
![Main3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityJava3.png)

* In the summary method, it is very similar to the order method discussed in the previous screenshot, it will take in a string called summary that has called the function getSummaryText(). After that I created an intent object and assigned the current activity that is calling the intent which is the main activity and the second argument is the activity class which I want to go to, the second argument calls the onCreate function that will open the respective layout of the second activity. Since I need to pass a string to the second activity, I used the **intent.putExtra()** and passed it a unique ID that will be referenced to retrieve the string assigned to it and the string which will be used to display the summary to the user in the called page. Finally I called the **startActivity()** and passed it the intent object which will open the summary page.

* The getSummaryText() is simple, it is simply assembling the user input provided in the main page, which then will calculate the price and display it for the user in the page where it is needed, whether it is the order or the summary page.

![Main4](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityJava4.png)

* I referenced all the elements that will be used to read user input, the edit text field, the checkboxes and the quantity text view. I assigned then to variable to be able to get their text or checked status (whether they are checked or not). The name contained the name string contains the value from the name text box, the quantity string contains the value from the quantity text view, and the price will be calculated along the way.

* I initialized the ingredients string to contain an empty string. Using a series of if statements I check if the checkbox is checked or not through the following method **isChecked()** if it is not checked the price and ingredient won't show up in the summary.

* If the checkbox is checked, I will get the text assigned to the checkbox, add a comma in case there is another ingredient will be chosen, increment the price variable with the price of the ingredient respective to the checkbox and add to the price summary that the following ingredient was added to the order with the price of that ingredient. 

* Finally depending on which ingredients are checked, I will trim the ingredients string to remove the last space, then check if the last character is a comma (,) so that I can remove it using the substring method and replace it with full stop (.) to make the summary more presentable in the order summary. Also I have done the same price summary, I checked if the last string contains the (and) and using substring I removed the last and and replaced it with a full stop (.).

![Main5](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/MainActivityJava5.png)

* Finally at the end of the method, I build the summary string that is used for the order and the summary buttons in the main page, the string contains all the information and the price of the order and each ingredient that will be displayed for the user in the previous 2 pages discussed earlier.

![Sum1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP9/SummaryActivityJava.png)

* Since I used the intent functionality which allows me to send strings to another activity, in the summary activity's onCreate function, I created an intent,  and using the **intent.getExtras().getString()** and giving it the unique key that I assigned to it in the previous page, I can retrieve the summary string and set the value of it to the summary text view that will be presented to the user.

* I also added a goBack function that will be used to return to the previous intent when the user clicks on the go back to order button in the summary page.