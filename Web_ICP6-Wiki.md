# ICP-6 Wiki

1. API Task using Edamame and Foursquare API.

***

Similarly to the previous ICP (ICP-5) angular was already installed, so all I had to do was create a new project using the same technique and command line prompts as before.

I started from scratch and didn't use the code presented in the ICP created a new application called API Task which will contain the ICP-6 assignment.

![FileView](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/Explorer%20View.png)

* I first created a sub folder inside the app folder called API. Which contains the call methods for the APIs, both the recipe search and the restaurant finder. The code will be discussed in the **Code** section.
* I also created a header class that implements bootstrap, which I used to build a navigation bar at the top of the html document.
* Finally, I created the reciperestaurant-search folder that contains the typescript and html for the ICP-6 which I will discuss in details at the bottom.

![NGModule](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/AppNgModule.png)

* In the NgModule class, I add to the declarations for the HeaderComponent and the ReciperestaurantSearchComponent in addition to the import { ReciperestaurantSearchComponent } from './reciperestaurant-search/reciperestaurant-search.component' which will work as a reference to the Reciperestaurant component files. I will discuss this more in the code, but for starters in order to reference the Reciperestaurant component HTML file, in the main app HTML file I added them to the **app.module.ts**.

![Appcall](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/AppHTML.png)

* To call all the applications and join them all together in the same page, I referenced both the header component and the reciperestaurant search component.

## Design:

![Display1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/Display1.png)

* The design is very simple, using bootstrap to create a responsive webpage, I created the navbar at the top of the page. For future implementations, there is the option to add more elements to the navbar in case there was more pages, but for this ICP there is only one page which is the main page. It is made up of an input field with a search button and two radio buttons that will be used to reference which API to call, if the user wishes to find a recipe, he/she can click on recipe and type in the input field the name of the recipe then search. If the user wanted to find restaurants near him/her, the user will have to click on the restaurant radio button and then type the name of the restaurant they want to find.

![Display2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/Display2.png)

* In the first case where the user clicks on the recipe radio button and then enters the name of the recipe, in this case it is pizza, then clicks search, the following list will appear. The list will contain cards that will contain the image of the recipe, name, recipe owners, the amount of calories, cuisine type, and the amount of people it serves.

![Display3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/Display3.png)

* In the second case where the user clicks on the restaurant radio button and then enters the name of the restaurant or food type he/she is looking for, in this case it is pizza, then clicks search, the following list will appear. The list will contain cards that will contain the name of the restaurant, location, including state and country, cross street, latitude, longitude, and category.

## Code:

### Header Folder HTML:

![HeaderHTML](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/HeaderHTML.png)

* Using bootstrap I implemented this simple navbar, which contains the title of the page, ICP 6 API Task and an anchor element the recipe which contains the title recipe search. This could be used for the future purposes where we could add more tabs so that we could add more features.

### API Task RecipeRestaurant-Search HTML:

![HTML1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITaskHTML1.png)

* 

![HTML2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITaskHTML2.png)

![HTML3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITaskHTML3.png)

### API Task RecipeRestaurant-Search TypeScript:

![APITS](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/TSCode1.png)

![APITS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/TSCode2.png)

![APITS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/TSCode3.png)

### API Folder TypeScript:

![APIFolder](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITSCode1.png)

![APIFolder1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITSCode2.png)

***

Video link: 