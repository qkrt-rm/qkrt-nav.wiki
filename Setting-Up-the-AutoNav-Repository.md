## Cloning our Repo
To download our repository, you must **clone** it using Git. The command is `git clone /link-to-repository.git. Ours is:

```bash
git clone https://github.com/qkrt-rm/qkrt-nav.git
```
Our repo should now be downloading from the internet. 

## Installing Dependencies
Now, enter the directory upon completion with **cd /folder_path** (change directory):
```bash
cd qkrt-nav
```

What we're going to do is install a tool called **Rosdep**. We will use this tool to search through the `qkrt-nav` workspace to find all the dependencies that we use and to install them locally on your machine. Install rosdep (once):

```bash
sudo apt install python3-rosdep
sudo rosdep init
rosdep update
```
Don’t use sudo on rosdep update, or it causes permission problems later.

Make sure you're in the workspace root (`qkrt-nav`) folder before running this. If not, `cd ~/qkrt-nav`.
**This download will be on the order of Gigabytes and will likely take a significant amount of time to download (10+ minutes).**

```bash
rosdep install --from-paths src --ignore-src -r -y
```
Notes: 
.--from-paths src: scans every package in src/ for its dependencies.
.--ignore-src: skips dependencies that are already in your src folder.
.-r: keeps going if one dependency fails.
.-y: auto-answers yes to install prompts.

Then build with colcon build from the same folder.
```bash
colcon build
```

If there are zero compilation errors, Congrats! You've setup our repo.

## Potential Issues
**Gazebo packages not working**: Gazebo is the robotics simulator that we use. Sometimes, Ubuntu will install a different version or package than what we use. If you get an error, copy it and look it up online. You need to download the right gazebo packages for your system.
**Packages not found**: Rerun `sudo apt update` and `sudo apt upgrade` to refresh your packages.


