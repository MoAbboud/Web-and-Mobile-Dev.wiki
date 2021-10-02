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

* All the elements are placed inside a div element that contains the container class from bootstrap, inside the container there are more div elements that are rows, and inside the rows there are columns.
* The first row contains an input field that takes in the recipe or restaurant (depending on which radio button) and using the **[(ngModel)]="search"** it will take the input and store it in a the **search** variable in typescript. In the same row I added a submit button that will be used to call the API call function **(click)="getRecipeSearch(search)** once the button is clicked, it will take in the search variable content and submit it to the API.
* The third row contains the radio buttons that specify which API is being called, if the recipe radio button is selected, the recipe api will be called when the submit button is clicked, and if the restaurant radio button is clicked, the restaurant api will be called when the submit button is clicked. Using **(change)="onItemChange($event)"** I am able to call a function in the typescript that will be triggered when any of the radio buttons are selected.

![HTML2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITaskHTML2.png)

* The fourth row is for the recipe objects interface. It is represented using the bootstrap card view, using the **ngFor="let Rec of DataRowRecipe"** I can repeat the elements that are in that div element for each object **Rec** of **DataRowRecipe**. The card div contains an image element, that takes in the url of the recipes image using **{{Rec.recipe.image}}** and another div that has a header, which takes in the name of recipe **{{Rec.recipe.label}}**. Also there is a paragraph element that contains the recipe owner - **{{Rec.recipe.source}}**, the amount of calories - **{{Rec.recipe.calories}}**, the cuisine type - **{{Rec.recipe.cuisineType[0]}}**, and the amount of people the recipe serves - **{{Rec.recipe.yield}}**. Finally there is an anchor element that is displayed as a button using the bootstrap call that will take you to the website where the recipe is displayed.

![HTML3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITaskHTML3.png)

* The fifth row is for the restaurant objects interface. Similarly to the fourth row, it is represented using the bootstrap card view, using the **ngFor="let Rest of DataRowVenues"** I can repeat the elements that are in that div element for each object **Rest** of **DataRowVenues**. Like the fourth row, the card div contains, the restaurant title - **{{Rest.name}}**, its location: address, city, and country - **{{Rest.location.address}}** - **{Rest.location.city}}** - **{{Rest.location.country}}**, also the cross street - **{{Rest.location.crossStreet}}**, and the longitude and latitude - **{{Rest.location.lat}}** - **{{Rest.location.lng}}**. Finally we have the category of the restaurant - **{{Rest.categories[0].name}}**.

### API Task RecipeRestaurant-Search TypeScript:

![APITS](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/TSCode1.png)

![APITS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/TSCode2.png)

![APITS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/TSCode3.png)

### API Folder TypeScript:

![APIFolder](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITSCode1.png)

![APIFolder1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITSCode2.png)

***

Video link: 