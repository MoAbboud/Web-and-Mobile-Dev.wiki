# ICP-7 Wiki

1. Library Management System (Update and Delete) Task.

# Preface:

## Web_ICP7
## ICP Group 5
```
Name:Caleb German
Email:cvgq6b@mail.umkc.edu
ICP Report:https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP7-Wiki
ICP Video:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=12f7acff-68d9-410a-86c2-adbc01452213
GitHub (Sourcecode): https://github.com/UMKC-APL-WebMobileProgramming/ICP7-canismajor88/tree/main/Web_Lesson7
```
```
Partner:
Name:Mohamad Abboud

Email:maadz9@umkc.edu

ICP Report:https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP7-Wiki

ICP Video:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=12f7acff-68d9-410a-86c2-adbc01452213

GitHub (Sourcecode):https://github.com/MoAbboud/Web-and-Mobile-Dev/tree/main/Source/ICP-7/LibraryManagementSystem

```


***

This ICP focused mainly on MEAN Stack and the way we implement a MEAN Stack application. In order to set up the application, I had to go through these steps.

1. First I had to install the MongoDB application, by going to [this](https://www.mongodb.com/try/download/community) website. I downloaded an executable file and went along with the installation process until MongoDB was successfully installed.

![Compass0](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/MongoDBInstallationPage.png)

Next I ran this command line in the cmd application to create a MongoDB instance on my local device by giving it the executable path and providing the second path to stor : "C:\...\MongoDB\Server\5.0\bin\mongod.exe" --dbpath C:\...\MongoDB\DB. After the run operation was complete I had successfully created the MongoDB instance locally and was ready to use.

Once MongoDB is ready, MongoDB's Compass was ready to be used too, The MongoDB Compass is an interface that always the user to view the databases he has stored on the local device.

![Compass1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/MongoDBCompass1.png)

* The first page displays the connection string input that would be needed if the user wants to enter a specific database. But in this case we will use the default connection string by not adding anything and just clicking the connect button.

![Compass2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/MongoDBCompass2.png)

* After connecting through the default connection string we will enter the main page of the database that displays all the current databases that have been created by default and the databases that the user has created. The first 3 are default databases that were created once MongoDB was installed. All our work will be in the **mean-angular6** database that was created by me to complete the ICP Task.

![Compass3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/MongoDBCompass3.png)

* I clicked on **mean-angular6** to display it content and we can find a table inside the database for books. The books table was created through code which will be explained later in this WIKI.

![Compass4](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/MongoDBCompass4.png)

* In the beginning before testing I had emptied the table to display what an empty table looks like. Currently there is no data therefore if we run the application no data will be displayed.

![Compass5](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/MongoDBCompass5.png)

* But in order to display both an empty and a non empty table, I added a row in the table for books. The row contains:

1. **id**: A unique ID given out by MongoDB for each row in the table.
2. **isbn**: International standard book number for the book.
3. **title**: Title of the book.
4. **description**: A general informative description of the book.
5. **author**: The author of the book.
6. **publisher**: The publisher of the book.
7. **published_year**: The year in which the book was published.
8. **updated_date**: The date in which the book was published.

Therefore the following data will be stored and displayed to the user, where the user will be able to manipulate by reading, creating, updating, or deleting the data.

2. In order to start working on the ICP, I downloaded the package **Lesson_7.zip** that was given as a starter code for this ICP, then opened it in webstorm. I navigated to the Library Management System folder and ran the following command line: **npm install node-sass** which then installed the **node_modules** folder. Which installed all the dependencies and frameworks like jQuery, bootstrap, and more, that were essential to run the code and display it in the browser.

* The Library Management System folder contains a complete project that creates the connection to the MongoDB, creates the database, and creates the table. Moreover, there exists the read and create functions that were sufficient enough to allow the user to view the data and create new data. Using components the functions were organized into 3 components. The create page and functions can be found in the **book-create** component, the update function and interface are found in the **book-edit**, and finally the view function and interface are found in the **book-details** component. The **book-details** component is created to be able to view the data and give the user the option to either delete or update the data. This is the stage where the ICP task started.

* Finally once everything was installed and set, I was able to run the page using **npm run start** that compiled all the code and allows the user to display the interface through this url: **http://localhost:3000/**.


***


# Code:

## HTML:

### Book Component:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/BookCompHTML.PNG?raw=true)

In this HTML Code, we display all the books held in our database using *ngfor and the card container. We get the book details that we put inside the card from the TS.

### Book-Create:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/BookCreateHTMLOne.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/BookCreateHTMLTwo.PNG?raw=true)

We created a form to get users' input for the associated fields in our book object. The submit button on the form sends this information back to the TS where it will be stored in our database.

### Book Detail:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/BookDetailsHTMLOne.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/BookDetailsHTMLTwo.PNG?raw=true)

In this code, we have a back button that routes us back to our books component. We also have a summary "table" in a card container where all of the details of the book are displayed. Lastly, we have an edit button that routes to our edit component and appends the book id to the route address and a delete button to delete the book from our database.

### Book Edit:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/EditCompHtmlOne.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/EditCompHtmlTwo.PNG?raw=true)

The code here is similar to the code in the create book component. The major difference here is that we populate the input fields with details about the book being edited.
 
## TYPESCRIPT:

In this section, we only included the TS that was relevant to the task for the ICP.

### TS For Edit:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/TSForEditComponentPartOne.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/TsForEditComponentPartTwo.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/TypeScriptForEditComponentPar3.PNG?raw=true)

In the constructor, we perform our dependency injection and inject in ActivatedRoute, Router, ApiService, and FormBuilder objects. In the ngOnInit method, we read in the book id and pass it to book details along with initializing the fields related to the book we are storing in the database. In the onFormSubmit method we use our API service to update the book after we have a successful update we route back to book details. In the get book details method, we get the information related to the book then populate the fields in the template. We get the book information with another API service call.

### TS for Delete In Book Details:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/TsForDeleteInBookDetialOne.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/TsforDeleteInBookDetailsTwo.PNG?raw=true)

Our dependency injection is the same as the section before in this component. In our ngOnInit method, we pass the book's id to getBookDetails. In getBookDetails we make an API call to get the book details and set books to the data we receive back. The deleteBook method takes an id and makes an API call to delete the book then routes us back to our book component.

### Express JS code (Book.js):

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/BookJSExpressCommands.PNG?raw=true)

We use Express to run methods to edit our data in the database. We run put for update and we run delete for deleting our document based on the id we pass in. The function held in our put command finds the book by id then updates the body of the response with new information. The function held in our delete command finds the book based on id in our database and deletes it.

## Output:
### Edit:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/OutputBeforeDBedit.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/OutputBeforeEdit.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/OutputEditBeforeEdit.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/OutputAfterEdit.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/OutputAfterEditDB.PNG?raw=true)

This shows the process of an edit and its effect on the database.

### Delete:

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/OutputBeforeDBedit.PNG?raw=true)

![](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP7/AfterDelete.PNG?raw=true)

We deleted our only document from our database and as a result, the database is empty.

## References:

This article helped us finish this ICP: https://www.positronx.io/mean-stack-tutorial-angular-7-crud-bootstrap/

