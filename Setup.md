To start you off, we've created a starter repository that gets much of the 
tedious set-up stuff out of the way. The starter code handles Docker 
configuration, some initial scripts, and other boilerplate.

The first step is to clone the Pathfinder repository. Open up a Command Prompt 
or Terminal window, and type the following two commands (each line is its own
command; you'll press Enter after each):

```shell
cd ~/Desktop
git clone ...
```

> We're assuming you have already set up Git on your computer with your personal
> account. If that's not the case, reach out to someone on Slack, and they'll be
> happy to help you out!

If that succeeded, you'll have a folder called "Pathfinder" on your Desktop with all the starter code inside. We use [Docker](https://www.docker.com/resources/what-container) 
to make sure our development environment is identical everywhere: every member's
laptop, the team laptop, and the rover itself. The same is true for the 
Pathfinder project. If you look inside the `docker` folder, you'll find a file 
called "Dockerfile," which contains a series of instructions that tell Docker 
how to build a virtual environment that contains all of the project's 
dependencies. More specifically, it creates an Ubuntu 18.04 virtual environment 
that has ROS (Robot Operating System) installed. We use this same environment 
for the rover controls software codebase. Could you imagine having to install 
Ubuntu on your computer, and then install all of the ROS packages on it 
manually? With Docker, we can just pull down an *image* that was built using 
these instructions, and then run our code on top of it.

> Don't worry too much if you're not familiar with ROS. We'll talk about it a 
> lot more in the next part of the project.

A reasonable first goal for our project is to get the Docker *container* running
on your computer. The setup will vary based on your computer's operating system,
but the end result will be identical regardless. The power of Docker! Follow the
instructions below for your OS.

## Linux

This guide will assume you're using `apt` as your package manager.

The first thing we need to do is install a couple packages that we'll need for
the rest of the setup. Go ahead and run the following command in a Terminal
(you may be prompted to enter your password):

```shell
sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release python3 python3-pip
```

Most importantly, we have installed Python 3, which we'll use to run project 
scripts, and curl, which we're going to use in the next step.

Let's also install the Docker SDK for Python, which we're going to use later.

```shell
pip3 install docker
```

Next, we need to install Docker. The process of installing Docker on Linux 
involves running a couple commands. For more explanation about what each of
these do, you're welcome to check out the [Docker installation instructions](https://docs.docker.com/engine/install/ubuntu/).

First, let's make sure we remove any existing old traces of Docker from your 
machine. It might say that some of these packages weren't found; that's OK.

```shell
sudo apt-get remove docker docker-engine docker.io containerd runc
```

Now, let's download and run the Docker installation script:

```shell
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

And lastly, add your user to the docker group so that you can run docker commands
without being a root user:

```shell
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

> You might feel inclined to replace `$USER` with your username; you don't 
> have to do that. It's a variable!

When that's done, try running the following commands as a sanity check:

```shell
docker --version
python3 --version
```

The output should look something like this:

![ubuntu output](assets/setup-ubuntu-versions.png)

If that all looks good, you can proceed. If not, reach out on Slack and someone 
will be happy to assist.

Now you have Docker and Python installed, so you're finally ready to 
build the Pathfinder Docker image! We host the official CMR Docker images in 
the Docker Hub, which is a global registry where you can download images 
without having to build them locally, which saves a lot of time and is one of 
the best features of Docker. However, since this is a training project, we want 
you to gain some exposure to building Docker images on your own. 

Open a Terminal window and `cd` ("change directory") into the Pathfinder folder.
If you followed the instructions and placed it on your Desktop, the command will
be `cd ~/Desktop/Pathfinder`. If you run the command `ls`, it will list all the
files in that folder. You'll notice that there's a folder called "docker"; as 
you may have guessed, that's where we've placed the tools you'll need to build 
the image.

`cd` into the docker directory, and run `ls` again. You should see something 
like this:

![docker ls output](assets/setup-ubuntu-docker-dir.png)

The relevant file here is `build.sh`. The other files are all used by Docker to 
build the image. If you're curious, you're welcome to explore these files; they
have been copiously commented to aid your understanding. For the purposes of 
this guide, though, we just want to build the image. So, run the following 
command in the Terminal:

```shell
./build.sh
```

You'll see something like the following output:

![docker build output](assets/setup-ubuntu-docker-build.png)

This process can take several minutes; be patient! If it fails, reach out to 
someone on Slack and we'll be happy to help you.

Once it's done, you'll have a fresh, steamy Pathfinder Docker image. 

You might be wondering, what do we do with the image now that we've built it? 
Well, in order to use it, we need to spin up a *container* on top of it to let 
us interact with it. This container will also mount your Pathfinder directory 
inside the image, so that you can share your project files with the image. Neat,
right?

> Don't worry too much if the concept of Docker containers, volumes, and images 
> is confusing right now. There are a lot of resources online, especially the 
> official Docker documentation, if you're still curious. However, for the 
> purposes of this tutorial, you can continue following along without this 
> background knowledge.

We've included a script inside the Pathfinder project to spin up this container 
for you. In the same Terminal you were using earlier to build the Docker image,
run the following two commands:

```shell
cd ../scripts
python3 pathfinder.py
```

You should see something like the following output:

![pathfinder.py output](assets/setup-ubuntu-pathfinderpy.png)

Behold! See how the output line starts with "cmr@..."?  It's running a Terminal 
*inside* your Pathfinder Docker image! 

As a sanity check, run the following command in this terminal:

```shell
xeyes
```

You should see a pair of eyes pop up on your screen.

![eyes](assets/setup-ubuntu-eyes.png)

You can close the eyes (because they do get creepy after a while) by doing 
`Ctrl+C` in the terminal. You can also exit your Docker container's terminal 
by running `Ctrl+D`. It will spit out an error message... just ignore it.

If all that went well, awesome! You're ready to move on. If not, reach out to 
someone on Slack and we'll be happy to assist.

## macOS

First off, you need to make sure you have Python installed on your computer. We 
use Python 3. macOS allegedly comes with Python 2 *and* Python 3 installed, but 
just to be sure, open up a Terminal window and run:

```sh
python3 --version
```

It should successfully print something like "Python 3.x.x." If it doesn't, you 
will need to install Python 3 on your Mac before proceeding. 
[Follow this guide](https://docs.python-guide.org/starting/install3/osx/) to 
do so.

Let's also install the Docker SDK for Python, which we're going to use later.

```shell
pip3 install docker
```

Now that you have a proper Python setup, you can go ahead and 
install Docker. [Follow these official instructions](https://docs.docker.com/desktop/mac/install/)
to get Docker Desktop for macOS installed. Upon completion, verify that it's 
installed by opening a Terminal and running:

```sh
docker --version
```

If it prints out a nice version string, you're to go! If not, try restarting 
your computer to get all the configuration files refreshed, and then try that 
again. Here's an example output:

![Python and Docker example versions](assets/setup-macOS-versions.png)

We need to download and install one more thing: XQuartz. XQuartz lets us see 
GUI's that are running inside a Linux container, like the Docker image you're 
going to be running. Go ahead and download it from [this website](https://www.xquartz.org/).
Once it's installed, open it up and you'll see something like this:

![xterm](assets/setup-macOS-xterm.png)

That is the standard terminal emulator for the X Window System. That's what the 
GUI's we're gonna use later run on! The most important thing about the X Window 
System is that we can run it over a network, even a local network between your 
Docker container and your own machine. To enable this functionality, open up 
the XQuartz Preferences (from the top bar), click the "Security" tab, and check 
the option "Allow connections from network clients." 

![XQuartz preferences](assets/setup-macOS-x11-pref.png)

Quit and reopen XQuartz, and type the following into xterm:

```shell
xhost + 127.0.0.1
```

This will add any X Window Server to communicate within your computer. You 
should see the following output:

![XTerm command](assets/setup-macOS-access-control.png).

Now you have Docker, Python, and XQuartz installed, so you're finally ready to 
build the Pathfinder Docker image! We host the official CMR Docker images in 
the Docker Hub, which is a global registry where you can download images 
without having to build them locally, which saves a lot of time and is one of 
the best features of Docker. However, since this is a training project, we want 
you to gain some exposure to building Docker images on your own. 

Open a Terminal window and `cd` ("change directory") into the Pathfinder folder.
If you followed the instructions and placed it on your Desktop, the command will
be `cd ~/Desktop/Pathfinder`. If you run the command `ls`, it will list all the
files in that folder. You'll notice that there's a folder called "docker"; as 
you may have guessed, that's where we've placed the tools you'll need to build 
the image.

`cd` into the docker directory, and run `ls` again. You should see something 
like this:

![docker ls output](assets/setup-macOS-docker-dir.png)

The relevant file here is `build.sh`. The other files are all used by Docker to 
build the image. If you're curious, you're welcome to explore these files; they
have been copiously commented to aid your understanding. For the purposes of 
this guide, though, we just want to build the image. So, run the following 
command in the Terminal:

```shell
./build.sh
```

You'll see something like the following output:

![docker build output](assets/setup-macOS-docker-build.png)

This process can take several minutes; be patient! If it fails, reach out to 
someone on Slack and we'll be happy to help you.

Once it's done, you'll have a fresh, steamy Pathfinder Docker image. 

You might be wondering, what do we do with the image now that we've built it? 
Well, in order to use it, we need to spin up a *container* on top of it to let 
us interact with it. This container will also mount your Pathfinder directory 
inside the image, so that you can share your project files with the image. Neat,
right?

> Don't worry too much if the concept of Docker containers, volumes, and images 
> is confusing right now. There are a lot of resources online, especially the 
> official Docker documentation, if you're still curious. However, for the 
> purposes of this tutorial, you can continue following along without this 
> background knowledge.

We've included a script inside the Pathfinder project to spin up this container 
for you. In the same Terminal you were using earlier to build the Docker image,
run the following two commands:

```shell
cd ../scripts
python3 pathfinder.py
```

You should see something like the following output:

![pathfinder.py output](assets/setup-macOS-pathfinderpy.png)

Behold! See how the output line starts with "cmr@..."?  It's running a Terminal 
*inside* your Pathfinder Docker image! 

As a sanity check, run the following command in this terminal:

```shell
xeyes
```

You should see a pair of eyes pop up on your screen.

![eyes](assets/setup-macOS-eyes.png)

You can close the eyes (because they do get creepy after a while) by doing 
`Ctrl+C` in the terminal. You can also exit your Docker container's terminal 
by running `Ctrl+D`. It will spit out an error message... just ignore it.

If all that went well, awesome! You're ready to move on. If not, reach out to 
someone on Slack and we'll be happy to assist.

## Windows

To start off, we need to install Windows Subsystem for Linux (WSL) 2. You must 
be running Windows 10, build 18362 or higher. If you aren't, you need to update, 
or consider using an Ubuntu virtual machine and following the Linux setup instructions 
above.

Start off by opening up a PowerShell window; **make sure you run as an administrator**. 
In this window, run the following command:

```sh
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

Then, run the following command to enable the Virtual Machine Platform feature:

```sh
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

You must restart your computer after this step to finish WSL 2 setup.

Now that WSL 2 is set up, you can install Docker Desktop for Windows. Go to
https://hub.docker.com/editions/community/docker-ce-desktop-windows and click 
"Get Docker Desktop." Then, follow the on-screen instructions from the installer.
It will take several minutes. Once it's done, it'll have you log out and log 
back in, and you'll be good to go!

Next, we need to install Python 3 (if it's not installed already). Open up a 
PowerShell window and run the following command:

```shell
python
```

If Python is already installed, it will just open up a Python shell. You can 
exit by typing `Ctrl+Z` and Enter. Otherwise, it will open up a Microsoft Store 
link to download Python. Go ahead and install it, and then try running the above 
command again.

Now, we need to set up X11 forwarding, so that we can see the GUI's within our 
Docker container. To do that, download the latest version of [VcXSrv](https://github.com/ArcticaProject/vcxsrv/releases)
and install it on your machine. Once it's installed, go to the Start menu and
search for "XLaunch." Step through the resultant dialogs and keep the default 
settings **except for** this page, where you must check "Disable access control:"

![Disable access control](assets/setup-win-vcxsrv.png)

It will then launch an X server! You can check if it's running by looking for the
X icon in the system tray. 

Now, you have Docker, Python, and an X server running, so you're finally ready to 
build the Pathfinder Docker image! We host the official CMR Docker images in 
the Docker Hub, which is a global registry where you can download images 
without having to build them locally, which saves a lot of time and is one of 
the best features of Docker. However, since this is a training project, we want 
you to gain some exposure to building Docker images on your own. 

Open a PowerShell window and `cd` ("change directory") into the Pathfinder folder.
If you followed the instructions and placed it on your Desktop, the command will
be `cd ~/Desktop/Pathfinder`. If you run the command `ls`, it will list all the
files in that folder. You'll notice that there's a folder called "docker"; as 
you may have guessed, that's where we've placed the tools you'll need to build 
the image.

`cd` into the docker directory, and run `ls` again. You should see something 
like this:

![docker ls output](assets/setup-macOS-docker-dir.png)

The relevant file here is `build.sh`. The other files are all used by Docker to 
build the image. If you're curious, you're welcome to explore these files; they
have been copiously commented to aid your understanding. For the purposes of 
this guide, though, we just want to build the image. So, run the following 
command in the Terminal:

```shell
./build.sh
```

You'll see something like the following output:

![docker build output](assets/setup-macOS-docker-build.png)

This process can take several minutes; be patient! If it fails, reach out to 
someone on Slack and we'll be happy to help you.

Once it's done, you'll have a fresh, steamy Pathfinder Docker image. 

You might be wondering, what do we do with the image now that we've built it? 
Well, in order to use it, we need to spin up a *container* on top of it to let 
us interact with it. This container will also mount your Pathfinder directory 
inside the image, so that you can share your project files with the image. Neat,
right?

> Don't worry too much if the concept of Docker containers, volumes, and images 
> is confusing right now. There are a lot of resources online, especially the 
> official Docker documentation, if you're still curious. However, for the 
> purposes of this tutorial, you can continue following along without this 
> background knowledge.

We've included a script inside the Pathfinder project to spin up this container 
for you. In the same Terminal you were using earlier to build the Docker image,
run the following two commands:

```shell
cd ../scripts
python3 pathfinder.py
```

You should see something like the following output:

![pathfinder.py output](assets/setup-macOS-pathfinderpy.png)

Behold! See how the output line starts with "cmr@..."?  It's running a Terminal 
*inside* your Pathfinder Docker image! 

As a sanity check, run the following command in this terminal:

```shell
xeyes
```

You should see a pair of eyes pop up on your screen.

![eyes](assets/setup-macOS-eyes.png)

You can close the eyes (because they do get creepy after a while) by doing 
`Ctrl+C` in the terminal. You can also exit your Docker container's terminal 
by running `Ctrl+D`. It will spit out an error message... just ignore it.

If all that went well, awesome! You're ready to move on. If not, reach out to 
someone on Slack and we'll be happy to assist.
