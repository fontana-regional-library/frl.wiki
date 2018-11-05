We write a custom WordPress plugin we call **Big Kahuna** which is responsible for modifying or creating API endpoints for data that our Design System and Website consume with Vue. This means that to develop on either of these three pillars, our local environments must support

* PHP 7.2
* Node 10+

on which we can run WordPress and the build processes that transform our Vue application into cross-browser friendly javascript for production.

You also need to install Git.

## What apps and extensions that we currently use need to be installed?

### Tools of the trade
Modern web development requires that we use the right tools in which to write, save, merge, and deploy the code. You need an **editor** of your choice. There are many free ones, but VS Code is probably today's darling, Sublime Text 3, Atom, as well as licensed options like the JetBrains products (I like and use PHPStorm). 

You access Git through a terminal. Mac has one built-in natively, Windows -- assuming you installed Git -- gives you Git Bash.

### For WordPress development
* You need a WordPress local server. I like [Local by Flywheel](https://local.getflywheel.com/), which works both on Windows as well as Mac, and has frankly the lowest learning curve without trading options.

### For Vue development
Our Vue projects' dependencies are contained to that project folder in their `package.json` files. You install them by navigating to that folder in your terminal and running `npm install`. To that, though, and presuming you have installed Node as mentioned above, you need to install NPM. [Installing NPM](https://www.npmjs.com/get-npm)

