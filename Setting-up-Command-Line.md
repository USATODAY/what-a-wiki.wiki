There's a straightforward, thorough tutorial and explanation on how to set up the terminal for a developer's environment. The guide exists on NPR's [blog](http://blog.apps.npr.org/2013/06/06/how-to-setup-a-developers-environment.html). Follow it to a T, and you should be good to go by the end of it. Of course, the instructions in the Appendix are optional. 

If you don't want to read through all that text, I've tried my best to summarize it here. 

## The Quick and Dirty 

It's still recommended that you check out the actual guide itself if you run into any issues going through the 'quick & dirty' version. 

### Check to see if you're an admin on your computer/laptop

It's likely that you are and this is a needless step. If you want to check anyway, go to the Apple menu > System Preferences > Users and Groups to check the status of the current user (you). It should say underneath that you're an admin. If it doesn't, then you'll need to see the IT folks on second floor in order to change the setting. 

### Install Xcode

Xcode is Apple's proprietary development suite... and it's no longer coupled with the command line in the most recent releases of the OS. Open up the **Terminal** app on your computer. You can find it under Applications > Utilities. Keep it pinned to your dashboard as you'll find yourself using this often, unless you have a preference. 

Then, open it up and install the command line tools through the following command: 

`xcode-select --install` 

You can [download](developer.apple.com/downloads/index.action) it through Apple as well, but you'll have to register or log into your Apple ID for it. 

### Homebrew 

Keep terminal open as you'll need it to install [Homebrew](http://brew.sh/), which, according to the NPR guide, is "like the Mac app store for programming tools." 

In order to install Homebrew, copy/paste this command into the terminal and hit "enter." 

`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/ins/tall)"` 

Enter in your password when prompted and hit enter again. Then type this line to test Homebrew. 

`brew doctor` 

After doing so, your terminal should read 

`Your system is ready to brew` 

if Homebrew is properly installed and its tools are working. 

If you're having issues, visit Homebrew's website to troubleshoot. 

After Homebrew's been installed, you have to edit `~/.bash_profile` to make sure that you can use what you've just downloaded. The `bash_profile` is like a configuration file for your terminal. You can use an editor for this, but, following the NPR guide, we'll use the `nano`. 

Open the bash_profile with this command. 

`nano ~/.bash_profile` 

Then type this line of code at the very top.

`export PATH=/usr/local/bin:$PATH`

Once you've added that line, you can save the file by hitting the keys control + O. Leave the file name as is when it prompts you for it, then hit enter to save. Hit control + X to exit. You'll be back at the command line, and you'll need to update your terminal session with the following code. 

`source ~/.bash_profile` 


Now let's talk about Python. Install Python using this code. 

`brew install python` 

Installing other versions of Python won't hurt you, either. The version of Python installed is 2.7.1. If you have Python version 3.X.X. for some reason installed, it won't hurt you.   

Next, we're going to install virtualenv and virtualenvwrapper. These tools help isolate Python projects into their own projects and spaces so that you can have different versions of software for each project without having to deal with compatibility issues. Through the homebrewed version of Python, we are given `pip` for free with the installation. 

To install virtualenv and virtualenvwrapper, type the following. 

`pip install virtualenv virtualenvwrapper` 

### The difference between virtualenv and virtualenvwrapper 

`virtualenv` is the actual environment that you'll be using. `virtualenvwrapper` helps you access the environment and the variables from your path. 

Time to open up and edit the `~/.bash_profile` again. 

`nano ~/.bash_profile` 

then add this line below the one you just added a while back: 

`source /usr/local/bin/virtualenvwrapper_lazy_sh` 

Save and exit out of `nano` using control + O, enter, and then control + X. 

To make sure you've properly saved your `PATH` variables, type `less ~/.bash_profile`. It should look like this: 

`export PATH=/usr/local/bin:$PATH`

`source /usr/local/bin/virtualenvwrapper_lazy.sh` 

To exit `less`, press "Q". 

### Node 

We'll need Node in order to use LESS, which is used to write CSS, the language that helps make websites look nice. We'll also need to install NPM as well, which is Node's version of `pip` or Homebrew (they're like app stores for these specific languages). 

In order to install node using Homebrew, type: 

`brew install node` 

and then install a global node module for compiling LESS into CSS by typing: 

`npm install -g less` 

Then add Node to your ~./bash_profile like you did for Homebrew and virtualwrapper. 

After you do, add the following line below the previous two: 

`export NODE_PATH = /usr/local/lib/node_modules` 

Save and exit using controL + O, enter, and then control + X. Type `source ~/.bash_profile` one more time to update your session. 

### Postgres 

Postgres is a database server, and it will prove itself to be fairly useful while you're here, hopefully. In order to install it, please follow these instructions. You'll be installing it using ```brew```. Have something else on standby, as the installation is a little slow. 

In your terminal, type the following. 

```brew install postgresql``` 

And then edit the ~/.bash_profile to add in a pair of easy commands for starting and stopping the database server. ```pgup`` will start the server; ```pgdown``` will stop it. 

```nano -` ~/.bash_profile``` 

And then add these lines: 

```alias pgdown='pg_ctl -D /usr/local/var/postgres stop -s -m fast'```

```alias pgup='pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start'```

Save and then exit out of ```nano``` using control + O, enter, and then control + X, and update the session one more time. 
 

```source ~/.bash_profile``` 

Finally, we'll initialize your Postgres server. You only need to do this once after installing it: 

```initdb /usr/local/var/postgres -E utf-8``` 

Then start it up using pgup. 

... And that's about it! Check out the guide itself for other tips and tricks and possibly other neat programs that you'll maybe want to use. 

**Note**: If you are having issues with using certain programs created, check to see what version of Node you have installed as some newer versions may not be compatible yet. For example, unless it has been changed, use of the usat-interactive-graphics repository on GitHub will not work versions of Node above 4.X.X. 

