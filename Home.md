# Some guidelines to follow when creating new nodes

* In the local clone of your repo, make sure to configure git email to be an **@zlabstech** e-mail and git username to be the name associated with the e-mail using the following commands
    * `$ git config user.name "my name"`
    * `$ git config user.email "myemail@zlabstech.com"`
* Unless otherwise instructed, create **.html** and **.js** files for the nodes in Microservices/nodes/core/1.Enterprise/ directory
    * File names should be formatted like the following
        * 173-kickstarter-search.html 
        * 173-kickstarter-search.js
        * Increment the number at the beginning when adding new files
    * In the html file for nodes,
        * set the 'icon' for the nodes to be ‘file.png’
        * set ’category’ for nodes to be ‘Enterprise’
        * set 'color' for nodes to be the color for enterprise nodes -> #FF9800

* When working with files, make sure to be consistent in formatting the code. This includes the indentation, variable names, spacing etc. See files for other nodes in the directory to identify the code styling and try to match that when coding. Keeping consistency in code styling makes code more readable and more professional looking.

* Before checking in the final version of the files to GitHub repo, remove any unnecessary piece of code that is not being used anywhere, any commented out pieces of code, and any unnecessary outputs to console. While debugging it may be necessary to print out values to console to validate your code. But make sure to remove these in the final version. An exception to this would be error messages. It is ok to output error messages to console, especially in callbacks.

* It is ok to look at code from outside resources for reference, but don’t just copy the code as is. Most likely the code style of other sources would not match ours. Make sure to use consistent coding style. This makes code more readable.

* Add documentation for the nodes in the .html file while you are working on it and document the same in helpsite

* Make sure that your code is working as expected before checking it in to GitHub.

* Only check in the .html and .js file for the nodes. If the node requires any other dependencies I can add them to package.json and commit the changes while reviewing. 
