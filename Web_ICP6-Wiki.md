# ICP-6 Wiki

1. API Task using Edamame and Foursquare API.

***

Similarly to the previous ICP (ICP-5) angular was already installed, so all I had to do was create a new project using the same technique and command line prompts as before.

I started from scratch and didn't use the code presented in the ICP created a new application called API Task which will contain the ICP-6 assignment.

* Before I started my application I had to create an account on [foursquare](https://foursquare.com/) that will provide me with the Client_ID and Client_Secret. Also I created an account on [Edamam](https://www.edamam.com/) that will also provide me with the App_ID and the App_Key. Both the Client and App credentials will allow me to make the call to these website's API and successfully return data for this task to be completed. 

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

* First I started by importing the APITaskService to be able to use it in the code. Next I created the component which holds the references for the HTML page and the CSS, also the selector property. Next the **ReciperestaurantSearchComponent** class implements the **OnInit** which will allow me to use the  **ngOnInit** function in the class. Then I initialized the constructor that will take in the API service of type APITaskService which will be used to reference the API functions in the API service class.

* For the variables there are 5 that played a role in the application, the **DataRowRecipe ** that will contain the data returned from the Recipe API, then **DataRowRestaurant** will contain the data returned from the Restaurant API. The **DataRowVenues** will continue an object from the **DataRowRestaurant** to be able to extract the restaurant details.

* The **Search** variable will contain the values from the input element. The **Mode** will contain a reference to which radio button is clicked, whether it is a recipe or restaurant and will be used to determine which API will be called.

![APITS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/TSCode2.png)

* The **ngOnInit** function will be responsible for triggering the API function calls from the API folder. Depending on the Mode, whether it is a restaurant or recipe, the we will enter the if statement to check for the API call. If the mode is recipe, we will go into the recipe section and call the recipe API from the API folder. The function will take the **search** variable as input, which is the value from the input. Using an observable function **Subscribe** we will get the data of the API call. Once the data is ready, an object of that data called **data['hits']** is stored in the **DataRowRecipe** object. Then I will set the **DataRowVenues** object to null, just in case the restaurant API was called first, so that only one object can appear in the interface at once.

* Similarly for once the **Mode** is on restaurant. The restaurant API will be called and the **data['response']** will be stored in the **DataRowRestaurant** which I then will reference the **DataRowRestaurant["venues"]** to get access to the venues and details of the restaurants, that the user searches for. Finally I will set the **DataRowRecipe** to _null_ which will remove the recipe list from the display.

![APITS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/TSCode3.png)

* The **getRecipeSearch(event: string)** function is triggered when the user clicks on the submit button, it will call the **ngOnInit()** function that will take the input from the input element and get call the API function depending on the **Mode** selected.

* Finally the **onItemChange(event: any)** function is triggered when the user clicks on one of the radio buttons, the function will store the selected radio button value inside the **Mode** variable that will be used in the **ngOnInit()** function.

### API Folder TypeScript:

![APIFolder](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITSCode1.png)

* The API folder doesn't have any HTML but will contain only typescript of the functions that will all the API function. Using the **HTTPClient** that I imported we can use the **get.http()** function that will be used to make the API call to return the data.

* Using the **Injectable** that I imported I was able to use **Injectable** that will provide instances to instantiating components. The component instantiates a service while the injector provides that instance. As a result it will be made available to all components. Therefore, I was able to use it in the RecipeRestaurant-Search typescript.

![APIFolder1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP6/APITSCode2.png)

* In the APITaskService class, it contains a constructor class that takes in a HTTPClient object **http**. I have initialized a few variables that will be very important to complete the API Task.

* The **API_Key_RecipeSearch** and **APP_ID_RecipeSearch** contains the key and APP_ID that I will need to successfully call in the API. Those 2 will help identify the applications traffic for the API producer and allow data to be returned to the user when called. Without the key or APP_ID the API will not work.

* Similarly for the **Client_ID_RestaurantSearch** and **Client_Secret_RestaurantSearch**, those 2 values will help the API producer identify the traffic and allow data to be returned to the user from the producer.

* I created 2 functions, the first is the **getRecipe(recipeSearch: string)** which is the API function that will call the Recipe API. In this function the return will be a function **http.get()** That will take the API URL as a parameter, with the **APP_ID ** and **APP_Key** concatenated with the string. At the end of the url, I will concatenate the **recipeSearch** value which is the user input from the input field of the display. The second function is the **getRestaurant(restaurantSearch: string)** function which will call the Restaurant API. Similarly like the first one, the function will return a function **http.get()** that will contain a the API URL, concatenated with the **Client_ID_RestaurantSearch** and **Client_Secret_RestaurantSearch**, the url will contain the limit = 15 which is the amount of results that are to be returned when the API is called, also the longitude and latitude are also added to specify the location where the search will begin and find the restaurants close to that location. At the end of the URL I concatenated the **restaurantSearch** that is the user's input from the input element in the display.

***

Video link: https://youtu.be/7SKxOo5-3u8