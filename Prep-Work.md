# Prep Work

This should help walk you through the install and set up process for working on the site.

## Local Command Line and Terminal Work

First up, I recommend getting a solid environment on your computer. For windows, Powershell is recommended, but you may also need the [git shell](https://windows.github.com/). Additionally, [you can find a pretty friendly tutorial here.](https://git-scm.com/book/en/v2/Getting-Started-The-Command-Line) 

You'll also want to install npm and bower. [Here is a how-to on installing npm - Node Package Manager.](http://blog.teamtreehouse.com/install-node-js-npm-windows) Now, to install bower, all you should have to do is use the command "npm install -g bower" from your command line. Keep in mind you ought to be running your Shell as an administrator. These three things will do just about all the heavy lifting for you!

## GitHub

Next, if you haven't already, register with GitHub. This will be out sub-versioning control platform so it's imperative that we all have access. You've obviously found this repo so, if you haven't already, go ahead and give it a fork - you'll see the button back up near the top of the page on the right.

Before you go any farther, I recommend setting up an SSH key. [This tutorial](https://help.github.com/articles/generating-ssh-keys/#platform-windows) should walk you through the process. 

Once you have that set up, you should be able to return to your fork of the GoneGamer repo (which should be at something like http://www.github.com/YourUserName/GoneGamer and find the clone link around the middle of the page on the far right side. Click the SSH hyperlink in the tiny text under the link, and copy the new link that turns up. Head to your shell where your Git was installed, change your directory (cd) to where you'd like the repo to be installed locally, and run the command ```git clone that_link``` where "that_link" should look something like ```git@github.com:YourUserName/GoneGamer.git``` and hit enter! This will install the repo locally. Now, change directory into that file and run the command ```git remote add some-nickname git@github.com:SuperSephy/GoneGamer.git``` and this will add my remote as a linked repo. The "some-nickname" can be anything you want, for instance, I usually use initials so my command would look like ```git remote add rb git@github.com:SuperSephy/GoneGamer.git``` and this would allow me to pull the master branch of my repo using the command ```git pull rb master```