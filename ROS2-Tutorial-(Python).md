Note: the link to the official tutorial is here: docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html. The version that I wrote below is essentially identical, but provides WAY more surrounding context and explains ROS concepts in a much more digestible way, especially for first timers. The **full code solutions/implementations** can also be found here.

This page is designed to teach you the minimum you need to know to write and use code in ROS2. You will also gain an understanding of basic linux commands. By the end, you will have learned all of the basics, including how to create a workspace, package, and nodes, with the end result being a working publisher and a working subscriber node. You will also learn the commands to run the nodes and the minimum boilerplate needed to configure your package.

Before starting this tutorial, see [ROS2 Basics](ROS2-Basics) to gain a conceptual understanding of ROS2. This tutorial will assume you have that knowledge. This tutorial is written in **Python**. See [ROS2 Tutorial (C++)](ROS2-Tutorial-(C++))) the **C++** version.

**Let's Get Started!**

# Creating a Workspace
In ros2, you can actually name your workspace anything. When you clone the *qkrt-nav* repo, you can technically change it's name. For example, on my computer, I have it as `an_ws` (autonav workspace), but changing it requires you to remove the `build`, `install` and `log` folders, re-run `colcon build`, and edit your `.bashrc` file such that the command that sources your ROS2 underlay has the updated workspace name. Basically, try to not change it once it's made.

For this tutorial, we will be using some temporary names. Feel free to remove all of these files upon completion, or you can reference them in the future if you decide to keep them.

To get started, open a new terminal. Navigate to your home directory with
```cd ~/```
> cd is a standard linux command which stands for **change directory**

To make a workspace, run the command
```mkdir -p my_ws/src```
>- *mkdir* is a standard linux command which stands for **make directory**
>- The -p stands for *parent*, allowing you to make both `my_ws` and `src` inside of it

The file named `src` stands for **source**. It is where all of the ROS2 packages live. The code is contained inside of those pacakages.

# Validating Workspace and Compiling Packages
Right now, there are zero packages inside of `src`. Let's navigate back to the workpace (also called **root directory**) to ensure the workspace is set up properly, and then run the following command:
```bash
cd ~/my_ws
colcon build
```
Colcon is the ROS2 compiler. Everytime you change the contents of packages, you must navigate to the root directory and run this command to recompile your packages. These are what colcon build creates in your workspace:

- build/ is the quote unquote 'scratch space', including compiled object files and other intermediate junk. It allows future `colcon build` commands to rebuild only what changed from previous builds.
- install/ holds the finished product: executables, libraries, launch files, configs and setup.bash. It's the only folder ROS actually uses at runtime.
- log/ has logs from each build. It's basically more detailed logs than what is outputted in the terminal by ROS. Look here when a build fails and the terminal output wasn't enough.

These files are more useful for ROS than for us. **We can therefore pretty much ignore them**, but now you know what they are. To view these files, you can open up your file explorers and navigate to your workspace to see them visually, or you can run the following command from your root directory:
```ls```
> **ls** stands for **list**, allowing you to get a list of all files and directories in your current directory that you navigated to in terminal.

# Creating a Package
To make a package, you can navigate back to `src`, and then run the subsequent command: 
```bash
cd src 
ros2 pkg create my_pkg --build-type ament_python --license Apache-2.0
```
> This command creates a package with a Python build type. 

Python packages can support and build only python nodes. The tradeoff is that the setup is much simpler. On the other hand, C++ Packages can run both C++ and Python nodes, however you must learn the basics of the **CMake**. Cmake is a build system generator which is used to essentially tell the C++ compiler what it needs to compile, and how to compile it. The basics of it are explained in [ROS2 Basics](ROS2-Basics), but it's not relevant for this tutorial. We will cover the python package setup in future steps.

Navigate to your package with
```bash
cd my_pkg
```

and run
```bash
ls
```

The correct output should be: LICENSE  my_pkg  package.xml  resource  setup.cfg  setup.py  test. These are all of the new folders that were generated in the package. Lets look at each one:

- LICENSE: the Apache 2.0 license text, which says how others may use your code.
- my_pkg/: the folder where your Python node files go. It shares the package's name.
- package.xml: the package's ID card, with its name, version, maintainer, license and dependencies.
- resource/: holds an empty marker file that lets ROS find your package once it's installed. **Leave it alone**.
- setup.cfg: tells the build where to install your executables so ros2 run can find them. **Rarely edited**.
- setup.py: the build instructions: which nodes to create (entry_points) and which extra files (launch, config) to install.
- test/: automatic style and license checks run by colcon test. You can add your own tests here if you really wanted.
> Note: in a python package, <name> in package.xml, package_name in setup.py, the inner module folder (my_pkg/my_pkg/), and the marker file resource/my_pkg **must all have the same name** i.e. *my_pkg*

