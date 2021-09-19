# ICP 4 Wiki

1. Hover Image.
2. GitHub User Finder.


***

I used the index.html that was provided in the lesson package to complete the Hover Image Task.

## Design:

![HoverDisplay1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVDisplay1.png)

* The design and description were very simple and straightforward, using the mouse cursor, when the user hovers over one of the images at the button, the center image would be replaced by the image that is hovered over. Also the text of the image should be changed to the corresponding hovered over text.  Once the user removes the cursor over one of the 3 images, the center image should return to the original image and text. 

* The next few pictures will show the example, but because the screenshots do not show the cursor when taking, the examples are a visual representation of what the assignment requirements.

![HoverDisplay2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVDisplay2.png)

* Hovering over the first image on the bottom left.

![HoverDisplay3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVDisplay3.png)

* Hovering over the second image on the bottom center.

![HoverDisplay4](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVDisplay4.png)

* Hovering over the third image on the bottom right.

![HoverDisplay5](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVDisplay5.png)

* An example of one the cursor is not hovering over any of the images, it returns back to the original.

## Code:

### Head:

* Most of the code was given so I will not explain most of it but I will explain what I added to the code

![HoverCode1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVHead1.png)

* I added a reference to the script file and another script reference to for the jQuery lib through google CDN api and another script link through the jQuery website. Instead of downloading jQuery to my pc, I used these references where I am able to use jQuery without having it on my local machine.

![HoverHead2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVHead2.png)

* This method is the update method in which when the mouse hovers over one of the bottom picture, this function will be triggered and used to replace the background image and text of the center image with the text and image of the bottom picture and text.
* Using the method that was already added, I just added 2 lines of code and some comments to achieve the functionality of the task.
* The first line, I get the element ID of the center image that will be subject to the various changes through the JavaScript syntax **document.getElementById**. After successfully referencing the image, I am able to set its attributes through JavaScript, first I used **.style.backgroundImage** that will take the src of the new image that will take its place.
* In this case **PreviewPic** parameter found in the **upDate** funtion references the image that is being hovered on by passing **upDate(this)** from the image **onmouseover** attribute that will call the **upDate** function.
* As a result, I was able to pass the src of the hovered over image through the **PreviewPic** parameter to pass it to the center image **backgroundImage** attribute.
* Next I did the exact same steps as above for setting the image text that is displayed in the center, but instead of using **.style.backgroundImage**, I used **.innerHTML**.
* Through the exact same process of using the parameter **PreviewPic**, I was able to get the **alt** attribute of the image and pass it on to the center image.

![HoverHead3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVHead3.png)

* The second method is the reset function that will return the center image back to it original image and text when the user's cursor is not hovering over one of the images below using the **onmouseout** attribute referenced in the image element in html.
* It is a very basic function, I used the same element ID as the method above with the same attributes and hardcoded the string and the image that were originally used in the beginning.
* So now when the user removes the cursor from one of the images the hardcoded text and image will be set.

###  Body:

![HoverBody](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVbody.png)

* I didn't edit much of the code that was given but the images were pretty much the same, the center image only had text but the image was referenced through CSS.
* The bottom images, contains a custom src and 2 calls for functions, when the mouse hovers over the image **onmouseover** and the other function **onmouseout** when the mouse no longer hovers over the image.

## CSS:

![HoverCSS](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVCSS.png)

* Similarly for the CSS I didn't edit much but I only added the image in the background-Image attribute.

***

I created an GitHubAPI.html page to complete the GitHub User Finder app.

## Design:

![GHDisplay1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/GitHubAPIDisplay.png)

* I created a very simple html page using bootstrap, I spent too much time building and understanding how to use and read from an api, I focused mainly on achieving the functionality of the assignment.

![GHDisplay2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/GitHubAPIDisplay1.png)

* Using the username textbox, the user will enter the username he/she wants to get the data about, in this case I chose my own Github and the returned values were the avatar image, login, user id, user link, and the number of public repos.

## Code:

### Head:

![GHhead1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/GitHubAPIHead1.png)

* Since I incorporated bootstrap and jQuery into my html so I included the stylesheet and CDN links for the bootstrap also, the jQuery script from the google CDN.

![GHhead2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/GitHubAPIHead2.png)

* I created a jQuery function, that contains another function that is triggered when the **Submit** button is clicked, the **on click** function contains another function that will be used to contain the ajax function that will call the GitHub api.
* The ajax function takes in 3 parameters at the beginning, it can take more depending on the need. The first is the **type** which is the **Get** that will only return read-only data, since I don't need to send data to the api, I only need to read them. (Other types include post, put, patch, etc). The second parameter is the url for the api, and I have extended the url by referencing the textbox that will contain the username of the person that will have his information displayed. Finally, the third parameter is the data type which will be JSON because it is passed through a webservice.
* The api result could vary depending on the data, it could return success or an error or something else, in this case we are focused on the error and success. Therefore in the success, we call another function that will read the data. In the error we will just return a string that will inform the user through the console that there is an error.
* The success function takes in a parameter called **data** which will contain all the data from the GET type of the api.
* For this assignments, the requested elements to be displayed are the name of the user, ID of the user, profile picture, and the link to the user's account.
* In the success function, I will start to pick the data that I will need to be displayed. I stored the ID and the Login (which is the username) in labels using the **.append** and selecting the data using, **data.login** or **data.id**.
* For the user link I used the **.attr** which allows me to specify which attribute I want selected in the specific element. The user link will be stored in an anchor element, so I will need to specify the **href** of the anchor tag. using the method **.attr("href", data.html_url);** I passed the **href** the **data.html_url** data to be stored in the anchor tag. Then I used the **.html** and passing it the **data.html_url** which will be the anchor html text that will be used to click on and take you to the page.
* Similarly for the image element, using the **.attr** I specified the src of the image through **.attr("src", data.avatar_url)** also using **.attr("display", "inline");** to display the image, because I set the display attribute to none in CSS so that an empty container won't be displayed when there is no image before the a user name is submitted. Then I used the **fadeOut** and **fadeIn** to add more visual effects to the image.
* Finally for the repo number that will display the number of public repos of the user. Using the **.html** I was able to pass the parameter of **data.public_repos** that contains the value to be displayed.
* Moreover, I used the **e.preventDefault()** function that will prevent the page from refreshing and cause the data to be reset or lost.

### Body:

![GHbody1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/GitHubAPIBody1.png)

![GHbody2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/GitHubAPIBody2.png)

* I have incorporated bootstrap in my html to make the page a bit more responsive, but the elements are very small so responsiveness won't be affected, so I wanted to keep my page as organized and as neat as possible.
* I used a main div for the container and inside it there is more divs that represents the rows, inside of the row divs there are column divs. Most of the data are pretty basic and inside the divs are repeated and similar to the one before.
* As an overview, each row contains an input, anchor, img, or label elements with another label element before them to specify what the other element will be about, whether it is an image, to enter the username or number of repos.
* The main function of this task was to focus on the jQuery to manipulate the data that will be presented in the HTML.

## CSS:

![GHCSS](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/GitHubAPICSS.png)

* For the avatar image, I set the width and the height of the image and also set the display attribute to none so that when the page is first loaded, there won't be an occupied empty space. As a result that will make the interface visually unpleasing.


***


Video URL: https://youtu.be/a7CG3vvDjok