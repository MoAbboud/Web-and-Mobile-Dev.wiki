# ICP2 Wiki

This weeks ICP2 assignment contains 3 parts:
1. An HTML page.
2. Google HTML page.
3. CSS Color grid page.


***

**I created an index.html page. Click [here](https://github.com/MoAbboud/Web-and-Mobile-Dev/tree/main/Source/ICP-2/HTMLTask) to access the HTML task**
**in my GitHub repo.**

I will be going along each part along the requirements that were presented in the assignment plan.

My HTML document includes: 
* In-Block elements: ol, il, li, p, hr, div, article, and footer.
* Inline elements: a, b, br, img, i, iframe and span.

# Design:

![First Page](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/HTMLTask1.png)

![Second page](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/HTMLTask2.png)


- I split up the document into 4 sections. The top left, top right, bottom left, and bottom right.

> The top left: is an article and contains 2 headers, an ordered list which contains a few details about why dogs are so great, and an unordered list that contains images of dogs, these images are not clickable.

> The top right: is a div container, and it contains another div element that contains a header and an ordered list to describe the benefits of dogs on human health. Then it is followed by a header, paragraph, then span elements to make sure that the dog pictures stay on the same line. The dog pictures are clickable and it will redirect you to a new tab with the wiki page for the dog breed.

The bottom left div and bottom right div are placed in a div so that they wont overlap with the top 2 divs and make sure that they stay at the bottom.

> The bottom left div contains some information about the video.

> The bottom right div contains the video for the 100 different dog breeds and their names. The YouTube video can be played, paused, muted, lower and increase volume, etc.

**Using the float attribute and providing the appropriate width percentage for the left div and right div I was able to align 2 divs next to each other. Therefore all 4 divs form a block shaped page.**

# Code:
## Head:

![headfield](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/HtmlTaskHead.png)

- Contains the stylesheet reference and the title of the page.

## Top left article:
 
- I used article because it can stand alone without the whole document. It contains very general information that I believe is sufficient to prove the point.

![leftdiv](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/HtmlTaskTopLeftdiv.png)

- The images are not clickable, they are just for display.

![leftdivcss](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/HtmlTaskCSSleftdiv.png)

## Top right div:

![topright1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/HtmlTaskToprightdiv1.png)

- The first part of the top right div represents a basic paragraph elements to list the benefits of dogs on human health. I used the b (bold) element to emphasize the main points of the ordered list.

![topright2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/HtmlTaskToprightdiv2.png)

- The second part of the top right div, contains information about some breeds of dogs.
- The images are clickable and they will redirect you to a new tab with the Wikipedia page of the selected dog breed.
- The images are placed in spam elements to make sure they are inline.
- Under the p element in the middle of the screenshot, I placed a span element inside a div element. The reason being that without the div element the span elements would over lap with the bottom span elements.
- As a result, I wanted to demonstrate the difference between using the p element and the span element when displaying words either block or in line. (as seen in the first screen shot where the first 4 dog breeds are block elements and the second 4 dog breeds are in line elements.)

![toprightcss](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/HtmlTaskCSSrightdiv.png)

## Bottom div:

![bottomdiv](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/HtmlTaskbottomdiv.png)

- The bottom right div contains the iframe element that displays the youtube video referenced. Using iframe made it very simple to reference the video and allows the video to be played in the page with the keys to play, pause, control the volume of the video, and more.

**I was not able to find an appropriate solution to use video tags to reference a youtube video, Iframe was the best solution and it matched with the requirement to include a video with its controls.**

- The bottom left div contains some information about the video to the left. 

![bottomrightcss](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/HtmlTaskCSSbotdiv.png)

***

**I used the google document that was downloaded from Canvas. Click [here](https://github.com/MoAbboud/Web-and-Mobile-Dev/tree/main/Source/ICP-2/GoogleTask) to access the google document in my GitHub repo.**

## Google taskbar(Notification and Profile Image):

###  Display:

![Google Taskbar](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/GoogleTaskNotificationandProfile.png)

- The display is straight forward, I added a notification bell icon and a profile image.

###  Code & CSS:

![GoogleTaskBarHTML](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/GoogleTaskTaskBarCode.png)

- I removed the sign in button and added a reference to the profile image in the ordered list.
- I also added the notification icon reference to the ordered list before the profile image.

![GoogleTaskbarCSS](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/GoogleTaskProfileCSS.png)

- Through CSS I resized the image and used border-radius to place the profile image in a round container to make it very similar to the official google profile display page.

## Google Tab Suggestions:

###  Display:

![TabSuggest](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/GoogleTaskTabSuggestDisplay.png)

- I created a grid as a placeholder for the images, to make it look organized and easily be able to design the tabs as I like.

### Code & CSS:

![TabSuggestCode](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/GoogleTaskTabSuggestCode.png)

- The grid is mainly designed through CSS but the HTML code represents a set of div elements that will be used as containers for the images. Inside the div elements, there is an an image element nested inside an anchor element which is used to make the images clickable and will redirect a user to another page in a new tab.

![TabSuggestCSS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/GoogleTaskTabsCSS1.png)

![TabSuggestCSS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/GoogleTaskTabsCSS2.png)

1. grid-container: The container element is built through CSS by adding a class attribute to a div. Using the display attribute we specify what type of grid we want which is an in-line grid. The grid template columns and rows specify how many columns and rows you want respectively while reference the size of the column and row. The grid gap attribute specifies how wide or narrow the distance between the columns and rows.
2. grid-container -> div: I specified the size of the div inside of the grid-container and gave the div a border to make it look better and closer to the google tab suggestion feature.
3. grid-container -> div -> p: I referenced the p element and specified the type and size of font that will be displayed above the image, while giving it a subtle background color.
4. grid-container -> div -> a -> image: Finally, I resized the images inside the div elements to make sure they don't overlap and fit the div perfectly.


***

**I created another index.html page for the CSS Task. Click [here](https://github.com/MoAbboud/Web-and-Mobile-Dev/tree/main/Source/ICP-2/CSSTask) to access the CSS Task in my GitHub repo.**

## Display:

![GridDisplay](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/CSSTaskGridDisplay.png)

- Similar to the 2nd part of the ICP2, I used a grid and specified that all columns and rows will be 70x70.
- The grid center-aligned in the middle of the page.
- 9 colors were used.

## Code:

![CSSCode](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/CSSTaskCode.png)

- I alternated the div and span elements. They both served the same purpose so there wasn't any difference between the two in this case.

## CSS Code:

![CSS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/CSSTaskCSS1.png)

![CSS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP2/CSSTaskCSS2.png)


1. grid-container: The container element is built through CSS by adding a class attribute to a div. Using the display attribute we specify what type of grid we want which is an in-line grid. The grid template columns and rows specify how many columns and rows you want respectively while reference the size of the column and row. The grid gap attribute specifies how wide or narrow the distance between the columns and rows. Finally, using the top, left, and transform attributes, I was able to place the grid in the center of the page.
2. grid-container -> div: I specified the size of the div inside of the grid-container and gave the div a border to make it look better and closer to the google tab suggestion feature.
3. The rest of the CSS class references are used to specify the color of the grid boxes.


***

Click [here](https://youtu.be/xxi8tWWU5Xk) for the video for the ICP2 submission.