# Writing a Publisher from Scratch
Finally, let's get to code generation. Navigate to my_pkg/my_pkg/ and create a Python script. This will become a node.
```bash
cd my_pkg #Assuming you're already in my_ws/src/my_pkg. You should now be in my_ws/src/my_pkg/my_pkg
nano my_publisher.py
```
> **nano** creates the file if not already present, and opens the terminal code editor called Nano. 
> To save/exit, hit **Ctrl+O** to save the empty contents, hit **Enter** to confirm, and then hit **Ctrl+X**

If you have VSCode installed and prefer using that, you may navigate back to your root directory with `cd ~/my_ws` and running
```code .```
>The dot (.) stands for all files within the directory

Let's start writing some code! You're going to write two nodes where one publishes a message and the other subscribes to it and prints it out. Note, I will try to explain this as easy as possible since it's not super clear by reading documentation alone.

The most basic barebones node has the following three items: 
- The import section, where you import your libraries and dependencies, such as tools from other packages, or the message type that you want to publish
- The code section
- The main function with startup/shutdown code

Let's start writing! The first and most important line is importing the ROS client library so you can use and extend everything that ROS provides. For this specific tutorial, we want the Node library, and we want to publish a custom message (a **String** type). Lets add that all in:
```python
import rclpy
from rclpy import Node
from std_msgs/msg/string import String
```
>ROS2 comes pre-installed with standard packages, such as **std_msgs** (standard messages). They have already defined a String type message for us, so we are importing it. Of course, you can create your own, but not in this tutorial.

Let's make the node now:
```python
class Minimal_Publisher(Node):
    def __init__:
        super().__init__('minimal_publisher')
```
> This reads as "Make a class, call it minimal publisher, and have it **extend the pre-made ROS2 node class**".
> You must always call `super().__init__` to initialize the base node class. The name 'minimal publisher' can be changed to whatever you like, such as `'[insert name] node'`

We need to create the a publisher object. We can do this by adding the following line in the `__init__` function:
```python
        self.publisher = self.create_publisiher(String, 'my_topic', 10)
```
>This method takes 3 arguments: the message type, the topic name where the message will be published, and the queue size of messages before new messages are ignored.

This now behaves like any Python class. Your variables go inside `__init__`, and you can define functions with `def my_func`. Let's write some more code:

```python
class Minimal_Publisher(Node):
    def __init__:
        super().__init__('minimal_publisher')
        self.publisher = self.create_publisiher(String, 'my_topic', 10)     #10 the message queue size
#-----------------------------------------------------------------------------
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0
```
>Note that self.create_publisher() and self.create_timer() are methods of the base class (Node). You can also define a timer frequency such as 5 Hz, and then in `self.create_timer()`, put `1/timer_frequency.`

What we've done here is we've created a timer object, and defined a timer period, meaning it will activate every `0.5` seconds. When the timer activates, it calls a function called **timer_callback**. A callback is a function you hand to something else to call for you when an event happens, such as a timer ticking or a message arriving, instead of calling it yourself (ROS handles the timer ticking event). We haven't defined it yet, so let's define it.
```python
    def timer_callback(self):
        msg = String()
        msg.data = f'Hello World {self.i}'
        self.i += 1
```

Here, we initialized a new String message and assigned it the data we want. Let's publish it and log it to the terminal:
```python
        self.publisher.publish(msg)
        self.get_logger().info(f"Published: {msg}")
```
>Note: `self.get_logger()` has methods for `self.get_logger().info()`, `self.get_logger().warn()`, `self.get_logger().error()`, and `self.get_logger().fatal()`, depending on what type of message you want to log.

Notice how here, we referenced the publisher object we created earlier and we're now blasting the message out across `my_topic`, which we defined earlier. We also called ROS2's logger with `self.get_logger()`, so it will ouput that message to the terminal.

Lastly, let's define the main function:
```python
def main(args=None):
    rclpy.init()    #Initializes the ROS2 client library
    my_node = MinimalPublisher()    #Creates your node object
    rclpy.spin(my_node)     #see below
    minimal_publisher.destroy_node()  #Explicitly destroys the node, otherwise the garbage collector will destroy the node automatically
    rclpy.shutdown()    #Shuts down rclpy

#Allows you to run your node with `Python3 my_publisher.py`
if __name__ = __main__:
    main()
```
>rclpy.spin(node) keeps the node running and waiting, calling its callbacks whenever timers fire or messages arrive, until you stop it with Ctrl+C. It doesn't literally spin the node.

You can copy paste this since this is mostly standard, but you can modify `main` as you see fit if you want to add extra logic.

