# ICP 5 Wiki

1. To-Do List.
2. Countdown Timer.

***

In the beginning, I needed to install angular on my machine.

1. I visited the [Node.js](https://nodejs.org/en/) website. Clicked on the 14.17.6 LTS, which downloaded a file and I continued with the installation to make sure Node.js has been successfully installed.

add image...

2. Next I visited [Angular CLI](https://angular.io/cli) page that had further details about installing Angular on my machine using:

**ng new To-Do**
**cd To-Do**
**ng serve**

3. The To-Do directory in which the ICP 5 assignment will be typed was ready to use. **ng serve** was used so that a local development server is deployed and the code would be compiled and displayed in the web browser by using the link **http://localhost:4200/**. It is constantly running so whatever change is made in the backend, it will loaded automatically into the web browser.

4. When the directory is successfully created and running without errors, I began adding references to the bootstrap in the **angular.json** file in the directory. I added the following lines to the scripts line:

add image...      

"./node_modules/jquery/dist/jquery.min.js",
"./node_modules/popper.js/dist/popper.js",
"./node_modules/bootstrap/dist/js/bootstrap.min.js",
"./node_modules/jquery/dist/jquery.slim.min.js",
"./node_modules/popper.js/dist/umd/popper.min.js",
"./node_modules/bootstrap/dist/js/bootstrap.min.js"

and to the styles line:

"src/styles.css",
"./node_modules/bootstrap/dist/css/bootstrap.min.css"