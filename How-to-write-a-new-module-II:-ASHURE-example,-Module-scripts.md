Edited by Adrià:

Here I will explain how I created ASHURE Module using existing Modules as templates.

This is a continuation of the [How to write a module II: ASHURE example, concept and installation](https://github.com/adriantich/SLIM/wiki/How-to-write-a-new-module-II:-ASHURE-example,-concept-and-installation) manual. If you have not read it yet I recommend you to start there and come back here once you finish.

# Module scripts
To understand how the Module works you have to keep in mind that there are two structures or blocks:

* The client
* The server

They both communicate to each other but the client part will be the one in charge of handle the inputs and outputs and how the Module will look for the user, and the server part will run the code. 

## The client
For each Module, the client part will be held by two main scripts, a [js](https://github.com/adriantich/SLIM/blob/master/www/modules/ashure.js) and a [html](https://github.com/adriantich/SLIM/blob/master/www/modules/ashure.html) files. 

### JS file
This file will handle the module parameters. However, you will see that usually this script is short and no many things seem to happen, this is because what you do in this script is to call a previous class that it's called Module into your new class and expand their content if needed. An example of it could be the [dada2 module](https://github.com/adriantich/SLIM/blob/master/www/modules/DADA2.js) with the *by_lib* and *pool* elements.

In this case you will see that nothing is added but I did some modifications indeen. However, as I found them useful for future modules I added them to the source script for this class, [module.js](https://github.com/adriantich/SLIM/blob/master/www/js/module.js). Here you can search for a new class name called input_file_text. This is a copy of the class input_file with the difference that instead of replacing "*" by "$", it does by "€". This change was needed for the bash script of ashure. (see more details at the end of the document)

All the inputs will be stored in _params_ and will be used by the server part to run the code.


### HTML file
In this file you will need to define the fields for the different input and outputs. It is important to know that the types and classes used are defined in the js files. You can create new ones but the easiest is to find one that fits you in the modules already created and copy them. 

# Further comments
#### Explaining the input_file_text
The problem that I had with the jokers is that not only they where pointing to a character name but also to a compressed file in the server. This file was produced by the Modules and not when uploading multiple files in one .tar.gz file. What I needed then was only the character string but when the Module handles this string, it replaces the "\*" by "$" and bash do not like such expressions. Then I decided to change the character to one that does not interfere with the bash script and that is why I change it to "€". This character that is not probable to be used in any file name, then is changed back to "\*" to point to multiple files with the joker pattern.