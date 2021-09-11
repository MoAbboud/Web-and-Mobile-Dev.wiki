# ICP3 Wiki

This weeks ICP3 assignment contains 2 parts:

1. JavaScript Task.
2. RWD Task.


***


**I created an index.html page to complete the JavaScript Task.**

## Design:

* The Design is very simple, 3 images that represent the choices, rock, paper, or scissors for the human player and 3 other pictures for the Computer. The user will click one of the images, then the computer's choice will be calculated right after. The winner will get determined after both choices have been entered.

* The images have a lower opacity than 1 to indicate that no choice has been made. Once the Human chooses an image the opacity will then become 1. The same applies for the Computer, once the choice is locked in the image will have full opacity.

![BasicDesign](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavascriptTaskDesign.png)

* There are 3 outcomes for the game:

1. Human Wins by choosing the winning hand.

![HumanWin](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavascriptTaskDesignHumanWin.png)

2. Computer Wins by choosing the winning hand.

![ComputerWin](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavascriptTaskDesignComputerWin.png)

3. Draw or no winner, where both the human and the computer choose the same hand.

![Draw](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavascriptTaskDesignDraw.png)

* Once the winner is determined, the user will have to click new game in order to reset the user interface.

## Code:

### Head:

![JSHead](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavaScriptTaskHead.png)

* Nothing complicated for the head section, just a reference to the CSS page used and it also includes the JS script that I will explain below.

### JavaScript:

![JS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavaScriptTaskScript1.png)
![JS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavaScriptTaskScript2.png)


* To start the function, we must understand what were are trying to achieve:
1. A human has to enter his/her input.
2. The computer will then select an input.
3. A result will be announced: Human Win, Computer Win, or No Win and play again?

* The javascript function **GetGameResponse **takes in one parameter which is the choice1 parameter. The choice 1 parameter represents the Human's choice.
* Before we can do anything with the human's choice we must acquire the computer's choice.
1. I created an array **arrayofChoice** that has the 3 options of which the computer is allowed to choose from.
2. I created a variable **computerOutput** will randomly be assigned using **Math.Random()** the value between 0 and 2, which will be used to select the choice of the computer. So in other words, the random number chosen is the computer's choice. **Math.Floor** is used to make sure that the value is not a decimal.
3. To visually determine the computers choice, I set the opacity of the image selected to 1, so if the computer choice was 0, so it will be the Rock, so the Rock image will be set to opacity 1.
* We now have the human's choice and the computer's choice, so we must determine the winner.
* The **MatchOutcome** is a label element, that will be used to inform the user the result. I set it's font color to black and set it to empty because we don't have a result yet.
* Next through a series of **if** statements we will choose the outcome. To take a scenario, if the human chose _Scissors_ we will enter the statement checking if the **choice1** parameter is Scissors. It will enter the statement and then compare to the choice with the computer's choice through another series of **if** statements. if the computer had selected Rock randomly, the outcome would be Computer Wins! which will be printed on the screen for the user.
* Finally, I disabled the image button so that the user cannot click again on another image that might alter the answer he/she gave first.

![JSReset](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavaScriptTaskScript3.png)

* The next function is the **Reset()** function, that resets the user interface once the user clicks on new game. The new game button is used after a result has been made whether the human or computer won, it will reset the images opacity to 0.3 and enable the buttons that were disabled when the previous game ended.

### Body:

![JSBody](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavaScriptTaskBody.png)

* The layout is 2 divs, the top one is for the human controls and the bottom for the computer controls. At the beginning of each div, I specified to who the controls are for using a paragraph element.
* The images are basic image elements that are referenced in the CSS presented below. The images have an onclick attribute.
* The onclick attribute is what triggers the JavaScript function **GetResponse(-string-)**. I passed the function a string to indicate that this is the choice the human selected when he clicks one of the images. Only one image can be clicked at a time.
* The second div is for the computer control, which are basically non clickable images and they will not trigger an event. They're main function is to display the the computers output without having the user influencing the choice.
* The last div contains the **NewGame ** button and the **MatchOutcome **label. The **MatchOutcome** label displays the results of the **GetResponse** function. The **NewGame** button will call the **Reset()** function, which will reset the user interface and start a new game for the user.

### CSS:

![JSCSS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavascriptTaskCSS1.png)
![JSCSS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/JavascriptTaskCSS2.png)

* Using the rock, paper, and scissors classes I assigned the respective images. Since the images were different sized I had to edit the width and size and background-position so that they are perfectly centered in the middle of the button. I also added border radius to rough out the edges and make them more circular. Finally the opacity has been modified to 0.3 to indicate that none of the buttons have been selected yet. Once the button is at 1 opacity, it means it has been clicked.

* The CSS elements are very basic, as a general overview most of them are to adjust the width and height, or adjust padding and position to visually adjust the images and finally to assign the images to the buttons and give them a border radius to give it a more circular edge. Finally, adjusting the font color and size.

***


**I used the input.html page that was given with the assignment to complete the RWD Task.**

## Design:

![RWDDisplay1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDDisplay1.png)
![RWDDisplay2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDDisplay2.png)

* The result of this assignment is to build a page similar to the mock up. I used the same images and font but focused the entire work on making the page responsive using bootstrap.
* The 4 pages at the bottom are the links to my ICP pages, and the angular repository that I forked. I used these links because I don't have any GitHub projects other than the ones presented in the Web and Mobile Programming course.

## Code:

### Head:

![RWDHead](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDTaskHeadCode.png)

* The head tag contains the reference for 2 CSS style sheets one that is local for the html elements and another for the bootstrap elements.
* Also 2 meta tags and 2 scripts. 
* I downloaded bootstrap by going to the bootstrap website and clicking on the download button, which then redirected me to a page with the option to download bootstrap or reference it using a couple of scripts and a link element plus the meta tags. I copied the lines and added them to the head element.

### Body:

![RWDBody1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDBody1.png)

* The body is made up of bootstrap elements through divs. The entire page is a container with rows and columns that position and organizes the html elements.
* The first div that nests the entire body code is the container element, inside we find separate row divs, and inside the rows we can find the column divs.

![RWDBody2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDBody2.png)
![RWDBody3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDBody3.png)

* The images are assigned the img-fluid class, the img-fluid class allows the image to be resized smaller or bigger depending on how the page is resized. if is windowed or full screen.
* The benefits of bootstrap include allowing the contain to take any shape no matter which device is being used. Therefore this page would look like a normal page when opened on a mobile browser.
* I used the ability to add 2 or more classes to the same element so that I can add more CSS without effecting the bootstrap classes that are there by default.



### CSS:

![CSS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDCSS1.png)

* Some of the CSS elements are basic, modifying the top profile image, the center image and the 4 images at the bottom and the header of the applications at the bottom. The images width and height are modified to make sure that they align and fit well in the rows and columns. Also modified the header's font size to make them bigger.

![CSS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDCSS2.png)

* I added a css class for the anchor elements to change they're font color when the page is visited or when the mouse hovers over the link. Moreover, I modified the top header which contains my name at the top of the page so that they take a downloaded font from google which was one of the steps of the assignment. With the change in font style, I changed the font color and width and text aligned the entire text to the right so it is placed on the right side of the page. 


![CSS3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDCSS3.png)

* The bottom header contains the "Front-End Developer" text, I gave it font size and color and the download text family Lato, also gave the element a top and bottom margin with the "!Important" attribute, which overrides any other CSS class attributes from other class that effect the top and bottom margin. Also like the header above it, I aligned the text to the right so all the text is focused on the right side. 

* Finally the rowspecific class is created to create the line that separated the top headers and image from the center image. Using border bottom to add the solid to the bottom and using the margin and padding attributes, I positioned it the line to look visually better.

# Responsive UI

![ResponsiveRWD](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDResponsiveExample1.png)
![ResponsiveRWD](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP3/RWDResponsiveExample2.png)

* Using the bootstrap the page has now become responsive and the images get resized as the browser gets smaller and bigger, this is an example of the repositioning of images when the browser is at the smallest width. Showing that the interface is responsive and can be displayed on a phone.


***

Video URL: https://youtu.be/prDk48mkSPw