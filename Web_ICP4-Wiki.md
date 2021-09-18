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

![HoverCSS](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP4/HVCSS.png)

* Similarly for the CSS I didn't edit much but I only added the image in the background-Image attribute.

## CSS:


***

I created an GitHubAPI.html page to complete the GitHub User Finder app.

## Design:

## Code:

## CSS:

