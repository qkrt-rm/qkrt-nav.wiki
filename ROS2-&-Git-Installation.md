For git, the version control tool:

# Git Installation
Follow the following steps to setup git in Ubuntu.

Copy and paste the following commands:

```bash
sudo apt update
sudo apt install git
```
Then set your identity once:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```
For the GitHub CLI (gh), which lets you log in and clone private repos easily:

```bash
sudo apt install gh
gh auth login
```
If apt install gh can’t find the package, follow the install steps on GitHub’s CLI page (cli.github.com), which add GitHub’s own repository first, the same way you did for ROS.

You will need this later to get our repo working and setup.

# ROS2 Installation
Follow these steps to get ROS2 working on Ubuntu 22.04. Each command needs to be copy and pasted into your terminal.

## Locale
A locale is your system’s language and text settings: which language, and how characters, dates and numbers are handled. ROS needs one that supports UTF-8, the standard way of storing text that handles any character. Most normal Ubuntu installs already have this. Run locale, and you should see UTF-8 in the output. It mostly matters in stripped-down setups like Docker.

```bash
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```

## Apt and Repositories

apt is Ubuntu’s app store, run from the terminal. `sudo apt install X` downloads and installs X.
A repository is a server that apt downloads software from. Ubuntu comes with a list of its own repositories.
Universe is one of Ubuntu’s official repositories with community-maintained software. ROS depends on things from it, so you make sure it’s turned on.

*Note: **Copy and paste these lines one by one.** I've had issues in the past when pasting them both in terminal at the same time:
```bash
sudo apt install software-properties-common #This line FIRST, ONE AT A TIME
sudo add-apt-repository universe #This line SECOND
```

## Adding the ROS repository
ROS isn’t in Ubuntu’s default repositories, so you have to tell apt where to find it. That long curl block downloads a small package that:
- adds the ROS server to apt’s list of places to look, and
- installs a key, which lets apt verify that downloads really come from ROS and haven’t been tampered with.

After this, apt can find ROS packages.

**COPY AND PASTE THESE LINES ONE AT A TIME** to ensure every command gets executed properly.

```bash
sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F'"' '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

## Update and Upgrade Packages

sudo apt update refreshes apt’s list of what’s available. It installs nothing; it’s like refreshing the store page. You need it after adding the ROS repository so apt sees the new packages.

```bash
sudo apt update
```

sudo apt upgrade actually installs newer versions of everything already on your system. The warning says to do this before installing ROS on Ubuntu 22.04, or installing ROS can break important system packages.

```bash
sudo apt upgrade
```


## Installing ROS

```bash
sudo apt install ros-humble-desktop
```

ros-humble-desktop is the full ROS install with GUI tools like RViz (3D visualization) plus demos. **Pick this one.**
ros-humble-ros-base is the minimal version with no GUI, used for robots without a screen.
Humble is just the ROS 2 version name. It’s matched to Ubuntu 22.04, so make sure that’s the Ubuntu version you’re running.

Let's install some tools:

```bash
sudo apt install ros-dev-tools #Dev Tools
sudo apt install python3-colcon-common-extensions #Colcon, the ROS Compiler
source /opt/ros/humble/setup.bash #Source your underlay
```

## Final Setup
Copy these lines directly into terminal:
```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc 
echo "export ROS_DOMAIN_ID=67" >> ~/.bashrc 
echo "export ROS_LOCALHOST_ONLY=0" >> ~/.bashrc 
source ~/.bashrc #Re-run the script to update it in your current live session
```

What's happening here is we're adding lines into your ~/.bashrc script directly via terminal instead of manually opening the script with `nano ~/.bashrc`. This script runs every time you open a new terminal, and we've added 3 things:
1. A line that sources the ROS2 underlay (see [ROS2 Basics](ROS2-Basics) for a description of what this means)
2. A way to automatically set your ROS domain ID. This ID allows other machines with the same ID to listen to messages that you broadcast and is quite helpful. For example, our robot can run its code, but you can listen to all of the topics it broadcasts and open the visualizers locally on your computer, thereby saving compute power on the robot.
3. Setting the variable that allows messages to be broadcast. 0 = broadcasting, 1 = no broadcasting (everything is forced to run locally on your machine)

**Congratulations!** You've just installed ROS2 and Git.



