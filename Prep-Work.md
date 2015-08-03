# Prep Work

This should help walk you through the install and set up process for working on the site.

## Local Command Line and Terminal Work

First up, I recommend getting a solid environment on your computer. For windows, Powershell is recommended, but you will also need the [git shell](https://msysgit.github.io/). Additionally, you can find a pretty friendly [shell tutorial here](https://git-scm.com/book/en/v2/Getting-Started-The-Command-Line).
For Mac, I recommend either [iTerm2](https://www.iterm2.com/) or [TotalTerminal](http://totalterminal.binaryage.com/) due to their handy customization and hot-key options. 

You'll also want to install npm and bower. [Here is a how-to on installing npm - Node Package Manager - for windows](http://blog.teamtreehouse.com/install-node-js-npm-windows). Or if you're on Mac, [head here](http://blog.teamtreehouse.com/install-node-js-npm-mac) . Now, to install bower, all you should have to do is use the command 

```npm install -g bower``` 

from your command line. Keep in mind you ought to be running your Shell as an administrator. These three things will do just about all the heavy lifting for you!

## GitHub

Next, if you haven't already, register with GitHub. This will be out sub-versioning control platform so it's imperative that we all have access. You've obviously found this repo so, if you haven't already, go ahead and give it a fork - you'll see the button back up near the top of the page on the right.

Before you go any farther, I recommend setting up an SSH key. [This tutorial](https://help.github.com/articles/generating-ssh-keys/#platform-windows) should walk you through the process. Remember, you'll have to do this in the git bash, not the powershell, otherwise the ssh keys mentioned in the tutorial won't work. 

Once you have that set up, you should be able to return to your fork of the GoneGamer repo - which should be at something like:

http://www.github.com/YourUserName/GoneGamer 

and find the clone link around the middle of the page on the far right side. Click the SSH hyperlink in the tiny text under the link, and copy the new link that turns up. Head to your shell where your Git was installed, change your directory (cd) to where you'd like the repo to be installed locally, and run the command: 

``` git clone that_link```

where "that_link" should look something like: ``` git@github.com:YourUserName/GoneGamer.git```

and hit enter! This will install the repo locally. Now, change directory (cd) into that file and run the command: 

``` git remote add some-nickname git@github.com:SuperSephy/GoneGamer.git ```

 and this will add my remote as a linked repo. The "some-nickname" can be anything you want, for instance, I usually use initials so my command would look like: 

```git remote add rb git@github.com:SuperSephy/GoneGamer.git```

 and this would allow me to pull the master branch of my repo using the command: 

```git pull rb master```

Another convention seems to be having the main repo nicknamed "blessed". I don't know why, but it might also be a good habit to get in to, i.e.:

```git remote add blessed git@github.com:SuperSephy/GoneGamer.git```

This will become more familiar the more you do it. You might also want to check out the other contributors and link up with them using the same remote add process, but keeping up with mine ought to be good enough to help everyone stay in sync. 

Okay, you should now have npm, bower, and git installed - as well as a local version of your forked repo. Now we'll install all the dependencies. These are all the helpers that we're building on top of like grunt, which handles a lot of our tedious automation, blox/bootstrap, which adds some cool User Interface options, etc. This can be accomplished with two easy shell commands:

```npm install``` and ```bower install ```

Yep. That's it. You'll notice two new folders added to your directory: node_modules and bower_components. Don't worry about digging around in here too much unless you want to adventure a bit. 

With that you should be set up and able to start contributing!