**Congratulations!**
You've just built your first node. Let's set it up and run it.

## Add dependencies

Navigate one level back to the my_ws/src/my_pkg directory, where the setup.py, setup.cfg, and package.xml files have been created for you.

Open package.xml with your text editor. Make sure to fill in the <description>, <maintainer> and <license> tags:

```xml
<description>Examples of minimal publisher/subscriber using rclpy</description>
<maintainer email="you@email.com">Your Name</maintainer>
<license>Apache License 2.0</license>
```

After the lines above, add the following dependencies **corresponding to your node’s import statements**:

<exec_depend>rclpy</exec_depend>
<exec_depend>std_msgs</exec_depend>

This declares the package needs rclpy and std_msgs when its code is executed.

Make sure to save the file.

## Add an entry Point
Open the setup.py file. Again, match the maintainer, maintainer_email, description and license fields to your package.xml:

```python
maintainer='YourName',
maintainer_email='you@email.com',
description='Examples of minimal publisher/subscriber using rclpy',
license='Apache License 2.0',
```

Add the following line within the console_scripts brackets of the entry_points field:
```python
entry_points={
        'console_scripts': [
                'my_publisher = my_pkg.my_publisher:main',
        ],
},
```
Don’t forget to save.

## Check setup.cfg

The contents of the setup.cfg file should be correctly populated automatically, like so:
```python
[develop]
script_dir=$base/lib/py_pubsub
[install]
install_scripts=$base/lib/py_pubsub
```

This is simply telling setuptools to put your executables in lib, because ros2 run will look for them there.

You could build your package now, source the local setup files, and run it, but let’s create the subscriber node first so you can see the full system at work.

# Writing the Subscriber Node
At this point, a good exercise would be to and create the same skeleton up to and including `super().__init__()`, **without copying and pasting your publisher**.

## What's Different?
1. When you run `super().__init__()`, change the name to `'my_subscriber'`.
2. Instead of creating a publisher, create a subscriber with
```python
self.subscriber = self.create_subscription(String, 'my_topic', self.listener_callback, 10)  #10 is the message queue size
```
>Almost identical to the publisher, but you need one extra argument which is your callback function that fires when you receive a message across the specified topic.
3. When you define your new callback function `self.listener_callback(self, msg)`, **Call ROS2's logger and output the message** 
```python
self.get_logger().info(f'I heard: {msg}')
```
**Make sure to add an entry point in setup.py for this node**

For the full subscriber code, it is written in the official ROS2 tutorials page at: https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html

# Build and Run

You likely already have the rclpy and std_msgs packages installed as part of your ROS 2 system. It’s good practice to run rosdep (more info and full tutorial at https://docs.ros.org/en/humble/Tutorials/Intermediate/Rosdep.html) in the root of your workspace (my_ws) to check for missing dependencies before building:
```bash
rosdep install -i --from-path src --rosdistro humble -y
```

In the root of your workspace, compile the packages with colcon:
```bash
colcon build
```

You can also run:
```colcon build --symlink-install```
>--symlink-install makes install/ link back to your source files instead of copying them, so edits to Python files, launch files and configs take effect without rebuilding. 

Open two terminals. Remember to always source your overlay in terminal with 
```bash
source install/setup.bash
```

In the first terminal run:
```bash 
ros2 run my_pkg my_publisher
```

In the second terminal run:
```bash
ros2 run my_pkg my_subscriber
```

You should now see that one node publishes your message and the other subscribes and outputs it. Hit `ctrl+c` to exit from the terminals.

## Debugging and Helpful Tips

| Command | What it does |
|---|---|
| `ros2 topic list` | shows all active ROS2 topics |
| `ros2 node list` | shows all active ROS2 nodes |
| `ros2 topic echo /topic_name` | outputs the data published to that topic. Add `--once` to get only the most recent message instead of a continuous stream. Add `--field` to return only the requested field (such as `--field angular_velocity.z`) |
| `ros2 topic info /topic_name` | shows the number of publishers and subscribers currently active. Add `--verbose` to see QoS policies (see [Nav2 Architecture § QoS](Nav2-Architecture#quality-of-service-qos-policies)) |
| `ros2 topic hz /topic_name` | shows the publishing frequency of a topic, in Hz |
| `ros2 interface show interface_name` | shows the structure of data within a message. `interface_name` follows a structure of `collection/type/name`, for example the standard String message is `std_msgs/msg/String` |
| `ros2 topic pub /topic_name interface_name "data"` | manually publishes data via terminal, where data matches the message type. Good for testing |
| `ros2 service call …` | same as the above but with a service |

Use **ctrl+C** to cancel all active processes in your terminal.

# Congratulations!
You've built ROS2 nodes from scratch.
