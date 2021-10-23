# ICP-8 Wiki

## Preface:
### Mobile_ICP8
### ICP Group 5
```
Name: Caleb German
Email:cvgq6b@mail.umkc.edu
ICP Report:https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP8-Wiki
ICP Video:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=02d83666-f369-421d-80da-adca012332e3
GitHub (Sourcecode): https://github.com/UMKC-APL-WebMobileProgramming/ICP8-canismajor88/tree/main/ICP-8/MyApplication
```
```
Partner:
Name: Mohamad Abboud

Email:maadz9@umkc.edu

ICP Report:https://github.com/MoAbboud/Web-and-Mobile-Dev/wiki/Web_ICP8-Wiki

ICP Video:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=02d83666-f369-421d-80da-adca012332e3

GitHub (Sourcecode):https://github.com/MoAbboud/Web-and-Mobile-Dev/tree/main/Source/ICP-8/MyApplication

```

1. Login page task.


***

## Android Studio Installation

![AS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/InstallationAS1.png)

- As instructed in the ICP installation presentation, I installed android studio by visiting this link: [https://developer.android.com/studio](https://developer.android.com/studio)

![AS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/InstallationAS2.png)

- I followed through the installation and made sure the necessary features. Because I already have Eclipse for other programs, I already have a JDK installed.

![AS3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/InstallationAS3.png)

- Finally once the setup was complete, android studio was ready to be used. I created a new project called app and used it as a basis for my ICP assignment.

## Simple Login Application

![Hierarchy](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/Heirarchy.png)

- This Hierarchy contains the final product, some of the files such as **MainActivity **were already created in the Java folder, also the activity_main.xml. I did not use **activity_main.xml** for this project, instead I created the **login.xml** and **mainmenu.xml** layout files.
- The java folders contains the source code. The res folder contains the design layout, the layouts folder is where we add the xml files that are referenced and displayed through the java source code.

![Manifest](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/StudioManifest.png)

- The manifest file describes essential information about your app to the Android build tools the Android operating system. It also contains general information about the name of the app and the icons used when the app is deployed on an android phone in the form of an application. Also it contains references to the activities that are created in the application. In this case there are 2 activities, the **MainActivity** and the **MainMenu1**

![Strings](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/Strings.png)

- Another important file that is constantly changing is the strings file, although it is optional to use, it is highly recommended since it organizes all the strings that are initialized and used throughout the applications. Instead of having to write new strings everywhere in the code, you could instead create it once and reference it multiple times through the strings file.

##  Design

![appdisplay1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/AppLoginEmpty.jpg)

- Once the app is run, the following page will appear, it has a title, 2 text boxes, one for username and the other for password, and also a button to validate the information in both textboxes to see if the user can login.

![appdisplay2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/AppLoginWithData.jpg)

- The user will his/her username, which is **Admin** and the password which is also **Admin** but since I used a password textbox, it will automatically hide the characters entered.

![appdisplay3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/AppMainMenu.jpg)

- If the validation is complete, the user will then login successfully and this page will be redirected to this page which is the Main Menu. There is a logout button as well, which when clicked will return the user to the first login page shown in the beginning.

##  Code

# XML

![XMLdisplay1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/loginxml1.png)

- The first XML worked on was the login.xml which contains the Plain Text field for username, Password field for password, Text View title at the top, and the login button. I added them simply by dragging and dropping them onto the xml page, and linking the constraints to the edge of the page or to other elements in the page. For example, the username field bottom, left, and right constraints are linked to the password field, left side, and right side respectively as shown in the picture. This was done for each element to stick in the right position when the page is loaded in the application when it is run or debugged. Finally, the username, password, button, and title elements were modified using the attribute selectors and given ids and hints to display text that don't interfere with the user input.

![XMLdisplay2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/loginxml2.png)

- All of the details mentioned previously, is automatically translated to xml. Android Studio helps in simplifying the use of xml by translating them from drag and drop design elements. The xml displays all the attributes that the element contains, such as ID, text, layout constraints and more.

![XMLdisplay3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/MainMenuxml1.png)

- Similarly to the first XML for the login page, the main menu page was built the same way by dragging and dropping the elements and applying constraints by linking the elements to the side. This page contains an ImageView, text view, and logout btn.

![XMLdisplay4](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/MainMenuxml1.png)

- The same thing applies for the xml, there is more details listed that specify what the elements are made up of.

# Java

![Login1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/MainActivity.png)

- For the login page, it has a very simple layout. I initialized a global variable **validationFlag** that will be set to true if the user entered valid credentials in the login area. The **onCreate** function will create the **login** layout page and all the elements in it, using the **findViewById(R.id.loginBtn)** I am able to initialize the variable **loginBtn** and reference it in the code. After that I set an **onClickListener** to the **loginBtn**. In the **onClickListener** I triggered the **validate** function and then checked for the **validationFlag** if it is true meaning that the username credentials are valid then I created a new Intent object, and referenced the current page, and the page which I want to go to which is the **MainMenu1**. Finally using the **startActivity(intent)** the app will take me to the main menu page to which **MainMenu1** references.

![Login2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/MainActivity2.png)

- The validate function used to validate the user's credentials was given as source code for this ICP assignment. The code takes in the users input and checks if it matches the admins credentials then contains an if statement to manage the response whether it is invalid or valid. However, I didn't use the if statement for the valid response, only for the invalid where I added a **Toast.makeText** function that will display a small pop up that there was an "Invalid Login". In the above screenshot I used the global variable **validationFlag** in the **onCreate** function to go to another activity which is the main menu.

![mainmenuCode](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP8/MainMenuCode.png)

- For the main menu page, similar to the login page it has a very simple layout. The **onCreate** function will create the **mainmenu** layout page and all the elements in it, using the **findViewById(R.id.logoutBtn)** I am able to initialize the variable **logoutBtn** and reference it in the code. After that I set an **onClickListener** to the **logoutBtn**. In the **onClickListener** I created a new Intent object, and referenced the current page, and the page which I want to go to which is the **MainActivity**. Finally using the **startActivity(intent)** the app will take me back to the login page to which **MainActivity** references.