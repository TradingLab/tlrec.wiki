Call git commands from system prompt $ in the dev directory, e.g. ~/TradingLab/<Project name>

$ git -h

# Set up git environment
Go to the development directory to start git operation and press:
$ git init

When creating a clone from an external repository:

$ git clone https://github.com/TradingStrategyLab/<project name>.git

It is recommended the use of ssh, for this, we generate a public key in our system:

First set the email and user name:

$ git config --global user.email "mail@domain.com"

$ git config --global user.name "name"

$ ssh-keygen

$ cat ~/.ssh/id_rsa.pub

Copy the public key and create a SSH conection in Github, paste the public key.

$ cd ~/TradingLab/<project name>

Test the connection, try to SSH into GitHub.

$ ssh -T git@github.com

Generate in local server the recomended readme file:

$ touch README.md

Here we have a void file, check version status:

$ git status

It will appear this file with status in red, add things to be pushed to the project repository in GitHub:

$ git add .

or

$ git add --all

Viewing the "git status" command now appear in green, make a commit for the first project version

$ git commit -m "Commit test"

Now upload the first version to GitHub repository:

$ git push <project name> master

Enter the corresponding password submitted previously the GitHub with the public ssh key_

The very fist time it is required previous push operation this:

$ git pull <project name> master



